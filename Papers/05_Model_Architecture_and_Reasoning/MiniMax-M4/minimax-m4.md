---
tags: [papers/LLM]
aliases: ["MiniMax-M4", "MSA2"]
date: 2026
---

# MiniMax-M4: Scaling Model Intelligence Under Compute Constraints

稀疏注意力把每个 query 的历史访问限制在 2,048 个 token，却仍可能把时间花在搬运 KV、给矩阵乘补零、扫描历史找块和等待冷页上。M4 的 MiniMax Sparse Attention 2（MSA2）让同一位置的 128 个 query heads 共用一份历史和一张块表，把矩阵乘的行填满；于是历史可以按 16 个连续 token 细选，主核仍能成片计算。索引比消费提前两层，入选的历史页可以在中间层计算时取回。[MiniMax-M4 技术报告，§2.1、§3](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf)

## MSA2 Architecture

M4 总参数 2.74T，每 token 激活 66B，残差宽度 7,168。68 层全部采用 MSA2；前 4 层接 dense FFN，其余层从 384 个 routed experts 中选 4 个，并执行一个 shared expert。每层的索引分支只决定可见集合，主分支在集合内用自己的 Q 和 K 重新算注意力。（§2.1、§4.2，pp.5–7、27）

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

量化也进入训练路径。主稀疏注意力的 QKV 用 FP8 E4M3，无 block scaling；索引 Q/K 先按块缩放量化为 FP4，再反量化为 BF16 打分，使选择在训练期就经历量化误差。计算 value 梯度时，从重算的 logits 和 log-sum-exp 恢复概率操作数，并重放前向的缩放与 FP8 舍入，使梯度对应实际参与乘法的概率。（§2.4.2，pp.10–11）

## Shared-KV Feasibility and Related Work

从式 (1–2) 看，$c_j^N$ 是共享的语义基底。每头有独立的全参数 $W_Q^{(h)}$，可对相同历史形成不同的权重分布；输出矩阵的每个列块 $W_O^{(h)}$ 再把相应的加权和映射回残差空间。即 $y_i=\sum_h W_O^{(h)}\sum_jp_{hij}c_j^N$，等价于把 $128\times192=24576$ 个分量拼接后投影回 7,168 维。这解释了不同头从同一基底读出不同信息的自由度。若只看一个历史位置，可输出的信息仍须经过单层 192 维 value 瓶颈，增大拼接宽度无法恢复编码时丢掉的方向。（据 §2.1 式 (1–2) 推导）

