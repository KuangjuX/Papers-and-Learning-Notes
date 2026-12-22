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

多轮智能体在推理与工具调用间累积数百 K token 的上下文历史，稀疏注意力虽将单步计算限定在固定块预算内，但相关块跨轮次与解码步动态变化，仍须保留完整 KV 历史（§1–§2，pp.3–6）。MFlashKV 通过模型–存储协同设计，在不含主机 DRAM 缓存层的 **HBM–SSD 两级存储**上服务块稀疏注意力：以训练适配的 2 层前瞻提前暴露每层最终读集合，以 4× Softmax Pool + FP4 压缩将全历史索引留在 HBM，以 4 KiB 页对齐的 shared-KV、全局精确 LRU 缓存规划与 GPU 驱动跨节点 RDMA–NVMe 引擎将缺页读取隐藏在层间计算之内。[MFlashKV 原文，§4、§6](https://github.com/MiniMax-AI/MFlashKV/blob/main/docs/MFlashKV-MiniMax.pdf) · 关联笔记：[MiniMax-M4（MSA2）](../../05_Model_Architecture_and_Reasoning/MiniMax-M4/minimax-m4.md) · [HiSparse](../HiSparse/hisparse.md)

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
3. **❹ 异步提交**：I/O 引擎的 submit 阶段（`issue`）经 RDMA 向目标 NVMe SQ 写入读命令并敲响 doorbell 后立即返回，在 SSD 将 4 KiB 页读入 staging slots 期间不占用 GPU 轮询算力；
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

* **硬件资源错峰对齐（§5.2，p.13；§7.2，p.20）**：在专家并行（EP）部署中，$T_{\ell-2}^{\text{MoE}}$ 包含跨卡 all-to-all 通信阶段，期间 GPU 计算单元（SM）空闲，正好容纳纯 GPU 计算的索引扫描与缓存规划 $T_\ell^{\text{sel}}$；若选块溢出，不仅会挤占后续 fetch 窗口，还会与层 $\ell - 1$ 争抢 SM（§3 Observation 2，p.9）。而 $T_\ell^{\text{fetch}}$ 通过拆分 `issue`/`finish` 将等待交给远端 SSD 与 RDMA，在中间整层 $T_{\ell-1}^{\text{layer}}$ 内几乎不消耗 GPU SM。
* **模块目标解耦（§4.2，p.12）**：§5 负责打开 $A_\ell$、将 $T_\ell^{\text{sel}}$ 压入源 MoE 块并消除亚页读放大；§6 通过缓存规划与预热压低 $T_\ell^{\text{fetch}}$ 中的缺失块数；§7 通过 GPU 驱动跨节点 I/O 引擎压低 $T_\ell^{\text{fetch}}$ 中的单批读取耗时。

该条件**充分但不必要**：只要总和不超过 $A_\ell$，一阶段的富余时间（slack）可吸收另一阶段的轻微超时（例如前 4 个 dense 层无 MoE all-to-all 空隙，§5.2，p.13）。此外，该预算**仅影响性能而非正确性**：attention 显式等待数据就绪依赖，读取超时只会引入延迟，不会丢弃已选中的块（§4.2，p.12）。

[KV 预取中的 I/O 完成与计算重叠](../../../Foundations/02_Inference_and_KV_Cache/kv-prefetch-overlap.md)用两种完成调度说明如何从预取窗口推导 Attention 的实际等待时间。

### Comparison with Host-DRAM Offloading (HiSparse)

MFlashKV 与 [HiSparse](../HiSparse/hisparse.md) 在顶层共享同一方向——完整历史驻留慢速大容量层、Indexer 常驻 GPU、HBM 维护有界热点 LRU 缓存，不永久丢弃历史。但存储介质从本机 Host DRAM 迁移至跨节点分离式 SSD 池后，随机读延迟放大 1–2 个数量级且转为 4 KiB 块设备语义，不能仅替换后端介质，而须在模型、缓存与传输层全栈重构：

| 维度 | HiSparse（HBM + 本机 Host DRAM） | MFlashKV（HBM + 跨节点分离式 SSD 池） |
| :--- | :--- | :--- |
| 模型耦合 | 黑盒模型，不改模型也不压缩索引 | 联合训练 2-layer pre-MoE lookahead、4× Softmax Pool FP4 索引（缩小 14.2×）与 16-token = 4 KiB 页对齐 shared-KV（§5） |
| 预取机制 | 以目标层同步取回为主；精确预取依赖模型恰好存在跨层共享选块（anchor 层自身无法预取） | 每层（$\ell \ge 2$）原生提前 1.5 层给出独立且最终的 Top-$k$，无二次索引与纠偏读（§5.1–§5.2） |
| 缓存与冷启动 | Per-request per-layer 独立固定分区，无 prefill 预热 | 单卡无分区 Global Exact-LRU 池 + Prefill 尾部 Top-$k$ RDMA 预热（§6） |
| 缺页 I/O 路径 | 单个同步融合 CUDA resolve kernel 内直接由 GPU 线程拷贝 pinned host DRAM | 拆分 Planner + `issue`（单边 RDMA 写远端 NVMe SQ/doorbell 后即退出）+ `finish`，在途零 GPU 轮询与远端 CPU 代理（§7） |
| 集群扩展与容量 | 单机本地 DRAM 孤岛，换节点会重复缓存前缀并迫使调度绑定原节点 | 全集群共享分离式 SSD 池，任意 decode rank 均可拉取任意会话历史，解耦容量与计算（§4.1、§8.2） |

在 §8.1–§8.2 的对照实验中，作者构造了比原生 HiSparse 更强的基线 `MFlashKV (DRAM)`（复用 MFlashKV 的 2 层前瞻与全局 LRU，仅将 SSD 池替换为每 decode 节点 1.4 TB pinned Host DRAM 并以 HiSparse 式 GPU copy kernel 读取）：在 1,152 并发会话时各节点 1.4 TB DRAM 即饱和（42.9K tok/s），且跨节点无池化导致前缀亲和调度引发 DP rank 负载不均；MFlashKV 借助分离式 SSD 池在同一负载下达 47.6K tok/s（读等待 0.8%），并继续扩展至 1,920 并发、53.8K tok/s（25 ms 中位 TPOT 目标下比 DRAM 基线高 25%）（§8.2，Table 3，p.23）。关于为何不保留 Host DRAM 作为中间层，§9（p.29）指出离散 GPU 命中 Host DRAM 仍受限于 PCIe 带宽，当 SSD 盘数与并发读足够多时，SSD 阵列可逼近同一 PCIe 带宽上限；一旦协同设计将 SSD 读延迟隐藏于计算窗口内，省去单位成本高约 22 倍的 Host DRAM KV 层即可显著简化架构。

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
