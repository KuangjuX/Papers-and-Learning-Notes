---
tags:
  - papers/LLM
  - topics/sparse-attention
  - topics/indexer
aliases: ["MiniMax Sparse Attention 2", "MSA2", "MSA v2"]
date: 2026
---

# MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale

稀疏注意力可以少读 KV，但究竟要读哪几块，通常得等当前层的输入算完才能确定。若历史 KV 已卸载，索引扫描和缺页读取都会延迟主注意力。[MiniMax Sparse Attention 2（MSA2）](https://arxiv.org/abs/2612.07395) 让每层用自己的参数从早两层的残差选块。这样能提前确定每层的读集合，代价是做决定时还看不到中间层对表示的更新。

## Two-Layer Lookahead

![MSA2 的跨层残差路径、索引键池化与主注意力](./images/figure-1.png)

[MSA2 Figure 1](https://arxiv.org/pdf/2612.07395#page=1)。图中间的索引分支只决定读哪些块。与[第一代 MSA](../MiniMax-MSA/minimax-sparse-attention.md) 按 GQA 组独立选块不同，[MiniMax-M4](../../05_Model_Architecture_and_Reasoning/MiniMax-M4/minimax-m4.md) 的 128 个主查询头共用一个 KV 头和一张块表。右侧主分支在入选块内按 token 重新计算注意力，各头有自己的权重。

### Index Branch

设 $x_\ell$ 为第 $\ell$ 层的输入，$x'_{\ell-2}$ 为第 $\ell-2$ 层 attention 残差相加之后、MoE 之前的状态。图左的跨层连线只改变索引分支的输入。记 $\operatorname{sg}$ 为停止梯度，[式 (14)](https://arxiv.org/pdf/2612.07395#page=15) 在前瞻距离为 2 时可写为

$$
x_\ell^I =
\begin{cases}
\operatorname{RMSNorm}_\ell(\operatorname{sg}(x'_{\ell-2})), & \ell \ge 2, \\
\operatorname{RMSNorm}_\ell(\operatorname{sg}(x_\ell)), & \ell < 2.
\end{cases}
$$

以第 12 层为例，第 10 层的 pre-MoE 残差就绪后，第 12 层立即用自己的归一化、投影和位置编码生成当前 token 的索引 Q 和索引 K。历史 token 同样走过这条路径，所以当前 Q 可以直接查询第 12 层已缓存的历史索引键。当前 K 供后续查询使用。第 12 层的主 Q 和新 KV 仍等本层输入就绪后才生成。[MFlashKV §5.1，式 (3)](https://arxiv.org/pdf/2612.09588#page=12)

在 M4 的配置下，索引器用 16 个索引头与块内压缩键之间的最大点积给每个 16-token 块打分，选出 128 个块。与从第 11 层输入开始选块相比，第 10 层的 pre-MoE 状态多留出一个 MoE 的时间，索引器可以利用专家通信期间的空闲算力。若再提前到第 10 层的输入，索引器就连这一层的 attention 更新也看不到。[MSA2 §3.3.1–2](https://arxiv.org/pdf/2612.07395#page=15) · [MFlashKV 的 SSD 预取窗口](../../02_Inference_and_KV_Cache/MFlashKV/mflashkv.md#per-layer-time-budget)

### Training-Free Ablation

![跨层选块重合率、残差余弦相似度和目标层索引器换输入后的选块重合率](./images/figure-5.png)

[MSA2 Figure 5，式 (15)](https://arxiv.org/pdf/2612.07395#page=16)。图 (a) 比较两层各自选出的块，图 (c) 则固定目标层索引器，只换输入。前者衡量能否直接借用别层的块表，后者衡量能否用早层残差重现本层的选块。图 (b) 的余弦相似度只比较表示本身。

按目标层归一化后，早层与目标层表示的余弦相似度可达 0.85，部分超过 0.90。直接换成提前两层的 pre-MoE 残差时，典型层仍能选中原集合的 84%，但早期检查点的 RULER-32K 多键检索（MK）准确率从 81.8% 降到 70.2%，同长度的 QA2 仅从 50.8% 降到 50.0%。[MFlashKV §3，Figure 5](https://arxiv.org/pdf/2612.09588#page=9) · [MSA2 §3.3.2，Table 5](https://arxiv.org/pdf/2612.07395#page=17)

表示相似、选块重合与检索成功是三个不同的问题。索引器原先用目标层输入训练，中间几次残差更新即便对整体方向影响小，也可能改变投影后相近块的排名。**块重合率对每个块等权，检索任务对各块的依赖却可能相差很大。** 例如只交换第 128 和 129 名，重合率仍有 $127/128 \approx 99.2\%$。若出局块是唯一含答案的历史块，这一层就无法直接读到它。这是解释指标差异的假设例子，实验没有逐块归因。

### Lookahead Training

改变输入后，监督仍来自目标层。第 $\ell$ 层主注意力在入选 token 上算完后，将 128 个主头按每 8 个一组平均注意力概率，得到 16 份停止梯度的教师分布。各索引头用 KL 拟合对应组，另用跨头 LSE 正则让不同头的原始分数可以直接比较。这样可以训练连续分数，无需对离散的 Top-$k$ 操作求导。未入选块没有直接监督，训练也不要求复刻切换前的块 ID。[MSA2 §3.2.2，式 (9)–(12)](https://arxiv.org/pdf/2612.07395#page=10)

KL 梯度只更新索引分支，不传回早层残差或共享的 RMSNorm 权重。主干继续按语言模型目标训练。作者在第 14,500 步切换输入，保留索引投影与归一化权重、优化器状态、学习率计划和 KL 系数，无需重新预热。后续才启用 4× Softmax Pool。此时学生先池化索引键再打分，教师则把 softmax 后的概率按窗口求和。两边都排除当前 query 所在的本地块，避免池化窗口混入未来 token。[MSA2 §3.4.2，图 8](https://arxiv.org/pdf/2612.07395#page=19) · [MFlashKV §5.5](https://arxiv.org/pdf/2612.09588#page=15)

![切换前后的语言模型损失、梯度范数与 RULER 多键检索准确率，横轴为相对切换点的训练 token 数](./images/figure-6.png)

[MSA2 Figure 6，§3.3.3](https://arxiv.org/pdf/2612.07395#page=17) 与 [MFlashKV Tables 4–5](https://arxiv.org/pdf/2612.09588#page=26)。这组续训使用后期长上下文检查点，与上面的免训练实验起点不同。切换后相同批次的 LM loss 平均只增加 0.002，梯度范数短暂上升后回落。32K MK 在首次评测已追平切换前的 100%。图 (c) 的 128K MK 更能看出适应过程。

| 评测时点 | 切换后累计训练量（按图估读） | RULER-128K MK |
| --- | ---: | ---: |
| 切换前最近一次 | — | 98.0% |
| 首次评测（第 15,000 步） | 约 130B tokens | 97.6% |
| 第二次评测 | 约 270B tokens | 约 98.4% |
| 第 17,500 步 | 约 800B tokens | 99.8% |

第二次评测已经超过切换前的 98.0%。离散评测只能说明到这个时点已经恢复，无法确定最低训练量。这些 token 属于原训练计划中的整段续训。论文未报告不开前瞻时达到相同质量所需的对照训练量，因此无法从曲线折算前瞻额外消耗的 GPU 小时。

## Lookahead 与 IndexShare

[IndexShare（IndexCache）](../IndexCache/indexcache.md) 传给后续层的是**选好的位置**，两层前瞻传给目标层索引器的是**用于选块的残差**。假设第 10–13 层按一组共享，第 10 层运行一次索引，另外三层跳过扫描。四层仍各自读取这些位置上的主 KV，独立计算注意力。

| 同一 query 的第 10–13 层 | IndexShare（四层共享示例） | 2-layer lookahead |
| --- | --- | --- |
| 索引扫描与缓存 | 一次扫描，只保留组首层的索引键 | 四次扫描，各层保留独立索引键 |
| 训练时的检索需求 | 一个索引器兼顾四层，固定预算下各层可能争用候选位置 | 各层独立选块，但只能利用早两层已有的信息 |
| 历史 KV 预取 | 组首层选完后可预取后三层，组首自身仍要等选块 | 四层分别从第 8–11 层的 pre-MoE 状态启动选块 |

[GLM-5.2 模型卡](https://huggingface.co/zai-org/GLM-5.2) 将 IndexShare 链接到 IndexCache。[IndexCache §3.2，命题 1](https://arxiv.org/pdf/2603.12201#page=6) 证明，训练版对多层分别计算 KL，索引器得到的梯度等价于拟合这些层的平均注意力分布。即使拟合完全准确，若两层各自只需要一个不同的块，共享 Top-1 也只能满足其中一层。

[MSA2 附录 D，p.44](https://arxiv.org/pdf/2612.07395#page=44) 中，相邻层在 32K 历史下仍有超过 60% 的选块重合率，直接复用前层位置却使多键检索准确率接近零。这个实验只检验了 MiniMax 模型上的免训练直接复用，不能据此判断经过[共享分组搜索或多层蒸馏](https://arxiv.org/pdf/2603.12201#page=5)的模型表现。