DeepSeek-V2 的 MLA 也能在 decode 时只读 latent，但有逐头上投影：内容打分 $q_h^\top W_h^{UK}c=(W_h^{UK\top}q_h)^\top c$，value 上投影 $W_h^{UV}$ 可移到求和后并吸收到输出矩阵。相似的是吸收后的乘法次序。MSA2 的训练参数化直接定义共享 K/V 和逐头 Q/O，没有待吸收的 $W_h^{UK},W_h^{UV}$，训练与推理走相同表示路径。[DeepSeek-V2 §2.1](https://arxiv.org/abs/2405.04434) · [DSA 与 MLA 的结合](../../01_Attention/DeepSeek-DSA/deepseek-v3-2-exp.md)

若 V 直接使用 $R_j c_j^R$，加权输出便混入历史 token 的绝对旋转相位。苏剑林的 VO-RoPE 在输出端按 query 位置逆旋转，使精确算术下的有效变换为 $R_i^{-1}R_j$；DeepSeek-V4 采用了这一思路。自注意位置 $j=i$ 本应还原恒等变换，但两次旋转之间存为 BF16/FP8 时，同一旋转对中的离群大分量可使小分量的有效位在舍入时丢失，逆旋转无法恢复，M4 作者特别指出末端 token 的 value 梯度有较大相对误差。MSA2 将 V 限于非旋转通道，在维持完整 256 维 key 的同时省去逆旋转。（M4 §2.1，pp.5–6）[苏剑林，第二类旋转位置编码](https://kexue.fm/archives/10862) · [DeepSeek-V4](https://arxiv.org/abs/2606.19348)

共享表示约束更强，训练还需要控制注意力 logit 尺度与投影更新。M4 使用 per-head QK-Norm、zero-centered RMSNorm 并对 QK-Norm 权重施加 weight decay。Muon 对 QKV 和 index Q 等矩阵按语义边界分头处理，以 10 步 Newton–Schulz 逼近矩阵符号函数，加强小奇异值方向的更新。这些是整模稳训配方，报告没有拆分它们对 192 维瓶颈的独立质量贡献。（§2.1、§2.3、附录 C）

同层共享还有两条近邻路线。Zadouri、Strauss 与 Dao 的 Grouped-Tied Attention（GTA）在 GQA 组内绑定 K/V，以一份状态承担寻址和聚合；Keyless Attention 保留专用的 value-space routing 投影，把历史缓存进一步限定为 V。两者分别说明可以共享历史表示，也可以重新参数化寻址。CLA、YOCO、KVSharer 则沿网络深度复用历史 KV；MSA2 的 lookahead 虽读取早层残差，每层仍生成自己的块表和 KV。[Hardware-Efficient Attention for Fast Decoding](https://arxiv.org/abs/2505.21487) · [Keyless Attention](https://arxiv.org/abs/2606.21848)

## Roofline and Kernel Design

令 $N$ 为 query 位置数，$T=kB_k$ 为每个位置每组选择的 token 数，$D=d_k+d_v$。式 (11–12) 以一次乘加为两 FLOPs，假设 Q 读一次、O 写一次、同组共享一次 KV 读取：

$$
F_{\rm MMA}=2H_qNTD,\qquad
\mathrm{IO}=H_qN(s_Q+s_O)+H_{kv}NTs_{KV},\qquad
I_{KV}\simeq 2GD/s_{KV}.
$$

最后一式取 KV 读取主导的 decode 极限；$s_{KV}$ 是**一组**一个历史位置的物理字节数。FP8 下 v1 与 MSA2 都是 256 B/组，前者为独立 K/V，后者只读共享向量。因此 v1 为 $2\times16\times256/256=32$ FLOP/B，MSA2 为 $2\times128\times448/256=448$ FLOP/B，BF16 则为 16 与 224。14 倍增幅来自八倍头复用乘以 1.75 倍每头矩阵工作。以峰值算力除以 HBM 带宽作粗估，典型 FP8 拐点为 950DT 约 250、H200 约 412、H800 约 590 FLOP/B。448 已在前两者的计算侧，仍低于第三者；实际强度还受 Q/O、缓存与访存事务影响，不能据此判定某次实测必然算力受限。（§3.1，pp.11–13；950DT 峰值见 Figure 1）

每个 score 用一次 exp，式 (13) 给出 $F_{\rm MMA}/N_{\exp}=2D$，由 v1 的 512 增至 896 FLOPs/exp。低精度矩阵单元加速时，SFU 的指数吞吐未同比上升；增加维度可摊薄这项固定成本。但反向还要同时保留操作数、中间量和梯度累加器，若扩至 512/576 维，更大的寄存器与共享内存需求可能迫使计算 tile 缩小。256/192 是训练片上容量与推理复用间的折中。（§3.1，pp.12–13）

Prefill 中，MMA 行可直接排入同一个 query 的 128 个 heads。它们访问完全相同的列，既省去小组的行 padding，也无需把几个 query 的块并集拿来计算再用 mask 丢弃无效项。沿列维可 gather 多个 16-token 逻辑块，拼成较宽的矩阵 tile。因此算法所需的选择粒度和硬件所需的矩阵宽度可以分别决定。（§3.1，pp.11–14）

Backward 的两种遍历各有一个需跨工作组归约的梯度。先按独立 K/V、BF16 操作数和 FP32 原子读改写计逻辑字节，式 (14–15) 为

$$
\begin{aligned}
\mathrm{IO}_{Q}&=2H_qN(2d_k+d_v)+2H_{kv}NTD+8H_{kv}NTD,\\
\mathrm{IO}_{KV}&=4H_{kv}ND+2H_qN(T/B_k)D+8H_qN(T/B_k)d_k.
\end{aligned}
$$

Q-outer 固定一组 Q、dO，沿入选块扫描，dQ 全程片上累加并只写一次，无 dQ atomic。第二项是读 KV，第三项是跨 query 更新共享位置的 dK、dV，FP32 全局原子读改写按 8 B 计，逻辑流量为 BF16 读项的四倍。KV-outer 则固定一个逻辑块，本地归约 dK、dV，各块重读 Q、dO 并对 dQ 做原子累加。两式第二项之比为 $G/B_k$（式 16）：v1 为 $16/128=1/8$，有利于 KV-outer；MSA2 为 $128/16=8$，token 级、64 头的 DSA 为 $64/1=64$，重复读更有利于 Q-outer。这里比较的是内循环读操作数，实际耗时还包括归约。

在 MSA2 的 Q-outer 路径上，同一片 $c_j^N$ 收到 $dK_j^N+dV_j$，可在片上先相加，再连同旋转部分的梯度向同一缓冲区提交一组 256 个 float 的原子累加。式 (17) 的原子字节数由 $8H_{kv}NTD$ 降至 $8H_{kv}NTd_k$，剩 $256/(256+192)=4/7$，少约 42.9%。这是合并两路贡献的净收益，热门历史位置仍承受不同 CTA 同址更新的竞争。（§3.1，pp.13–14）

## Comparison with MSA, DSA, and CSA

![五种方案在前向、反向、预填充和解码上的主核吞吐](./images/figure-6.png)

M4 技术报告 Figure 6（p.12，计时定义见 p.14）。每列独立以该阶段 MSA v1 的有效 TFLOP/s 为 1，保留各方法原生 head 配置，仅计主核，排除 Indexer 和 TopK；反向有效 FLOPs 包含注意力概率重算。

| 方法 | 主 Q/KV 头；远程选择单位 | 每 query 对一个入选条目的 MACs | 理想 FP8 FLOP/B | BF16 Fwd | BF16 Bwd | FP8 Prefill | FP8 Decode |
|---|---|---:|---:|---:|---:|---:|---:|
| QSA | GQA；4-token 微块（Flash-Next 参考配置 24/2） | 12,288（256/256 维） | 24（独立 KV） | 0.23× | 0.09× | 0.96× | 0.70× |
| GLM-5 DSA | 64/1；单 token，吸收态 576/512 维 | 69,632 | 约 242 | 2.32× | 0.83× | 2.41× | 3.88× |
| V4-Pro CSA | 128/1；4:1 压缩条目，512/512 维 | 131,072 | 512 | 3.57× | 0.96× | 3.26× | 6.30× |
| MSA v1 | 64/4；每组 16 个 128-token 块，128/128 维 | 16,384 | 32 | 1.00× | 1.00× | 1.00× | 1.00× |
| MSA2 | 128/1；共用 128 个 16-token 块，256/192 维 | 57,344 | 448 | 3.98× | 1.54× | 4.48× | 8.00× |

表中四个倍率取自原图；MACs 和强度按公开配置推导，一条目指每组各取一个历史位置，FP8 假设物理元素均为一字节。QSA 的对照形状来自 FlashNext-RL，M4 没有披露 Figure 6 每根柱子的完整实参。V4-Pro 的远程条目已经压缩，另有局部窗口；MSA2 只压缩索引。原 token 数、选中条目数和实际参与矩阵运算的边数须分别比较。[Qwen3.8-Flash-Next 配置](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/raw/main/config.json) · [QSA 微块](../../03_Distributed_Training_and_MoE/FlashNext-RL/flashnext-rl.md) · [V4 的 CSA 与局部窗口](../DeepSeek-V4/deepseek-v4.md)

用时等于工作量除以有效吞吐。若两代均填满 2,048-token 预算，每 query 的前向矩阵工作从 $2048\times16384$ 增为 $2048\times57344$ MACs，即 3.5 倍；FP8 主 KV 理想读取则从 $4\times2048\times256=2$ MiB 降到 0.5 MiB。按这些形状反推，MSA2 的单核 decode 耗时加速约 $8/3.5=2.29$ 倍；BF16 forward 和 FP8 prefill 分别约 $3.98/3.5=1.14$ 倍、$4.48/3.5=1.28$ 倍。反向有重算和不同的梯度路径，不能直接套用前向算量比。

同样预算下，MSA2 相对 GLM-5 吸收态的矩阵量少 $1-57344/69632\approx18\%$，decode 吞吐高 $8/3.88\approx2.06$ 倍，单核耗时推算约快 $2.06\times69632/57344\approx2.50$ 倍。CSA 同为 128:1，理想强度 512 甚至更高，实测却是 MSA2 的有效吞吐高 $8/6.30-1\approx27\%$。连续块 gather、更小的 256/192 片上工作集和省去 VO-RoPE 逆旋转都可能有利于 MSA2；报告没有硬件计数器拆分，也没有对 GLM DSA、CSA 反向的 0.83×、0.96× 做逐项消融。（§3.1，Figure 6）

## Training Infrastructure and Tree-MSA

上下文并行（CP）把长序列切到多卡；本地 query 要选远程块，须先获得历史 index K，算完块号再消费主 KV。MagiSparse 利用两条分支的依赖差异排程：前向先交换 index K，本地同时投影主 QKV；随后交换主 KV，索引侧并行 scoring 和 TopK，两者就绪后进入 sparse attention。反向主 dKV 的归约与 indexer KL backward 重叠，index dK 的归约再与主 QKV 投影 backward 重叠。（§3.2.3，pp.17–18）

![前反向两条分支的 CP 数据交换与计算依赖](./images/figure-9.png)

M4 技术报告 Figure 9（p.17）。上下泳道分别表示计算和传输，箭头标出消费方必须等待的数据。

普通 attention backward 必须等下游传来的 $dO$。索引的 KL 监督来自前向主注意力分布，梯度与下游 $dO$ 无关。因此在跨节点 MoE dispatch-backward 的通信空窗，系统可先重算投影、重放 sparse attention 恢复监督分布，完成 KL backward；$dO$ 到达后再执行主注意力反向，从而缩短串行尾部。（§3.2.3，p.18）

![有无 KL 预取时 MoE 反向通信与 attention 重算的时间线](./images/figure-10.png)

M4 技术报告 Figure 10（p.18）。下半图将不依赖下游梯度的 sparse replay 和 KL 梯度计算移进 MoE 通信窗口。

多轮轨迹的下一次调用会带上已经处理过的前缀。Tree-MSA 沿 16-token 块边界合并共同前缀，把相同历史只算一次；每个 query 仅能看到自己的祖先路径。这个掩码必须在 indexer 扫描和 TopK 选择时生效：若等到主 attention 再 mask，兄弟分支虽然不会进入加权和，却已挤占有限的 128 个块号。（§6.4.2，pp.49–50）

![前缀共享与容量为七个单元的两种打包方式](./images/figure-25.png)

M4 技术报告 Figure 25（p.50）。上图把重复铺开的 14 个单元合并成 8 个；下图每行容量 $M=7$，优先装最长主路径和深处分叉，仅把浅分支拆到另一行，重复的祖先从深前缀减到根 A。图中单元用于说明打包关系。

树上一个 query 的扫描量取决于可见祖先数，同一物理行中较靠后的浅分支可能只需扫描很短的前缀。因此 CP 按祖先路径的实际扫描工作分配负载，再在节点内合并跨节点历史 KV 请求，沿用双分支的通信重叠。（§6.4.2，p.50）

## Inference Optimizations and MFlashKV

Online softmax 的分子与分母同乘 $e^{-m}$ 不改变商，参考值 $m$ 取当前最大 logit 是为保证数值范围。TopK 按 index 分数降序发出块，主 attention 的大 logit 经常落在先访问的块中。Speculative online softmax 因此沿用早期的 $m$，后续块直接累加 $\exp(s-m)$ 与加权 V，省掉逐块 rowmax 和对 192 维输出累加器的重标定；超出安全范围时回退完整更新。索引分数只是访问顺序的依据，并非主 logit 的上界。作者报告主核加速约 10%，未披露具体回退阈值。（§3.3.1，p.20）

MFlashKV 的容量依据是每会话 $2^{20}\times68\times256=17$ GiB 的 FP8 主 KV；v1 同口径为 68 GiB。每一步选择可变化，故完整历史可放在 SSD，HBM 常驻压缩索引、首块和局部块，并缓存近期历史块。每次缺一个完整块恰好读一个 4 KiB 页，页内无读放大。Attn $n-2$ 结束后，Idx $n$ 与 MoE $n-2$ 同时启动。planner 在同一请求、同一层内跨 query 位置去重，解析命中并为缺页预留受保护的 HBM 槽。GPU submission kernel 提交读取即退出；completion kernel 在消费前确认所有必需页可见，读取在途期间无需驻留轮询。（§3.3.2，pp.21–22）

![主干、索引、I/O 提交和完成以及 SSD 在途读取](./images/figure-11.png)

M4 技术报告 Figure 11（p.21）。目标层的异步读与 MoE $n-2$、Attn $n-1$、MoE $n-1$ 重叠，虚线终点是消费所需的完成依赖。

若从提交到目标消费的实际余量为 $W$（两层窗口还须扣除索引和规划），最慢必需页的完成时延为 $L_{\rm slowest}$，暴露出的硬等待为 $\max(0,L_{\rm slowest}-W)$。若假设平均每输出 token 每层去重后缺 8 页，所有请求合计 1,000 tok/s，则稳态需要 $68\times8\times1000=544000$ 页/s，逻辑净载荷约 2.23 GB/s。这个算例给出带宽与 IOPS 需求，平均带宽充足仍不能保证最慢页赶上消费。

在真武 M890、昇腾 950DT 等超节点上，通信很快，留给索引与通信重叠的空间反而较小。将 lookahead indexer 独立放到一组设备，与主干并行，报告端到端延迟降约 10%、吞吐损失低于 2%。小批 TP 下权重搬运占主导，QK GEMM 融合 RMSNorm、RoPE、量化与写缓存，O GEMM 融合 reduce-scatter，减少中间 HBM 往返，报告端到端延迟降约 8%。Figure 1 的 950DT 工作点为每用户 100 tok/s 时每芯片 1,589 输出 tok/s，涵盖整套模型和服务栈。（§3.3.1，pp.20–21）

高并发时，attention 已可用较小微批取得高利用率，稀疏 FFN 的 token 却分散到数百个专家。AFD 分开两个设备池，让多个 attention 微批汇入 EP16 的 FFN 组，INT8 combine 减少回传字节。再拓宽 EP 会缩短专家计算阶段，却更早碰到通信交点，Figure 12 给出这一配平的模型。持续 prefill 还有功耗约束：高功率投影会压低后续 MSA2 与 MoE 的频率。优化 O 投影的数据布局、tile 顺序与复用后，多层 prefill 延迟降近 6%，其中超过一半来自下游提频。（§3.3.3–4，pp.22–25）

单请求 B=1、TP8 时，Fast MegaEngine 用每层两个持久化 kernel 承接 attention 与 MoE，68 层每步每 rank 共 136 个，索引 rank 为 137 个。两个捕获的执行图直接重放；producer 搬权重页和 KV，consumer 发矩阵乘。rank 间将带 epoch 的 16 B 记录推入对端 arena，接收方只等自己所需分片；early dependent launch 允许已释放的计算单元承接后继 kernel，减少整网格同步。（§3.3.5，pp.25–26）

![索引 rank 和主分支 ranks 的单请求持久化 kernel 时间线](./images/figure-13.png)

M4 技术报告 Figure 13（p.26）。Rank 0 独持 68 层索引投影与压缩索引，在第 $n$ 层 kernel 中取 $x'_{n-1}$，利用空闲 MoE workgroups 为第 $n+1$ 层选出 Top-128 并推送块号。模型输入来自目标层之前两层，执行排程只需提前一层；主分支 producer 随后即可预取所选 KV。

## Evidence Scope and Limitations

Figure 6 的主核计时缺少 Indexer、TopK、绝对微秒数和同模型只替换 attention 的 A/B，因而不能从有效 TFLOP/s 排序推出整模延迟排序。对检索质量，共享一张块表、细化块和提前两层取残差同时改变了候选范围与打分条件；缺少等预算多跳任务中分别改变共享方式、块长和 lookahead $m=0,1,2$ 的召回消融。

在完整长上下文 prefill，单个 query 的索引扫描随可见历史线性增长，所有前缀求和仍有二次项，4:1 压缩只减小系数。1M 时 TopK 仍面对 65,536 个块。MFlashKV 的页对齐与调度窗口说明何时有机会隐藏读取，但报告未给高并发缺页分布及相对纯 HBM 的尾延迟对照，这些数据决定 SSD 容量收益能否在同一延迟目标下兑现。（§2.1、§3.1、§3.3.2）
