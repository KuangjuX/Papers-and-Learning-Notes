---
tags: [papers/LLM]
aliases: ["MiniMax-M4"]
date: 2026
---

# MiniMax-M4: Scaling Model Intelligence Under Compute Constraints

稀疏注意力把每个 query 的历史访问限制在 2,048 个 token，却仍可能把时间花在搬运 KV、给矩阵乘补零、扫描历史找块和等待冷页上。M4 的 [MiniMax Sparse Attention 2（MSA2）](../../01_Attention/MiniMax-MSA2/minimax-sparse-attention2.md)让同一位置的 128 个 query heads 共用一份历史和一张块表，把矩阵乘的行填满；于是历史可以按 16 个连续 token 细选，主核仍能成片计算。索引比消费提前两层，入选的历史页可以在中间层计算时取回。[MiniMax-M4 技术报告，§2.1、§3](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf)

## MSA2 Architecture

M4 的残差宽度为 7,168，68 层全部采用 MSA2。每层的索引分支只决定可见集合，主分支在集合内用自己的 Q 和 K 重新算注意力。（§2.1，pp.5–7）

![主干各层及其主注意力、索引分支和专家路由](./images/figure-3.png)

M4 技术报告 Figure 3（p.5）。虚线把早两层的残差送到索引分支；TopK 的输出进入主分支的 sparse attention。

第 $j$ 个 token 的唯一主 KV 记录分为 64 维旋转通道和 192 维内容通道。写成列向量，式 (1) 为

$$
c_j=[c_j^R;c_j^N],\qquad k_j=[R_j c_j^R;c_j^N]\in\mathbb R^{256},\qquad v_j=c_j^N\in\mathbb R^{192}.
$$

这里有两种复用。MQA 使 $G=H_q/H_{kv}=128/1$ 个头读同一个 key；Shared-KV 使该 key 的后 192 个元素也供 value 聚合。第一代 MSA 有 64Q/4KV，每组 16 个头，各组独立选块，各存 128 维 K 和 128 维 V。每 token 每层的主缓存从 $4(128+128)=1024$ 个元素缩为 256 个，FP8 净载荷从 1 KiB 降到 256 B。索引缓存另计。[第一代 MSA 主实验配置](../../01_Attention/MiniMax-MSA/minimax-sparse-attention.md)

式 (2) 将因果历史分成 16-token 连续块，所有头共用最多 128 块，首块和局部块占用预算。令 $S_i$ 为入选块中满足 $j\le i$ 的原始位置，每头独立计算 $p_{hij}=\mathrm{softmax}_{j\in S_i}(q_{hi}^{\top} k_j/\sqrt{256})$，再求 $o_{hi}=\sum_{j\in S_i}p_{hij}c_j^N$。相同的 2,048-token 上限，v1 每组选 16 个大块，v2 可把预算分给八倍多的位置区间，代价是各头须在同一集合内检索。一个块的 FP8 主 KV 恰占 $16\times256=4096$ B，可一次读取一个 SSD 页。（§2.1，p.6；§3.1，p.14）

索引器用 16 个 128 维 query heads 和一个 128 维 key head，分别投影、归一化并对 64 维施加 RoPE。对同一文档内每四个连续 index keys 构成的窗口 $U$，每层学习一个池化 query $\hat q$。式 (3–5) 先生成代表键，再在一个块的四个代表键和 16 个索引头上求最大匹配：

$$
a_j=\mathrm{softmax}_{j\in U}(\hat q^\top k^I_j/\sqrt{128}),\qquad
\bar k_U=\sum_{j\in U}a_j k^I_j,\qquad
s_{ib}=\max_{h,U\subseteq B_b}(q^I_{hi})^\top\bar k_U/\sqrt{128}.
$$

