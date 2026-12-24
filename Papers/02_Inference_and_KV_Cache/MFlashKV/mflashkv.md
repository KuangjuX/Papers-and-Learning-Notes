---
tags:
  - papers/LLM
  - topics/sparse-attention
  - topics/kv-cache
  - topics/llm-serving
aliases:
  - "MFlashKV"
date: 2026
---

# MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving

多轮智能体在推理与工具调用间累积数百 K token 的上下文历史，稀疏注意力虽将单步计算限定在固定块预算内，但相关块跨轮次与解码步动态变化，仍须保留完整 KV 历史（§1–§2，pp.3–6）。MFlashKV 通过模型–存储协同设计，在不含主机 DRAM 缓存层的 **HBM–SSD 两级存储**上服务块稀疏注意力：以训练适配的 2 层前瞻提前暴露每层最终读集合，以 4× Softmax Pool + FP4 压缩将全历史索引留在 HBM，以 4 KiB 页对齐的 shared-KV、全局精确 LRU 缓存规划与 GPU 驱动跨节点 RDMA–NVMe 引擎将缺页读取隐藏在层间计算之内。[MFlashKV 原文，§4–§8](https://github.com/MiniMax-AI/MFlashKV/blob/main/docs/MFlashKV-MiniMax.pdf) · 关联笔记：[MiniMax-M4（MSA2）](../../05_Model_Architecture_and_Reasoning/MiniMax-M4/minimax-m4.md) · [HiSparse](../HiSparse/hisparse.md)

## MFlashKV Overview

### Architecture and Request Lifecycle

MFlashKV 将状态划分为 **Serving GPU HBM** 与 **Disaggregated SSD Pool** 两级，不再设置 Host DRAM KV 缓存层（§4.1，pp.10–11）。存储端仅在 pinned host memory 或存储节点 GPU HBM 中暴露已注册的 NVMe 提交/完成队列（SQ/CQ）、4-byte doorbell 寄存器映射以及按队列深度定容的有界 staging slots（例如深度 256 的队列仅需 1 MiB payload staging 与 20 KiB SQ/CQ，容量不随历史长度增长），数据路径上两端均无 per-I/O CPU 介入（§4.1，p.11；§7.1，p.19）。

| 数据类型 | Decode GPU HBM | 分离式 SSD 池 | 驻留与格式说明 |
| :--- | :--- | :--- | :--- |
| 模型权重与运行时缓冲 | 完整常驻 | 不存 | 推理计算必需 |
| Layer 0–1 主 KV | **完整常驻**（不卸载） | 不依赖其卸载 | 前两层无更早两层的残差源，原地索引并保留在 HBM（§5.2，p.13；§6.1，p.17） |
| Sink / Local / 未满 Tail 主 KV 块 | **Pinned 常驻**，不进 LRU | 填满 16 tokens 后异步写回（FUA） | 未满 16 tokens 的 tail 块仅留在 HBM，凑满 4 KiB 后落盘（§5.4，p.14；§7.2，p.21） |
| Layer 2–67 历史主 KV | **仅存活跃会话的有界热点子集**（Global Exact-LRU 池） | **全集群活跃与暂停会话的完整历史** | 两侧格式与粒度一致：16-token FP8 shared-KV 恰为 4,096 B（4 KiB），SSD 上按 4 KiB 条带化分布；1 个缺失块 = 1 次 SSD 页读 = 1 个 HBM 槽位（§4.1，p.11；§5.4，pp.14–15） |
| 压缩索引键（4:1 Softmax Pool, FP4） | **活跃会话全历史常驻**（18 B/token/layer） | **持久化存储**（跨轮/暂停恢复与前缀复用） | 活跃 decode 期间索引绝不从 SSD 按需读取，避免选块等待存储 I/O（§4.1，p.11；§5.3，p.14） |

分离式 SSD 池跨越计算节点与存储节点的 NVMe SSD，本地盘与远端盘统一通过 RDMA 访问（本地盘经 RNIC loopback），从而将 KV 物理位置与消费 GPU 解耦（§4.1，p.11）。在 Prefill–Decode 分离部署下，两阶段按并发与访存特征分别使用这一两级结构（§4.1，p.11）：

* **Prefill**：计算受限、活跃并发远低于 decode，单请求完整 KV 可容纳于 prefill HBM。新轮次到达时，运行时查找命中前缀并通过 I/O 引擎从 SSD 池异步加载历史主 KV 与压缩索引键入 prefill HBM；计算完成后将新生成的 KV 与索引异步写回 SSD 池，同时经 RDMA 用尾部选中块预热 decode 缓存（§6.3）。
* **Decode**：高并发批处理且每步动态选块，decode 节点永不迁移完整历史，仅在 HBM 保留活跃会话的压缩索引与有界缓存工作集，逐层按需拉取缺失块；填满的 decode KV 块异步写回 SSD 池（§7.2）。会话因工具调用暂停时，待后台写回完成即可回收全部 HBM 状态，后续轮次可在集群任意节点恢复。

![MFlashKV 系统架构与单步解码逐层 KV 读取路径](./images/figure-6.png)

MFlashKV Figure 6（p.10）。单步解码中每个卸载层 $\ell$ 由 GPU 侧三大模块（lookahead indexer、cache planner、GPU-driven I/O engine）沿步骤 ❶–❽ 驱动：

1. **❶–❷ 提前选块**：层 $\ell - 2$ 的 pre-MoE 状态送入层 $\ell$ 的训练适配 indexer，与前序计算并行扫描 HBM 中的 4:1 FP4 压缩索引，产出最终 Top-$k$ 块 ID，无需目标层二次索引或纠偏读；
2. **❸ 缓存规划**：Cache planner 去重、将命中块映射到 HBM 槽位、为缺失块预留槽位，并向 I/O 引擎交付 miss batch；
3. **❹ 异步提交**：I/O 引擎的 submit 阶段（`issue`）经 RDMA 向目标 NVMe SQ 写入读命令并敲响 doorbell 后立即返回，SSD 自主将 4 KiB 页读入 staging slots；
4. **❺–❽ 完成与计算**：层 $\ell$ 开始前，completion 阶段（`finish`）检查 NVMe CQ（❺），将 4 KiB 页从 KV staging slots（❻）搬入已预留 HBM 槽位（❼），就绪后执行层 $\ell$ 的稀疏 attention（❽）。

### Per-Layer Time Budget

对于卸载层 $\ell$（$\ell \ge 2$），层 $\ell - 2$ 的 pre-MoE 状态就绪后，主路径还需执行层 $\ell - 2$ 的 MoE 块以及整个中间层 $\ell - 1$，为层 $\ell$ 提供的总时间预算为（§4.2，式 (1)，p.11）：

$$
A_\ell = T_{\ell-2}^{\text{MoE}} + T_{\ell-1}^{\text{layer}}.
$$

记 $T_\ell^{\text{sel}}$ 为选块与缓存规划耗时（❶–❸），$T_\ell^{\text{fetch}}$ 为缺失块从提交 SSD 读取到写入 HBM 的总耗时（❹–❼）。只要 $T_\ell^{\text{sel}} + T_\ell^{\text{fetch}} \le A_\ell$，层 $\ell$ 的 attention 即不受阻塞。论文为两阶段各分配独立窗口，给出充分调度条件（§4.2，式 (2)，p.11）：

$$
T_\ell^{\text{sel}} \le T_{\ell-2}^{\text{MoE}}, \qquad T_\ell^{\text{fetch}} \le T_{\ell-1}^{\text{layer}}.
$$

将总不等式拆分为两个独立窗口基于两方面考虑：

* **硬件资源错峰对齐（§5.2，p.13；§7.2，p.20）**：专家并行时，层 $\ell - 2$ 的 MoE 包含 all-to-all 通信，索引扫描与缓存规划可以利用这段时间的空闲 SM。若选块超出窗口，就会挤占后续读取时间，并与层 $\ell - 1$ 的计算争抢 SM。将读取拆成 `issue` 和 `finish`，则能让 GPU 在两者之间执行层 $\ell - 1$ 的计算。
* **模块目标解耦（§4.2，p.12）**：§5 负责打开 $A_\ell$、将 $T_\ell^{\text{sel}}$ 压入源 MoE 块并消除亚页读放大；§6 通过缓存规划与预热压低 $T_\ell^{\text{fetch}}$ 中的缺失块数；§7 通过 GPU 驱动跨节点 I/O 引擎压低 $T_\ell^{\text{fetch}}$ 中的单批读取耗时。

该条件**充分但不必要**：只要总和不超过 $A_\ell$，一阶段的富余时间（slack）可吸收另一阶段的轻微超时（例如前 4 个 dense 层无 MoE all-to-all 空隙，§5.2，p.13）。此外，该预算**仅影响性能而非正确性**：attention 显式等待数据就绪依赖，读取超出预取窗口只会引入延迟，不会丢弃已选中的块（§4.2，p.12）。

![第 ℓ 层的选块、预取与前两层计算的时间关系](./images/figure-8.png)

MFlashKV Figure 8（§5.2，p.13）。沿 KV fetch 行看，图中将 `finish` 画在第 $\ell-1$ 层 MoE 尾部，与斜线标出的最后一次 all-to-all 重叠。它相对 `issue` 推迟了，却仍早于这一层计算结束。图中画出了 `finish` 指向第 $\ell$ 层 attention 的箭头，说明谁必须等它。图中没有画出另一端的依赖，即[哪个计算节点完成后才允许它启动](#gpu-driven-kv-prefetch)。

### Comparison with Host-DRAM Offloading (HiSparse)

MFlashKV 与 [HiSparse](../HiSparse/hisparse.md) 在顶层共享同一方向——完整历史驻留慢速大容量层、Indexer 常驻 GPU、HBM 维护有界热点 LRU 缓存，不永久丢弃历史。但存储介质从本机 Host DRAM 迁移至跨节点分离式 SSD 池后，随机读延迟放大 1–2 个数量级且转为 4 KiB 块设备语义，不能仅替换后端介质，而须在模型、缓存与传输层全栈重构：

| 维度 | HiSparse（HBM + 本机 Host DRAM） | MFlashKV（HBM + 跨节点分离式 SSD 池） |
| :--- | :--- | :--- |
| 模型耦合 | 黑盒模型，不改模型也不压缩索引 | 续训时先启用 2-layer pre-MoE lookahead，再启用 4× Softmax Pool。压缩索引采用 FP4（缩小 14.2×），主分支 shared-KV 按 16-token = 4 KiB 页对齐（§5） |
| 预取机制 | 以目标层同步取回为主；精确预取依赖模型恰好存在跨层共享选块（anchor 层自身无法预取） | 每层（$\ell \ge 2$）原生提前 1.5 层给出独立且最终的 Top-$k$，无二次索引与纠偏读（§5.1–§5.2） |
| 缓存与冷启动 | Per-request per-layer 独立固定分区，无 prefill 预热 | 单卡无分区 Global Exact-LRU 池 + Prefill 尾部 Top-$k$ RDMA 预热（§6） |
| 缺页 I/O 路径 | 单个同步融合 CUDA resolve kernel 内直接由 GPU 线程拷贝 pinned host DRAM | 拆分 Planner + `issue`（单边 RDMA 写远端 NVMe SQ/doorbell 后即退出）+ `finish`，两个 kernel 之间无需 GPU 常驻轮询，远端无需 CPU 代理（§7） |
| 集群扩展与容量 | 单机本地 DRAM 孤岛，换节点会重复缓存前缀并迫使调度绑定原节点 | 全集群共享分离式 SSD 池，任意 decode rank 均可拉取任意会话历史，解耦容量与计算（§4.1、§8.2） |

在 §8.1–§8.2 的对照实验中，作者构造了比原生 HiSparse 更强的基线 `MFlashKV (DRAM)`（复用 MFlashKV 的 2 层前瞻与全局 LRU，仅将 SSD 池替换为每 decode 节点 1.4 TB pinned Host DRAM 并以 HiSparse 式 GPU copy kernel 读取）：在 1,152 并发会话时各节点 1.4 TB DRAM 即饱和（42.9K tok/s），且跨节点无池化导致前缀亲和调度引发 DP rank 负载不均；MFlashKV 借助分离式 SSD 池在同一负载下达 47.6K tok/s（读等待 0.8%），并继续扩展至 1,920 并发、53.8K tok/s（25 ms 中位 TPOT 目标下比 DRAM 基线高 25%）（§8.2，Table 3，p.23）。关于为何不保留 Host DRAM 作为中间层，§9（p.29）指出离散 GPU 命中 Host DRAM 仍受限于 PCIe 带宽，当 SSD 盘数与并发读足够多时，SSD 阵列可逼近同一 PCIe 带宽上限；一旦协同设计将 SSD 读延迟隐藏于计算窗口内，省去单位成本高约 22 倍的 Host DRAM KV 层即可显著简化架构。

## Two-Layer Lookahead

### Index Branch

第 10 层刚做完 attention，第 12 层的输入还要经过两个 MoE 和一次 attention 才能得到。此时要启动第 12 层的 SSD 预取，必须先知道它会读哪些历史块。MFlashKV 把**第 12 层自己的索引 Q、K 投影**接到第 10 层 attention 残差相加之后、MoE 之前。历史 token 也走过这条路径，所以第 12 层的历史索引键已经在 HBM 中，可以立即打分。

![第 ℓ 层索引分支读取早两层的残差，主注意力直接消费选出的块 ID](./images/figure-7.png)

[MFlashKV Figure 7、式 (3)，pp.12–13](https://arxiv.org/pdf/2612.09588#page=12)。沿图中下方虚线看，第 $\ell$ 层取早层残差 $x_{\ell-2}^{\mathrm{pre}}$，用自己的 RMSNorm、投影和位置编码 $f_\ell^Q,f_\ell^K$ 生成当前 token 的索引向量。$\operatorname{sg}$ 表示停止梯度。

$$
q_\ell^{\mathrm{idx}}=f_\ell^Q(\operatorname{sg}(x_{\ell-2}^{\mathrm{pre}})),\qquad
k_\ell^{\mathrm{idx}}=f_\ell^K(\operatorname{sg}(x_{\ell-2}^{\mathrm{pre}})).
$$

当前索引 Q 与历史压缩索引键匹配，取每个 16-token 块在 16 个索引头和块内压缩键上的最大点积，选出 128 个块。当前索引 K 则加入后续池化所用的键序列。图中左侧的主分支仍等到第 $\ell$ 层才用本层输入生成主 Q 和新 KV。新 KV 留在本地，历史 KV 按提前确定的块 ID 读取。**到达目标层后不再选第二次**，因此漏掉的关键块也没有纠偏读来补救。

### Lookahead Training

早层残差含有多少检索信息，可以先固定索引参数，只换输入。按目标层归一化后，早层与目标层表示的余弦相似度可达 0.85，部分超过 0.90。直接换成提前两层的 pre-MoE 残差时，典型层仍能选中原集合的 84%，但早期检查点的 RULER-32K 多键检索（MK）准确率从 81.8% 降到 70.2%，同长度的 QA2 仅从 50.8% 降到 50.0%。[MFlashKV §3，Figure 5](https://arxiv.org/pdf/2612.09588#page=9) · [MSA2 §3.3.2，Table 5](https://arxiv.org/pdf/2612.07395#page=17)

表示相似、选块重合与检索成功是三个不同的问题。索引器原先用目标层输入训练，中间几次残差更新即便对整体方向影响小，也可能改变投影后相近块的排名。**块重合率对每个块等权，检索任务对各块的依赖却可能相差很大。** 例如只交换第 128 和 129 名，重合率仍有 $127/128 \approx 99.2\%$。若出局块是唯一含答案的历史块，这一层就无法直接读到它。这是解释指标差异的假设例子，实验没有逐块归因。

适应训练保留目标层作为教师。图 7 上方的 KL 路径只在训练时使用。第 $\ell$ 层主注意力在入选 token 上算完后，将 128 个主头按每 8 个一组平均注意力概率，得到 16 份停止梯度的教师分布。各索引头用 KL 拟合对应组，另用跨头 LSE 正则让不同头的原始分数可以直接比较。这样可以训练连续分数，无需对离散的 Top-$k$ 操作求导。未入选块没有直接监督，训练也不要求复刻切换前的块 ID。[MSA2 §3.2.2，式 (9)–(12)](https://arxiv.org/pdf/2612.07395#page=10)

KL 梯度只更新索引分支，不传回早层残差或共享的 RMSNorm 权重。主干继续按语言模型目标训练。作者在第 14,500 步切换输入，保留索引投影与归一化权重、优化器状态、学习率计划和 KL 系数，无需重新预热。后续才启用 4× Softmax Pool，届时将教师概率按窗口求和，改做窗口级蒸馏。[MFlashKV §5.5](https://arxiv.org/pdf/2612.09588#page=15)

![切换前后的语言模型损失、梯度范数与 RULER 多键检索准确率，横轴为相对切换点的训练 token 数](./images/msa2-figure-6.png)

[MSA2 Figure 6，§3.3.3](https://arxiv.org/pdf/2612.07395#page=17) 与 [MFlashKV Tables 4–5](https://arxiv.org/pdf/2612.09588#page=26)。这组续训使用后期长上下文检查点，与上面的免训练实验起点不同。切换后相同批次的 LM loss 平均只增加 0.002，梯度范数短暂上升后回落。32K MK 在首次评测已追平切换前的 100%。图 (c) 的 128K MK 更能看出适应过程。

| 评测时点 | 切换后累计训练量（按图估读） | RULER-128K MK |
| --- | ---: | ---: |
| 切换前最近一次 | — | 98.0% |
| 首次评测（第 15,000 步） | 约 130B tokens | 97.6% |
| 第二次评测 | 约 270B tokens | 约 98.4% |
| 第 17,500 步 | 约 800B tokens | 99.8% |

第二次评测已经超过切换前的 98.0%。离散评测只能说明到这个时点已经恢复，无法确定最低训练量。这些 token 属于原训练计划中的整段续训。论文未报告不开前瞻时达到相同质量所需的对照训练量，因此无法从曲线折算前瞻额外消耗的 GPU 小时。

### Lookahead 与 IndexShare

以第 12 层为例，[IndexShare（IndexCache）](../../01_Attention/IndexCache/indexcache.md) 传给后续层的是**选好的位置**，前瞻传给目标层索引器的是**用于选块的残差**。假设第 10–13 层按一组共享，第 10 层运行一次索引，另外三层跳过扫描。四层仍各自读取这些位置上的主 KV，独立计算注意力。

| 同一 query 的第 10–13 层 | IndexShare（四层共享示例） | 2-layer lookahead |
| --- | --- | --- |
| 索引扫描与缓存 | 一次扫描，只保留组首层的索引键 | 四次扫描，各层保留独立索引键 |
| 训练时的检索需求 | 一个索引器兼顾四层，固定预算下各层可能争用候选位置 | 各层独立选块，但只能利用早两层已有的信息 |
| 历史 KV 预取 | 组首层选完后可预取后三层，组首自身仍要等选块 | 四层分别从第 8–11 层的 pre-MoE 状态启动选块 |

[GLM-5.2 模型卡](https://huggingface.co/zai-org/GLM-5.2) 将 IndexShare 链接到 IndexCache。[IndexCache §3.2，命题 1](https://arxiv.org/pdf/2603.12201#page=6) 证明，训练版对多层分别计算 KL，索引器得到的梯度等价于拟合这些层的平均注意力分布。即使拟合完全准确，若两层各自只需要一个不同的块，共享 Top-1 也只能满足其中一层。

[MSA2 附录 D，p.44](https://arxiv.org/pdf/2612.07395#page=44) 中，相邻层在 32K 历史下仍有超过 60% 的选块重合率，直接复用前层位置却使多键检索准确率接近零。这个实验只检验了 MiniMax 模型上的免训练直接复用，不能据此判断经过[共享分组搜索或多层蒸馏](https://arxiv.org/pdf/2603.12201#page=5)的模型表现。

## MFlashKV Cache Planner

由于式 (2) 的读取窗口 $T_\ell^{\text{fetch}} \le T_{\ell-1}^{\text{layer}}$ 在任意上下文长度下都只有一层计算时间，且整个 GPU batch 必须等最晚到达的缺失块就绪后才能开始 attention，缓存规划器需要同时提高**平均命中率**（压低总 SSD 读流量）与**最差层命中率**（保证最繁忙层的全 batch 缺失量仍能落入单层窗口）。命中率按去重后的历史块统计：一个请求在单层单步中的命中率，是指将其多个投机解码（speculative decoding）query token 选出的 Top-$k$ 历史块合并去重后，已在 HBM 中的比例（§6，p.16）。

### Global Exact-LRU Pool

对 1,533 条生产环境 MFlashKV 解码轨迹（历史长度 64K–512K+ tokens）的回放表明，稀疏选择具有很强的时间局部性：每个请求 8 个投机 query token、各自选 128 个块（共 1,024 次选择），去重后在 64K 至 512K+ 历史长度下平均仅落在 **294–311 个 distinct blocks** 上，且下一步解码会重选其中约 **2/3**（§6.1，p.16）。较小的慢变工作集使有界 HBM 缓存能够吸收大部分历史读取。

但缺失在层间与请求间严重倾斜。记配额 $Q$ 为每请求每层的平均缓存 token 数；在 $Q = 32\text{K}$ 且按请求、按层独立分区时，最差层的缺失率约为平均层的 2 倍、最冷层的 6 倍，在 L5–L8 与 L64 形成两处低谷（哪个低谷更深随 $Q$ 与上下文长度变化）；同时并发批次中新请求与短请求的分区大量闲置，长请求则在各自小分区内频繁抖动（§6.1，p.16）。

![四种精确 LRU 池化范围与无限缓存下的逐层命中率](./images/figure-10.png)

MFlashKV Figure 10（p.16）。$Q = 32\text{K}$ tokens/req/layer、64 个并发混合长度请求（decode step 40 之后，3 次请求顺序均值）下，四种等总容量精确 LRU 池化范围与无限缓存的逐层命中率；当 $Q \ge 48\text{K}$ 时全局池匹配无限缓存。

| 池化范围 | 平均命中率 | 最差层表现与原因 |
| :--- | :---: | :--- |
| Per-req Per-layer（独立分区） | 91.9% | L64 降至 85.2%、L5–L8 最低 85.5%；层间与请求间均无法调剂 |
| Cross-req Per-layer（跨请求、按层独立） | 93.1% | 将新/短请求闲置槽位让给长请求，平均命中率增幅大于跨层池化；但并发请求共享相同热点层，两处低谷几乎不变 |
| Per-req Cross-layer（单请求、跨层共享） | 92.5% | 将冷层槽位挪给热层以抬高低谷，贡献了最忙层读量下降中的 24%；但无法利用其他请求的空闲槽位 |
| **Global（单卡全局共享池）** | **93.8%** | **兼得两者**：最差层升至 **89.3%**（L64 升至 **92.9%**）；64 请求合计最忙层每步平均仅读 **3.1K blocks（P99 为 4.3K）**，比独立分区少 **30%**，低于 2 倍 HBM 独立分区的读量 |
| *Infinite（不驱逐上界）* | *95.2%* | *L5–L8 仍止步于 91.5%，剩余低谷属首次访问缺失（first-touch misses），非容量问题，须靠预热缓解* |

因此，MFlashKV 将每张 decode GPU 扣除模型权重、运行时缓冲、压缩索引与常驻 HBM 的 Layer 0–1 KV 后的剩余显存，全部划入**一个无分区的全局精确 LRU 池**，由所有卸载层与所有活跃请求共享（§6.1，p.17）。该设计的首要收益在于**容量弹性**而非单步延迟：

* 在固定 64 请求/rank（平均历史 114K tokens、512 decode steps、每步接受 4 token）的配额扫描消融中，将 $Q$ 从 64K 压低超 5 倍至 12K 时，SSD 读取量增至 6 倍但步长耗时增幅不超过 **1.7%**；到 8K 时增幅 7–8%，6K 时 18–24%；直至 4K 低于单步 294–311 个 distinct blocks 后步长才恶化 3.8–5.6 倍。全局池比单请求跨层池（request-local）少读 **1–10%**（§6.1，p.17；§8.3，Figure 14(d)，p.24）。
* 精确 LRU 不能驱逐待执行规划选中的块，因此按层独立分区（如 HiSparse）必须为每一层单独预留本层单步最坏工作集（最高达 16.4K tokens/层；1,533 条轨迹中单请求最忙层平均需 9.2K tokens），在 $Q = 8\text{K}$ 时 85% 的轨迹会溢出。跨层共享池只需在所有层的 sink/local 块之外，额外预留**在途两层**的最坏工作集（2,844 blocks 均摊到 66 个卸载层，仅 0.7K tokens/层）（§8.3，pp.24–25）。
* 单一全局池免去了请求进出时的动态分区重配，且共享相同前缀的请求天然复用缓存块（上述回放未计入该额外收益）（§6.1，p.17）。

### Per-Layer Planning

对于每个卸载层，规划器在层 $\ell$ 的 Top-$k$ 就绪后于 side stream 上与层 $\ell - 2$ 的 MoE 并行运行（开销计入 $T_\ell^{\text{sel}}$），将整批选择转换为 attention 使用的 block table、新 token 的写入槽位，以及交给 I/O 引擎的 miss list（§6.2，p.17）。

维持**精确（exact）**冷热顺序的原因在于它允许**无需 per-slot pin 的安全驱逐**，但在数百万槽位上维护逐槽位链表会导致 GPU 侧严重指针追逐。MFlashKV 用三项机制在 GPU 上落地精确 LRU（§6.2，p.17）：

* **256-slot descriptor 列表与双缓冲压缩**：将槽位按每 256 个槽位一组组织为 descriptor，整池按 cold-to-hot 顺序排列。每次规划并行将本层命中块移至 hot 端，并从 cold 端为缺失块申领槽位，保持跨规划的严格冷热序；命中迁出后变得稀疏的 descriptor 压缩（compact）进第二缓冲区，再切换为当前生效顺序。
* **$O(1)$ 历史失效**：每个缓存块记录其所属历史的 `generation` 版本号。释放某条历史时只需递增对应计数器，其全部旧块在 $O(1)$ 时间内逻辑失效，随老化在 cold 端自然回收。
* **免 per-slot pin 的驱逐保护**：sink 与 local 块、待异步写回 SSD 的块以及借给预热的槽位会暂时移出 LRU 链，直到释放后再归还。正在读取或等待 attention 消费的块则留在 LRU 链中，由精确冷热序直接保护——规划按层消费顺序执行，任何时刻至多有两个已规划层等待 attention，每次规划都将本层块移至 hot 端，且池中预留了两层最坏工作集的空间，因此 cold 端的驱逐指针不可能触及在途块，无需逐槽检查。

单层规划分为三个 GPU 阶段，并配合 **3 槽环形 block table**（1 个执行中、至多 2 个提前规划）留在设备执行图（device execution graph）内部（§6.2，p.17；§7.2，p.21）：

1. **Resolve**：跨投机 query token 以及跨共享前缀的请求对块 ID 去重；
2. **Access**：直接服务常驻 HBM 的 pinned 块（sink 与 local 块），并在单次并行扫描中把命中块移到 hot 端、为每个 distinct miss 从 cold 端预留槽位；
3. **Emit**：写出 block table，并为每个 distinct miss 生成一条存储读请求。由此 I/O 引擎无需决定缓存槽位，`finish` 阶段直接把 staging 中的 4 KiB 页搬入已预留槽位。

### Prefill Warm-Up

从 prefill 转入 decode 的请求面临冷启动：decode 缓存初始为空，第 1 步解码对所有选中的历史块全部缺失，读取量约为 $Q = 32\text{K}$ 稳态步的 **12 倍**；第 2 步命中率虽显著跳升，但后续爬坡缓慢，20 步后仍低于 91.5% 的稳态水平。由于多轮智能体中存在大量短 decode 轮次，冷启动将单请求整轮平均命中率从稳态的 **91.5%** 拉低至 **81.6%**（§6.3，pp.17–18）。

![不同预热策略下的命中率爬坡曲线与首步命中率-预加载量权衡](./images/figure-11.png)

MFlashKV Figure 11（p.18）。$Q = 32\text{K}$、单请求独立分区回放，预加载上限为每层 2,048 blocks（8 MiB，68 层合计 544 MiB/req）。(a) 解码长度 $\ge 60$ 步的请求在前 20 步的命中率变化；(b) 全请求第 1 步命中率与预加载字节数的关系，Top-$k$ union 曲线沿 prefill 末尾 token 数 $x \in [1, 1024]$ 变化。

| 预热策略（上限 544 MiB/req） | 预加载量 | 第 1 步命中率 | 特征与局限 |
| :--- | :---: | :---: | :--- |
| Random（随机历史块） | 512 MiB | 18% | 填满整个缓存仍几乎无效 |
| Recent KV（末尾连续 KV） | 16K / 32K (544 MiB) | 16K: 40% (128K–192K) → 30% (>512K)；32K: 49% | 随上下文增长衰减，无法覆盖早期关键历史块 |
| **Top-$k$ union（Prefill 末尾 $x$ token 选中块并集）** | $x=64$: 259 MiB；$x=512$: 512 MiB | **$x=64$: 74%** (>512K 仍 >71%)；**$x=512$: 84%**（第 2 步即达 **90%**） | 直接复用 prefill 稀疏选择捕获任意位置的显著块；$x=1024$ 在上限下增量不足 0.4 个百分点 |

基于上述规律，MFlashKV 采用 **Best-effort Tail Warm-up**（§6.3，p.18）：

* **仅取新算尾部**：设 $L_{\text{ext}}$ 为 prefill 实际新计算的 prompt token 数（不含前缀缓存命中部分）。系统只使用最后 $\min(L_{\text{ext}}, 512)$ 个新算 token 选中的历史块，按单层配额截断（$Q = 32\text{K}$ 时为 2,048 blocks）。每层通过 kernel 对每个块执行 `atomicMax` 记录最后一个选中它的尾部 token 位置，超限时优先保留最近被选中的块。
* **短扩展免重算**：当 $L_{\text{ext}}$ 较短（如简短追问或工具返回）时直接使用现有尾部，无需为已缓存前缀存储或重算选择。即使仅 16 个尾部 token，也能把第 1 步命中率提升至 **61%**（高于填满 32K recent KV 的 49%，预加载量不足其 1/4），且总搬运字节仅增加 4%。
* **fetch 窗口外传输与间隙挂载**：请求加入 decode batch 前，prefill 通过 GPU-to-GPU RDMA 将预热块从自身 HBM 直接写入 decode GPU 全局池从 **cold 端借出**的槽位；在两次 decode step 间隙，decode 将这些块安装到 **hot 端**、与池中其他请求已有缓存去重，并把未用或过期的槽位归还 cold 端。

完整 512-token 尾部预热将单请求整轮平均命中率从 **81.6% 提升至 90.5%**，并使 **decode 期 SSD 读取量下降 25%**，代价是每个请求在首步 decode 之前、所有 fetch 窗口之外增加一次 512 MiB 的 GPU-to-GPU RDMA 传输（§6.3，p.18）。

## GPU-Driven KV Prefetch

**没有常驻轮询，GPU 怎么知道何时启动 `finish`？** 执行图可以按模型计算进度启动检查，SSD 无需先发通知。第 $\ell$ 层的选块与缓存规划在第 $\ell-2$ 层的 MoE 期间展开，规划器提前把缺页及目标槽位写入设备内存。即使每步缺页数变化，运行时也能重放同一张图。只要请求已经提交、目标槽位可安全写入，取回这些块就不依赖第 $\ell-1$ 层专家 GEMM 的结果。真正需要同时等计算结果和 KV 的是第 $\ell$ 层 attention（§5.2、§7.2）。

[官方读示例](https://github.com/MiniMax-AI/MFlashKV/blob/839b4521682330b5d88a4cdbbef593831fce250f/examples/cuda/read.cc#L15-L18)在同一条流上连续调用 `submit_batches` 和 `finish_batches`。[外层代码](https://github.com/MiniMax-AI/MFlashKV/blob/839b4521682330b5d88a4cdbbef593831fce250f/examples/cuda/common.hpp#L108-L115)把两者捕获进同一张 CUDA Graph，一次提交整张图。图中没有模型计算隔开它们，所以 `issue` 一退出，`finish` 就可以执行。可见 CUDA Graph 本身不会自动推迟 `finish`。

[`finish_batches`](https://github.com/MiniMax-AI/MFlashKV/blob/839b4521682330b5d88a4cdbbef593831fce250f/src/cuda/batch_kernels.cu#L142-L159) 在调用方指定的流上启动完成内核。若要复现 Figure 8 中的重叠关系，可以用[跨流事件](https://github.com/MiniMax-AI/MFlashKV/blob/839b4521682330b5d88a4cdbbef593831fce250f/API_IOLINK.md#L65-L72)给 `finish` 增加一个前驱 $X$。下面是图捕获时的伪代码（AI 推演，省略选块、规划和错误处理）。

```cpp
// 从 compute 开始捕获，假设本层缺页列表已就绪
cudaEventRecord(fork_io, compute);
cudaStreamWaitEvent(io, fork_io, 0);    // I/O 流加入同一张图
submit_batches(..., io);                // 提交第 ℓ 层的读请求
run_to_X(compute);                      // 第 ℓ−1 层计算到 X
cudaEventRecord(progress, compute);
cudaStreamWaitEvent(io, progress, 0);   // issue 和 X 都完成后，才可执行 finish
finish_batches(..., io);
cudaEventRecord(kv_ready, io);
run_remaining_moe(compute);             // 与 finish 之间没有依赖，可并行
cudaStreamWaitEvent(compute, kv_ready, 0);
attention_next_layer(compute);
```

$X$ 只标记计算进度。把它移到 MoE 入口，`finish` 有整个 MoE 可以利用，但若 SSD 仍忙，GPU 会更早开始轮询。移到 MoE 尾部，可以让 SSD 多独立工作一段时间，同时给搬运留出最后一段通信窗口。若同流排成 `issue → 整层计算 → finish`，即使 SSD 早已读完，取回 KV 的工作也得等到整层结束才开始。[作者公开了传输核心](https://github.com/MiniMax-AI/MFlashKV/issues/13#issuecomment-7579149478)，未给出内部推理图中 $X$ 的具体位置。

![跨节点读请求从提交到 KV 在 HBM 可见的时序](./images/figure-12.png)

MFlashKV Figure 12（§7.2，p.20）。**No resident polling** 指 `issue` 返回到 `finish` 开始之间无需 GPU 持续查询这批请求。SSD 把页写入远端暂存区并发布完成项（CQE）后，数据仍需传回本地。若读已完成，`finish` 可用一条 RDMA 请求链取回 CQE 和 KV 页。公开 CUDA RoCE 实现（`839b452`）在 [`finish` 内部](https://github.com/MiniMax-AI/MFlashKV/blob/839b4521682330b5d88a4cdbbef593831fce250f/src/cuda/batch_kernels.cu#L92-L101)检查两种完成状态。

1. [`await_nic`](https://github.com/MiniMax-AI/MFlashKV/blob/839b4521682330b5d88a4cdbbef593831fce250f/src/cuda/rdma.cuh#L162-L195) 轮询本地网卡完成队列，确认本轮 RDMA 操作完成。拿到远端 NVMe CQ 快照时，快照中可能还缺部分 SSD 完成项。
2. [`finish_roce`](https://github.com/MiniMax-AI/MFlashKV/blob/839b4521682330b5d88a4cdbbef593831fce250f/src/cuda/batch.cuh#L112-L162) 检查快照，若本轮请求的完成项未收齐就重新发起 RDMA 读取，直到收齐、出错或超时。

因此，同一张图可以处理快慢两种读请求。回放到 $X$ 时，若 SSD 已完成，`finish` 仍要等网卡把页取回。若 SSD 还没完成，`finish` 还要重查 NVMe CQ。**图依赖决定何时开始检查，完成项决定检查能否通过。**

### KV Prefetch Performance

![跨节点 KV 预取的批处理、调用耗时与推迟完成带来的计算收益](./images/figure-16.png)

MFlashKV Figure 16（§8.5，pp.27–28）。(a)、(b) 使用单 GPU 从另一节点读取预读过的小工作集，每块 4 KiB，侧重传输和队列控制开销。(c) 测量并发模型计算受到的影响。

* **(a) 批量提交与多盘并行**。单盘合批共用一次 SQ 尾门铃更新，读 1 块需 65.6 μs，读 64 块共 137.02 μs，摊到每块 2.14 μs。固定每盘 64 块，扩到 8 盘并行读取 512 块只需 176.13 μs。图中的 2.7× 以单块延迟为基准。
* **(b) 完成调用耗时**。8 盘共读 150 块，三根柱子共用无间隔整批耗时中位数 110.11 μs 作分母。`issue` 耗时 16.22 μs（15%）。立即调用 `finish` 和人为间隔 500 μs 后调用 `finish` 的中位耗时分别为 91.52 μs（83%）和 43.01 μs（39%）。计时从调用开始，排除了间隔。两者之差不能直接当作轮询时间或端到端收益。
* **(c) 并发计算干扰**。为第 32 层预取相同的 KV 时，将 `finish` 从紧跟 `issue` 推迟到前向中的常规位置，第 31 层前向耗时中位数降低 16.0–75.2 μs（2.8%–5.6%）。折线是将单层节省量乘以 66 个卸载层得到的**估计值**（每步 1.1–5.0 ms），柱形是它占 SSD 方案实测每步耗时的比例（2.7%–4.4%）。

这解释了 Figure 8 中 `finish` 为什么画在 MoE 尾部（AI 解读）。由 (c) 看，紧跟 `issue` 启动会拖慢同时运行的上一层。由 (b) 看，即使给 SSD 留出很长的独立工作时间，检查和搬运仍有开销，等到 MoE 全部结束才做就会推迟下一层。把 `finish` 放在尾部有机会兼顾两者。**500 μs 只是 (b) 的人为间隔，(c) 没有给出常规启动点，更没有证明 MoE 尾部最优。**

### Finish Scheduling and Attention Latency

以 `issue` 返回为零点，此时上一层还剩 $C_0$ 的独立计算时间。若 `finish` 在时刻 $s$ 开始，设并发竞争使计算多花 $I(s)$，从启动到 KV 可用耗时 $F(s)$。忽略其他依赖，[下一层 attention 的最早开始时刻](../../../Foundations/02_Inference_and_KV_Cache/kv-prefetch-overlap.md)取两条路径中较晚的一条（AI 推导）：

$$
A(s)=\max\bigl(C_0+I(s),\ s+F(s)\bigr).
$$

用一组假设值比较三种调度。设 $C_0=500$ μs，SSD 在 350 μs 写完最后一页，简化为等页到齐后统一检查并搬回，用时 80 μs。三种调度下计算分别多花 60、10、0 μs。表中均为示意值。

| 启动位置 | 计算结束（μs） | KV 就绪（μs） | 计算结束后等 KV（μs） | attention 开始（μs） |
| --- | ---: | ---: | ---: | ---: |
| 紧跟 `issue` | 560 | 430 | 0 | 560 |
| MoE 尾部，400 μs 启动 | 510 | 480 | 0 | 510 |
| 整层结束，500 μs 启动 | 500 | 580 | 80 | 580 |

在这个例子里，立即启动让 KV 比 MoE 尾部启动早 50 μs 就绪，attention 却晚了 50 μs。两种调度都让 KV 赶上了计算，继续抢时间搬页只会增加余量。若把 `finish` 推迟到整层结束，又会把 80 μs 的搬运与检查全部留给下一层等。**选择启动点的目标是让两条路径尽早汇合。**
