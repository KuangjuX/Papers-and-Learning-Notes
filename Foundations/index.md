# 基础归档

记录原理、数学推导、教程、课程、教材与开发参考。

[AI Infra 面试基础](07_Books_and_Technical_References/Interview-AI-Infra/index.md)：CUDA、数值格式、分布式 Attention、推理成本与 C++。

| 主题 | 内容 |
| --- | --- |
| [待分类](00_Inbox/index.md) | 0 篇内容笔记 |
| [Attention](01_Attention/index.md) | 7 篇内容笔记 |
| [推理与 KV Cache](02_Inference_and_KV_Cache/index.md) | 推理成本与缓存复用 |
| [分布式训练与 MoE](03_Distributed_Training_and_MoE/index.md) | MoE 与序列并行 |
| [GPU 编译与性能](04_GPU_Compiler_and_Performance/index.md) | 15 篇内容笔记 |
| [模型架构与推理能力](05_Model_Architecture_and_Reasoning/index.md) | 4 篇内容笔记 |
| [计算基础](06_Computing_Foundations/index.md) | 25 篇内容笔记 |
| [教材与技术参考](07_Books_and_Technical_References/index.md) | 22 篇内容笔记 |
| [量化](08_Quantization/index.md) | 数值格式、混合精度与 FP8 缩放 |

## 按主题查找

### Attention

- [attention-sinks](01_Attention/Attention-Sinks/index.md)
- [[译] 用 60 幅图从零构建 FlashAttention-4](01_Attention/B200-Attention/index.md)
- [FlashAttention 笔记](01_Attention/FlashAttention.md)
- [Flash-Decoding for long-context inference](01_Attention/FlashDecoding.md)
- [Linear Attention](01_Attention/LinearAttention.md)
- [Multi-head Latent Attention](01_Attention/MLA.md)
- [Sparse Attention](01_Attention/SparseAttention.md)

### 推理与 KV Cache

- [推理的计算、访存与复用成本](02_Inference_and_KV_Cache/inference-costs.md)
- [KV 预取中的 I/O 完成与计算重叠](02_Inference_and_KV_Cache/kv-prefetch-overlap.md)

### 分布式训练与 MoE

- [分布式训练与 MoE](03_Distributed_Training_and_MoE/index.md)
- [Ring Attention、Ulysses 与在线归一化](03_Distributed_Training_and_MoE/Sequence-Parallelism/distributed-attention.md)

### GPU 编译与性能

- [CUDA](04_GPU_Compiler_and_Performance/CUDA/index.md)
- [GPU 算子](04_GPU_Compiler_and_Performance/Ops/index.md)
- [[译] tcgen05 入门：从零实现 B200 GEMM](04_GPU_Compiler_and_Performance/B200-GEMM/index.md)

### 模型架构与推理能力

- [学习路线](05_Model_Architecture_and_Reasoning/Learning-Paths/index.md)
- [优化方法](05_Model_Architecture_and_Reasoning/Optimization/index.md)
- [Transformer](05_Model_Architecture_and_Reasoning/Transformer.md)
- [神经网络](05_Model_Architecture_and_Reasoning/neural-network.md)

### 计算基础

- [计算机体系结构](06_Computing_Foundations/Architecture/index.md)
- [编译原理](06_Computing_Foundations/Compiler/index.md)
- [编程语言](06_Computing_Foundations/Programming/index.md)
- [系统](06_Computing_Foundations/Systems/index.md)

### 教材与技术参考

- [教材阅读](07_Books_and_Technical_References/Books/index.md)
- [课程笔记](07_Books_and_Technical_References/Courses/index.md)
- [数学基础](07_Books_and_Technical_References/Math/index.md)
- [工具与环境](07_Books_and_Technical_References/Tools/index.md)

### 量化

- [量化](08_Quantization/index.md)
- [FP32、FP16、BF16 与混合精度](08_Quantization/floating-point.md)
- [FP8 Current Scaling：量化、缩放与精度边界](08_Quantization/fp8-current-scaling.md)