任一检索头在一个窗口上的强匹配都能使整块入选。压缩只作用于 index key，主分支仍为块内各 token 分配独立权重。训练时索引分支与主干梯度隔离，用 KL 将每个索引头对齐到其对应的八个主头在入选位置上的平均分布。池化使用 softmax，推理时对已缓存代表键打分只需点积和 max。（§2.1，pp.6–7）

按一次 MAC 计两 FLOPs，历史长度 $L$ 下，单步索引点积量为 $2d_I H_I L/r$，其中 $r$ 为压缩率。取 $d_I=128$，V3.2、GLM-5、V4-Pro CSA、MSA2 的 $(H_I,r)$ 分别为 $(64,1),(32,1),(64,4),(16,4)$，所以点积量比为 $64:32:16:4=16:8:4:1$。这项推导排除了投影、池化、归约和选择本身。取 $L=2^{20}$，候选块仍有 $L/16=65536$ 个，块号 0–65535 恰占 16 bit；将 FP16 分数的保序编码置于高 16 bit，与块号组成单个 32-bit 键，子组可用整数比较、归约同时选出 Top-128 的分数和块号。（§3.1，p.14）[V3.2 配置](https://huggingface.co/deepseek-ai/DeepSeek-V3.2/raw/main/config.json) · [GLM-5 配置](https://huggingface.co/zai-org/GLM-5/raw/main/config.json) · [V4-Pro 配置](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/raw/main/config.json)

式 (6) 规定第 $n\ge2$ 层的索引输入为 $x_n^I=\mathrm{RMSNorm}_n(x'_{n-2})$。撇号表示第 $n-2$ 层 attention **之后、MoE 之前**的残差。第 $n$ 层仍用自己的索引参数，主 Q 仍取本层输入；前两层原地选块。训练即使用这一依赖，部署提前执行不会引入训练、推理输入错配。从残差就绪到目标 attention 开始，隔着两个 MoE 和一个 attention。（§2.1，p.7）

量化也进入训练路径。主稀疏注意力的 QKV 用 FP8 E4M3，无 block scaling；索引 Q/K 先按块缩放量化为 FP4，再反量化为 BF16 打分，使选择在训练期就经历量化误差。（§2.4.2，pp.10–11）

## Shared-KV Feasibility and Related Work

从式 (1–2) 看，$c_j^N$ 是共享的语义基底。每头有独立的全参数 $W_Q^{(h)}$，可对相同历史形成不同的权重分布；输出矩阵的每个列块 $W_O^{(h)}$ 再把相应的加权和映射回残差空间。即 $y_i=\sum_h W_O^{(h)}\sum_jp_{hij}c_j^N$，等价于把 $128\times192=24576$ 个分量拼接后投影回 7,168 维。这解释了不同头从同一基底读出不同信息的自由度。若只看一个历史位置，可输出的信息仍须经过单层 192 维 value 瓶颈，增大拼接宽度无法恢复编码时丢掉的方向。（据 §2.1 式 (1–2) 推导）

DeepSeek-V2 的 MLA 也能在 decode 时只读 latent，但有逐头上投影：内容打分 $q_h^\top W_h^{UK}c=(W_h^{UK\top}q_h)^\top c$，value 上投影 $W_h^{UV}$ 可移到求和后并吸收到输出矩阵。相似的是吸收后的乘法次序。MSA2 的训练参数化直接定义共享 K/V 和逐头 Q/O，没有待吸收的 $W_h^{UK},W_h^{UV}$，训练与推理走相同表示路径。[DeepSeek-V2 §2.1](https://arxiv.org/abs/2405.04434) · [DSA 与 MLA 的结合](../../01_Attention/DeepSeek-DSA/deepseek-v3-2-exp.md)

若 V 直接使用 $R_j c_j^R$，加权输出便混入历史 token 的绝对旋转相位。苏剑林的 VO-RoPE 在输出端按 query 位置逆旋转，使精确算术下的有效变换为 $R_i^{-1}R_j$；DeepSeek-V4 采用了这一思路。自注意位置 $j=i$ 本应还原恒等变换，但两次旋转之间存为 BF16/FP8 时，同一旋转对中的离群大分量可使小分量的有效位在舍入时丢失，逆旋转无法恢复，M4 作者特别指出末端 token 的 value 梯度有较大相对误差。MSA2 将 V 限于非旋转通道，在维持完整 256 维 key 的同时省去逆旋转。（M4 §2.1，pp.5–6）[苏剑林，第二类旋转位置编码](https://kexue.fm/archives/10862) · [DeepSeek-V4](https://arxiv.org/abs/2606.19348)

M4 使用 per-head QK-Norm 与 zero-centered RMSNorm 稳定训练。（§2.1、§2.3）

同层共享还有两条近邻路线。Zadouri、Strauss 与 Dao 的 Grouped-Tied Attention（GTA）在 GQA 组内绑定 K/V，以一份状态承担寻址和聚合；Keyless Attention 保留专用的 value-space routing 投影，把历史缓存进一步限定为 V。两者分别说明可以共享历史表示，也可以重新参数化寻址。CLA、YOCO、KVSharer 则沿网络深度复用历史 KV；MSA2 的 lookahead 虽读取早层残差，每层仍生成自己的块表和 KV。[Hardware-Efficient Attention for Fast Decoding](https://arxiv.org/abs/2505.21487) · [Keyless Attention](https://arxiv.org/abs/2606.21848)

## Roofline and Kernel Design

令 $N$ 为 query 位置数，$T=kB_k$ 为每个位置每组选择的 token 数，$D=d_k+d_v$。式 (11–12) 以一次乘加为两 FLOPs，假设 Q 读一次、O 写一次、同组共享一次 KV 读取：

$$
F_{\rm MMA}=2H_qNTD,\qquad
\mathrm{IO}=H_qN(s_Q+s_O)+H_{kv}NTs_{KV},\qquad
I_{KV}\simeq 2GD/s_{KV}.
$$

最后一式取 KV 读取主导的 decode 极限；$s_{KV}$ 是**一组**一个历史位置的物理字节数。FP8 下 v1 与 MSA2 都是 256 B/组，前者为独立 K/V，后者只读共享向量。因此 v1 为 $2\times16\times256/256=32$ FLOP/B，MSA2 为 $2\times128\times448/256=448$ FLOP/B，BF16 则为 16 与 224。14 倍增幅来自八倍头复用乘以 1.75 倍每头矩阵工作。以峰值算力除以 HBM 带宽作粗估，典型 FP8 拐点为 950DT 约 250、H200 约 412、H800 约 590 FLOP/B。448 已在前两者的计算侧，仍低于第三者；实际强度还受 Q/O、缓存与访存事务影响，不能据此判定某次实测必然算力受限。（§3.1，pp.11–13；950DT 峰值见 Figure 1）

Prefill 中，MMA 行可直接排入同一个 query 的 128 个 heads。它们访问完全相同的列，既省去小组的行 padding，也无需把几个 query 的块并集拿来计算再用 mask 丢弃无效项。沿列维可 gather 多个 16-token 逻辑块，拼成较宽的矩阵 tile。因此算法所需的选择粒度和硬件所需的矩阵宽度可以分别决定。（§3.1，pp.11–14）

每个 score 用一次 exp，式 (13) 给出 $F_{\rm MMA}/N_{\exp}=2D$，由 v1 的 512 增至 896 FLOPs/exp。低精度矩阵单元加速时，SFU 的指数吞吐未同比上升；增加维度可摊薄这项固定成本。但反向还要同时保留操作数、中间量和梯度累加器，若扩至 512/576 维，更大的寄存器与共享内存需求可能迫使计算 tile 缩小。256/192 是训练片上容量与推理复用间的折中。（§3.1，pp.12–13）

Online softmax 的分子与分母同乘 $e^{-m}$ 不改变商，参考值 $m$ 取当前最大 logit 是为保证数值范围。TopK 按 index 分数降序发出块，主 attention 的大 logit 经常落在先访问的块中。Speculative Online Softmax 因此沿用早期的 $m$，后续块直接累加 $\exp(s-m)$ 与加权 V，省掉逐块 rowmax 和对 192 维输出累加器的重标定；超出安全范围时回退完整更新。索引分数只是访问顺序的依据，并非主 logit 的上界。作者报告主核加速约 10%，未披露具体回退阈值。（§3.3.1，p.20）

Backward 的两种遍历各有一个需跨工作组归约的梯度。先按独立 K/V、BF16 操作数和 FP32 原子读改写计逻辑字节，式 (14–15) 为

$$
\begin{aligned}
\mathrm{IO}_{Q}&=2H_qN(2d_k+d_v)+2H_{kv}NTD+8H_{kv}NTD,\\
\mathrm{IO}_{KV}&=4H_{kv}ND+2H_qN(T/B_k)D+8H_qN(T/B_k)d_k.
\end{aligned}
$$

Q-outer 固定一组 Q、dO，沿入选块扫描，dQ 全程片上累加并只写一次，无 dQ atomic。第二项是读 KV，第三项是跨 query 更新共享位置的 dK、dV，FP32 全局原子读改写按 8 B 计，逻辑流量为 BF16 读项的四倍。KV-outer 则固定一个逻辑块，本地归约 dK、dV，各块重读 Q、dO 并对 dQ 做原子累加。KV-outer 与 Q-outer 的内循环读字节数之比为 $G/B_k$（式 16）：v1 为 $16/128=1/8$，有利于 KV-outer；MSA2 为 $128/16=8$，token 级、64 头的 DSA 为 $64/1=64$，选择 Q-outer 可减少内循环重复读取。这里比较的是内循环读操作数，实际耗时还包括归约。

在 MSA2 的 Q-outer 路径上，同一片 $c_j^N$ 收到 $dK_j^N+dV_j$，可在片上先相加，再连同旋转部分的梯度向同一缓冲区提交一组 256 个 float 的原子累加。式 (17) 的原子字节数由 $8H_{kv}NTD$ 降至 $8H_{kv}NTd_k$，剩 $256/(256+192)=4/7$，少约 42.9%。这是合并两路贡献的净收益，热门历史位置仍承受不同 CTA 同址更新的竞争。（§3.1，pp.13–14）

## Comparison with MSA, DSA, and CSA

![五种方案在前向、反向、预填充和解码上的主核吞吐](./images/figure-6.png)

M4 技术报告 Figure 6（p.12，计时定义见 p.14）。每列独立以该阶段 MSA v1 的有效 TFLOP/s 为 1，保留各方法原生 head 配置，仅计主核，排除 Indexer 和 TopK；反向有效 FLOPs 包含注意力概率重算。

| 方法 | 主 Q/KV 头；远程选择单位 | 每 query 对一个入选条目的 MACs | 理想 FP8 FLOP/B | BF16 Fwd | BF16 Bwd | FP8 Prefill | FP8 Decode |
|---|---|---:|---:|---:|---:|---:|---:|
| QSA | 论文未披露配置 | — | — | 0.23× | 0.09× | 0.96× | 0.70× |
| GLM-5 DSA | 64/1；单 token，吸收态 576/512 维 | 69,632 | 约 242 | 2.32× | 0.83× | 2.41× | 3.88× |
| V4-Pro CSA | 128/1；4:1 压缩条目，512/512 维 | 131,072 | 512 | 3.57× | 0.96× | 3.26× | 6.30× |
| MSA v1 | 64/4；每组 16 个 128-token 块，128/128 维 | 16,384 | 32 | 1.00× | 1.00× | 1.00× | 1.00× |
| MSA2 | 128/1；共用 128 个 16-token 块，256/192 维 | 57,344 | 448 | 3.98× | 1.54× | 4.48× | 8.00× |

表中四个倍率取自原图；MACs 和强度按公开配置推导，一条目指每组各取一个历史位置，FP8 假设物理元素均为一字节。V4-Pro 的远程条目已经压缩，另有局部窗口；MSA2 只压缩索引。原 token 数、选中条目数和实际参与矩阵运算的边数须分别比较。[V4 的 CSA 与局部窗口](../DeepSeek-V4/deepseek-v4.md)

用时等于工作量除以有效吞吐。若两代均填满 2,048-token 预算，每 query 的前向矩阵工作从 $2048\times16384$ 增为 $2048\times57344$ MACs，即 3.5 倍；FP8 主 KV 理想读取则从 $4\times2048\times256=2$ MiB 降到 0.5 MiB。按这些形状反推，MSA2 的单核 decode 耗时加速约 $8/3.5=2.29$ 倍；BF16 forward 和 FP8 prefill 分别约 $3.98/3.5=1.14$ 倍、$4.48/3.5=1.28$ 倍。反向有重算和不同的梯度路径，不能直接套用前向算量比。

同样预算下，MSA2 相对 GLM-5 吸收态的矩阵量少 $1-57344/69632\approx18\%$，decode 吞吐高 $8/3.88\approx2.06$ 倍，单核耗时推算约快 $2.06\times69632/57344\approx2.50$ 倍。CSA 同为 128:1，理想强度 512 甚至更高，实测却是 MSA2 的有效吞吐高 $8/6.30-1\approx27\%$。连续块 gather、更小的 256/192 片上工作集和省去 VO-RoPE 逆旋转都可能有利于 MSA2；报告没有硬件计数器拆分，也没有对 GLM DSA、CSA 反向的 0.83×、0.96× 做逐项消融。（§3.1，Figure 6）

## Lookahead Prefetch and Evidence Scope

![两层 lookahead 窗口中索引、SSD 读取与主干计算的依赖](./images/figure-11.png)

在 $2^{20}$ tokens、68 层下，单会话的 FP8 主 KV 占 $2^{20}\times68\times256=17$ GiB，v1 同口径为 68 GiB。MFlashKV 将冷 KV 放在 SSD，每个入选冷块恰读一个 4 KiB 页，页内无读放大。Figure 11 中，Attn $n-2$ 结束后，Idx $n$ 随 MoE $n-2$ 启动。选块后，GPU submission kernel 提交缺页读取即返回，completion kernel 在 Attn $n$ 消费前确认数据已在 HBM 可见。可重叠窗口覆盖 MoE $n-2$、Attn $n-1$ 和 MoE $n-1$；扣除索引与规划后，设提交到消费的余量为 $W$，最慢必需页的读取时延为 $L_{\rm slowest}$，暴露的等待即 $\max(0,L_{\rm slowest}-W)$。若每个输出 token 每层平均缺 8 页，并发请求合计 1,000 tok/s，则需 $68\times8\times1000=544000$ 页/s，净载荷约 2.23 GB/s；能否隐藏读取仍取决于最慢页。（§3.3.2，Figure 11，pp.21–22）

Figure 6 的主核计时缺少 Indexer、TopK、绝对微秒数和同模型只替换 attention 的 A/B，因而不能从有效 TFLOP/s 排序推出整模延迟排序。对检索质量，共享一张块表、细化块和提前两层取残差同时改变了候选范围与打分条件；缺少等预算多跳任务中分别改变共享方式、块长和 lookahead $m=0,1,2$ 的召回消融。

在完整长上下文 prefill，单个 query 的索引扫描随可见历史线性增长，所有前缀求和仍有二次项，4:1 压缩只减小系数。1M 时 TopK 仍面对 65,536 个块。MFlashKV 的页对齐与调度窗口说明何时有机会隐藏读取，但报告未给高并发缺页分布及相对纯 HBM 的尾延迟对照，这些数据决定 SSD 容量收益能否在同一延迟目标下兑现。（§2.1、§3.1、§3.3.2）
