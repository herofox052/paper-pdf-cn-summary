## 总体概括

这篇文章的大致领域是 fully homomorphic encryption (FHE) compiler、cross-scheme FHE code generation 和 GPGPU 加速。它要解决的问题是：现有 FHE compiler 要么主要面向单一 FHE scheme，要么用静态规则做 cross-scheme mapping，并且很少把 FHE scheme 选择与 GPU kernel scheduling 联合优化，导致同一程序在不同数据规模、精度要求和硬件资源下容易产生低效执行计划。

研究动机是 SIMD-FHE（如 CKKS/BGV/BFV）和 SISD-FHE（如 DM/AP/CGGI/TFHE）各有适用场景：SIMD-FHE 适合大批量线性或张量计算，但参数大、延迟高；SISD-FHE 适合小规模、低延迟、LUT/Boolean-style 计算，但难以扩展到大规模 arithmetic-heavy workloads。作者认为 cross-scheme FHE compiler 必须动态权衡 operation pattern、approximation precision、scheme conversion cost 和 GPU execution cost。

作者提出 Libra，一个基于 MLIR 的 GPU-aware cross-scheme FHE compiler。Libra 的核心方法是 pattern-scheduling co-optimization：先在 middle-end 用 cost model 对 SIMD-FHE、SISD-FHE 和 scheme conversion 进行 cost-aware graph rewriting，再在 back-end 构造 GPU-aware operator graph，通过 operator packing、operator fusion、multi-stream asynchronous kernel scheduling 提升 SM 和 memory bandwidth 利用率。实验表明，Libra 在 microbenchmarks 上最高达到约 270× speedup，在 end-to-end applications 上相对 state-of-the-art cross-scheme baseline 最高达到约 19× speedup，并将 SM active 和 memory bandwidth utilization 分别提升 44% 和 36.1%（来源：Abstract；Table 5）。

## 1. Introduction

本文指出，FHE 能在不暴露 plaintext 的情况下执行计算，但把真实应用转换成高效 FHE computation 仍然困难，原因包括 FHE scheme 本身复杂、operator cost 高，以及底层硬件尤其是 GPU 的并行执行特性复杂。作者把 FHE scheme 粗略分为 SIMD-FHE 和 SISD-FHE：SIMD-FHE 可在一个 ciphertext 中打包多个 plaintext，适合 privacy-preserving neural network inference 等批处理；SISD-FHE 每个 ciphertext 只加密一个 plaintext，适合小规模、时间敏感的计算。

文章强调已有 FHE compiler 的两个主要不足：第一，scheme 选择常常是静态规则，无法根据输入规模、精度和硬件状态动态选择最优 scheme；第二，algorithm-level optimization 与 hardware-level scheduling 分离，不能充分利用 GPU 的 streaming multiprocessors、global memory bandwidth 和 asynchronous execution。

### 1.1 Our Contributions

Libra 的贡献包括四点。第一，提出 unified cost-based model，把 SIMD-FHE 与 SISD-FHE 的 operator cost 和 state decision 纳入同一编译框架。第二，提出 GPU 上 adaptive cross-scheme compilation，根据 precision constraints 和 concrete hardware platform 选择 SIMD-FHE 或 SISD-FHE operator。第三，进行 kernel-level utilization optimization，通过重构 dataflow graph 并利用 GPU asynchronous computing 改善 SM 和 memory bandwidth 利用率。第四，实验显示 Libra 在 microbenchmarks 和 applications 上分别获得最高 270× 和 19× 的性能提升，并使 compute unit 与 memory bandwidth utilization 分别提升 44% 和 36.1%（来源：正文，Section 1.1；Table 5）。

### 1.2 Related Works

作者把相关 FHE compiler 分为三类。SIMD-FHE compilers 主要优化 BFV/BGV/CKKS 上的 multiplicative depth、bootstrapping、scale management 和 nonlinear approximation；SISD-FHE compilers 通常把程序转成 Boolean circuits 或 LUTs，再优化 bootstrapped gates；cross-scheme compilers 如 E3、HEIR、Google HEIR 开始支持多 scheme mapping，但仍缺少统一 cost-aware framework 和 GPU-aware scheduling。Table 1 对比了多个 compiler 的特性，Libra 同时支持 Bootstrap、SIMD-Slot、SIMD-Coeff.、Logic Gates、Ciphertext Conversion 和 GPU Support，而表中其他 selected compilers 没有同时覆盖这些能力（来源：Table 1）。

## 2. Background and Preliminaries

### 2.1 Notations

论文定义了后续使用的符号：λ 表示 security parameter，q/Q 表示 ciphertext moduli，通常 Q > q；RN,Q = ZQ[X]/(X^N + 1) 表示 cyclotomic quotient ring，Zn+1_q 表示 SISD-FHE 中常见的 integer vector space。作者还约定用带 tilde 的小写字母表示 polynomial，用粗体小写字母表示 vector。

### 2.2 FHE Schemes

作者主要讨论两类 FHE scheme：SIMD-FHE 和 SISD-FHE。SISD-FHE 把一个 plaintext 加密到一个 ciphertext；SIMD-FHE 把多个 plaintext 打包到一个 ciphertext。两类 scheme 都可基于 standard lattice hardness problems 实例化。

#### 2.2.1 The SISD-FHE Schemes

SISD-FHE 支持 Encryption/Decryption、homomorphic addition/subtraction/constant multiplication，以及 Look-Up Table (LUT)。其中 SISD-LUT 可在 ciphertext 上直接计算函数 Fq(m)，是 SISD-FHE 处理 comparison、Boolean-style nonlinear function 的核心机制。

#### 2.2.2 The SIMD-FHE Schemes

SIMD-FHE 的单个 ciphertext 可加密 plaintext vector，支持 Encryption/Decryption、homomorphic addition/subtraction/multiplication，以及 SIMD-LUT。作者有意省略具体 encoding 细节，因为本文重点是 compiler-level cost modeling 和 scheduling，而不是 scheme construction。

#### 2.2.3 Scheme Conversion

为了在同一 FHE program 中切换 scheme，Libra 使用 scheme conversion。SISD-FHE 到 SIMD-FHE 的转换记为 S TO M，可把多个 SISD ciphertext 合并为一个 SIMD ciphertext；SIMD-FHE 到 SISD-FHE 的转换记为 M TO S，可从一个 SIMD ciphertext 中提取多个 SISD ciphertext。后续 cost-aware compilation 会把 M TO S 和 S TO M 的 latency 纳入优化。

## 3. The Libra Compiler

本节介绍 Libra 的整体 compiler framework。Libra 是一个 pattern-scheduling co-optimizing framework，用于把 FHE programs 生成到 highly parallel architectures，尤其是 GPGPU。

### 3.1 Motivation

作者提出两个动机。第一，Scheme-Specific Pattern Characterization：SIMD-FHE 和 SISD-FHE 的效率会随 input size 和 precision requirement 大幅变化，因此不能只按 operation type 静态选择 scheme。Figure 3 的 FindMin/Compare 实验显示，小输入时 SISD-FHE 因 lightweight operators 更快；输入变大后，SIMD-FHE 可通过 batching 摊销成本；精度要求提高时 trade-off point 会右移，因为 SIMD-FHE 需要更高阶 polynomial approximation，而 SISD-FHE 的性能惩罚更小（来源：Figure 3；正文，Section 4.1）。

第二，Hardware Resource Utilization：现有 FHE compiler 缺少 GPU microarchitecture awareness，容易产生 global memory transfer stall、fine-grained kernel launch overhead 和低 SM utilization。Libra 因此把 high-level FHE operator pattern 与 low-level GPU scheduling 联合建模。

### 3.2 Libra Overview

Libra 基于 MLIR 构建，front-end 使用 Polygeist 把 input C programs 转成 MLIR；middle-end 把标准 MLIR operations/data types lowering 到自定义 FHE dialects；back-end 再 lowering 到 CUDA-compatible IR 并生成 CUDA C++ code（来源：Figure 1）。

Libra 的 pipeline 包括五个阶段。Front-End Passes 保留 plaintext program semantics，使用 affine、scf、arith、memref、func 等 MLIR built-in dialect。Segmentation Optimization 定义 scfhe、simd、sisd 等 FHE IR dialect，先用 scfhe 表示 encrypted scalar/vector/tensor 的 common operations，再根据 cost model lowering 到 scheme-specific dialects（来源：Figure 2）。Encoding Optimization 自动选择 coefficient-slot encoding，并尽量让连续计算停留在 NTT domain，同时使用 lazy relinearization。Parameter Optimization 根据 M TO S、S TO M 的位置动态调整 SIMD-FHE multiplication levels，减少 bootstrap 浪费。Operator Packing & Kernel Scheduling 把 simd/sisd IR lowering 到 gpu IR，并进行 GPU-specific operator packing 和 asynchronous scheduling（来源：Figure 1；Figure 2）。

### 3.3 Threat Model

论文采用 standard two-party model：client 持有 private data，把 encrypted computations 外包给 semi-honest server，server 配备 GPU。server 知道 program logic、compiler output、operator scheduling、scheme transitions 和 GPU kernels，但不应获得 encrypted input 或 intermediate ciphertexts 的 plaintext 信息。作者假设 compiler 会诚实地按照 input program specification 生成 FHE program。

## 4. Cost-Aware Compilation

本节是 Libra 的核心：用 lightweight cost model 在 precision constraints 下最小化 encrypted execution latency。作者先展示 SIMD-FHE/SISD-FHE trade-off，再定义两类 scheme 的 cost model、scheme conversion cost，并用这些模型指导 compiler partitioning 和 graph rewriting。

### 4.1 SIMD-FHE vs. SISD-FHE Trade-offs

作者用 FindMin 说明 scheme 选择不能静态化。FindMin 的核心是 homomorphic comparison。SIMD-FHE 通常用 minimax composite polynomial 近似 sign function；SISD-FHE 用 SISD-LUT 直接做 Boolean comparison。Figure 3 显示，在 Compare 和 FindMin 中，小数据规模下 SISD-FHE latency 更低；数据规模增长后，SIMD-FHE 因 batching 更有优势；当 MAE 从 10^-2 提高到 10^-4 时，trade-off point 右移，因为 SIMD-FHE 的 high-degree polynomial cost 增加更明显（来源：Figure 3）。

### 4.2 Cost Model

Libra 分别为 SIMD-FHE 和 SISD-FHE 建模。核心思想是把 dataflow graph 按 topological levels 分层，估计每个 level 的 operator execution cost，并把 approximation precision 和 GPU resource state 纳入 CostLUT。

#### 4.2.1 SIMD-FHE Cost

SIMD-FHE 原生 linear operations 的 cost 相对容易估计，难点在 nonlinear functions 的 polynomial approximation cost。Libra 对 smooth operators 使用 Chebyshev polynomial，对 sharp/discontinuous operators 使用 Minimax composite polynomial。Algorithm 2 会先对 DFG topological sort，然后对每层 nonlinear operator 做 approximation linearization，并把得到的 linear operator set 的 CostLUT latency 累加得到估计 cost（来源：Algorithm 2）。

Appendix B.1 给出了 CostLUT 示例：在 N = 2^16 时，HADD、PMULT、HMUL、HROTATE 在 level 16/8/4/2 上分别有不同 latency；例如 HMUL 从 level 16 的 2.0029 ms 降到 level 2 的 0.2743 ms，HROTATE 从 3.7616 ms 降到 0.5116 ms（来源：Table 6）。对于 sign function，达到 output error < 10^-2 需要 degree-6,561 polynomial 并消耗 16 levels；达到 10^-4 需要 degree-531,441 polynomial 并消耗 29 levels，输入范围需限制在 [-8, 8]（来源：正文，Appendix B.1）。

#### 4.2.2 SISD-FHE Cost

SISD-FHE 的主要 cost 来自 SISD-LUT。Algorithm 3 用 DFG、GPU state、operator type、input size 和 target precision ε 查询 CostLUT，并结合可并行 operation 数、GPU memory capacity、waves/tiles 来估计 latency（来源：Algorithm 3）。Appendix B.2 把 SISD-LUT 分解为 KeySwitch、BlindRotate 和 SampleExtract，并指出其确定性结构适合 GPU scheduling。Table 7 显示 SISD-LUT latency 随 ciphertext 数和 precision 增加而上升：例如 ε = 10^-2 时，1024 ciphertexts 的 SISD-LUT 为 348.518 ms；ε = 10^-4 时为 409.706 ms（来源：Table 7）。

### 4.3 Scheme Conversion Cost

Libra 在 SIMD-FHE 和 SISD-FHE domain boundary 插入 M TO S 或 S TO M，因此必须显式估计 conversion overhead。作者用 CostLUT[op, counts] 建模，其中 op 是 M TO S 或 S TO M，counts 是 SISD-FHE ciphertext 数。Table 9 显示，当 points 为 1、64、128 时，M TO S latency 分别为 31.34 ms、34.66 ms、54.04 ms，S TO M latency 分别为 161.43 ms、212.61 ms、222.47 ms；M TO S 因并行优化，在提取最多 128 个 SISD ciphertext 时 latency 增长较小（来源：Table 9；正文，Appendix B.3）。

### 4.4 Compilation Approach

Libra 的 segmentation optimization 把 plaintext DFG 转成高效 FHE execution plan。Figure 4 以 Minimum Euclidean Distance 为例：先从 plaintext DFG 出发，再通过 SCHEME-PARTITION 生成 SIMD-FHE/SISD-FHE subgraphs，最后通过 COST-REWRITE 减少 conversion overhead，得到 cross-scheme 或纯 SIMD-FHE 的最终方案（来源：Figure 4）。

SCHEME-PARTITION 先为每个 operation node 选择局部最优 scheme：linear arithmetic operators 通常 lowering 到 simd；nonlinear 或 table-friendly operators 根据 CSISD-FHE 与 CSIMD-FHE 的 cost 比较选择 sisd 或 simd，并用 ε 控制 precision。COST-REWRITE-DOWN 从上到下检查 simd-to-sisd boundary，决定插入 M TO S 还是把后继节点改写成 simd。COST-REWRITE-UP 从下到上检查 sisd-to-simd boundary，决定插入 S TO M 还是把节点改写成 simd。Figure 5 给出了三类 rewrite rules 的形式化规则（来源：Figure 5）。

Appendix B.4 进一步给出 Algorithm 5：COST-REWRITE 是迭代 pass，包含 top-down allocation 和 bottom-up refinement，最多迭代 Nmax = 20，并根据 Lslim = 3、Lbase = 0 决定 slim/base bootstrapping，同时进行 redundant bootstrapping pruning 和 conversion cost amortization（来源：Algorithm 5）。

## 5. Scheduling

Libra 的 back-end 重点是 operator packing 和 kernel scheduling。目标是把 middle-end 的 FHE primitives DFG 转成 GPU-aware operation flow graph，并利用 GPU hierarchical parallelism 与 asynchronous execution。

### 5.1 Operator Graph Construction

Libra 首先做 Dialect Lowering，把 FHE IR lowering 到 gpu IR。SIMD-FHE ciphertext 映射为 GPU multidimensional tensor buffer，SISD-FHE ciphertext 映射为 vector buffer，并标注 gpu.global 或 gpu.shared 等 memory space。FHE primitives 如 homomorphic addition、multiplication、LUT 被 lowering 成 GPU operators；ciphertext read/write 被转换为 global/shared memory load/store（来源：Figure 7）。

随后，Task Identification 使用 pattern-driven operator packing：loops、iterative accumulations 等 recurrent patterns 被封装为 coarse-grained GroupTask；reduction 等独立 GPU operators 被封装为 fine-grained OpTask。Figure 6 以 A·s + b 为例展示 operation flow graph，其中 D&E 表示 diagonal extraction/plaintext encoding，R 表示 Rotate，M 表示 plaintext-ciphertext multiplication，S&M 表示 multiplication 后 accumulation，RS 表示 reduce-sum（来源：Figure 6）。

最后，Aggressive Operator Fusion 合并相邻 operators。lightweight fusion 用于合并低成本 element-wise additions/multiplications，以减少 intermediate memory allocations 和 memory traffic；load-balancing fusion 把 lightweight kernels 与 computationally heavy kernels 合并，以减少 warp idling、pipeline stalls 和 kernel launch overhead。

### 5.2 Kernel Scheduling

Kernel scheduling 使用 gpu 和 async dialect，将 high-level operator graph 映射到 concrete GPU execution。Libra 采用 multi-stream execution model，让每个 logical stream 对应独立 command queue，从而 overlap computation 和 memory movement。依赖由 !gpu.async.token 表示，任务通过 gpu.launch async 异步发起，memory transfers 通过 gpu.memcpy async 发起，async.collect 定义 synchronization scope，并用 gpu.event.record 与 gpu.stream.wait.event 处理 cross-stream dependencies。这样可以隐藏 communication latency 并提升 throughput。

## 6. Evaluation

### 6.1 Experiment Setup

Libra 是 MLIR-based compiler，使用 Polygeist 生成 IR，生成的 CUDA code 由 NVCC 编译。底层 CUDA FHE library 包括作者自研 CKKS、TFHE 和 Pegasus scheme conversions，library 开源在 FlyHE。实验平台为 Intel Xeon Silver 4310 @ 2.10GHz、500GB memory、NVIDIA A100 40GB、1.5TB/s bandwidth，软件环境包括 GCC/G++-13、CUDA-12.6、Clang-4.0.0（来源：Table 2）。默认参数中 SISD-FHE 使用 n = 1024/2048、log2(q)=32/64；SIMD-FHE 使用 N = 65536、Max(log2(qi))=61、log2(Q)=1867，并用 LWE estimator 保证 128-bit security（来源：Table 3）。

### 6.2 Microbenchmarks

在 pure SIMD-FHE programs 中，Libra 与 [15] 在 inner product 和 euclidean distance 上性能相近；matrix-vector multiplication 中 Libra 与 [15] 都采用 BSGS [58]，但 Libra 通过 operator fusion 和 parallelization 获得 1.7× speedup；layernorm 中 Libra 由于更好的 GPU scheduling 获得 2× speedup；128-point SoftMax 中 Libra 利用 cross-scheme compilation 获得 3.3× speedup（来源：Figure 8；正文，Section 6.2）。

在 pure SISD-FHE programs 中，inner product 和 matrix-vector multiplication 任务里 ArctyrEx [49] 使用 SISD-FHE，而 Libra 和 [15] 被编译到 SIMD-FHE，因此获得 6230× speedup。minimum value 任务在 16,384 inputs 时，Libra 选择 SIMD-FHE，比始终使用 SISD-FHE 的 CHESS [91] 快 2.5×；Libra 和 Engorgio [13] 都使用 SIMD-FHE 时，Libra 通过 operator packing 和 kernel scheduling 仍快 1.2×。Fibonacci sequence 任务中，Libra 通过充分利用 GPU resources，相对 [15] 获得 270.4× speedup（来源：Figure 9；正文，Section 6.2）。

### 6.3 Evaluation on End-to-End Applications

Minimum Euclidean Distance 中，小数据规模时 Libra 和 [15] 都使用 cross-scheme strategy；当 data scale 增至 1024 时，Libra 切换到 SIMD-FHE。通过 scheduling 和 operator fusion，Libra 相对 [15] 最高获得 19.5× performance improvement（来源：Figure 10(a)）。

Homomorphic Database Data Analysis 中，任务是从 encrypted database 中统计 65 岁以上人数。Libra 使用 SISD-FHE，在 32 data 上分别相对 Opera [55] 和 [15] 获得 1.86× 和 2.1× speedup（来源：Figure 10(b)；正文，Section 6.3）。

Homomorphic K-Means 中，Table 4 比较了 manually-tuned GPU implementation、[15] 和 Libra。Libra 在不同 points/centroids 下均显著更快；例如 1024 points、4 centroids 时，manually-tuned 为 1692.49 s，[15] 为 399.84 s，Libra 为 76.21 s。整体上，Libra 相对 manually-tuned GPU implementation 和 [15] over GPU 分别达到 23× 和 5× speedup（来源：Table 4；正文，Section 6.3）。

Homomorphic ResNet-20 中，Libra 对比 AutoFHE [7] 和 ReSBM [74]。在 ReLU approximation 设置下，Libra 通过 level management 把 [7] 的 latency 从 9.75 s 降到 6.13 s，把 [74] 的 latency 从 15.93 s 降到 12.25 s（来源：正文，Section 6.3；Appendix C.1）。Appendix C.1 还说明，Libra 在 CIFAR-10 上复现 [7] 和 [74] 的 accuracy，分别为 92.98% 和 90.8%，并把 ResNet-20 中 ReLU polynomial approximation 的 bootstrapping 次数从 11 减少到 8（来源：Figure 12；正文，Appendix C.1）。

### 6.4 Performance Analysis

作者把 Libra 的性能收益归因于 cost-aware compilation 和 GPU scheduling。Figure 11 展示 128-point softmax breakdown，Libra 通过 cross-scheme compilation 显著降低 max-reduction time（来源：Figure 11）。Table 5 使用 Nsight Systems 在 K-Means 2 centroids/16 points 上测量 GPU utilization：[15] 的 SMs Active 为 19.1%、Bandwidth 为 11.5%；Libra 的 SMs Active 为 63.1%、Bandwidth 为 47.6%，分别提升 44% 和 36.1%（来源：Table 5）。

### 6.5 Limitation

当前 COST-REWRITE strategy 快速且有效，但面对更复杂 FHE workloads 时可能得到 suboptimal solution。作者计划未来探索更高效的 cost-rewriting methods，以进一步提升 highly parallel environments 中的 FHE program execution。

## 7. Conclusion

论文总结说，Libra 是一个 GPU-based FHE compiler，提供 cost-aware cross-scheme optimization，并把 FHE scheme operator cost 与 GPU kernel scheduling 结合起来。实验表明，Libra-compiled programs 在 end-to-end applications 中相对 state-of-the-art solutions 最高达到 19× lower latency（来源：正文，Section 7）。

## Ethical Considerations And Compliance With The Open Science Policy

作者说明实验仅使用 synthetic workloads 和 benchmark datasets，不涉及真实用户数据或生产系统。Libra 的目标是提升 FHE 实用性，使 encrypted computation 更高效，从而支持 secure cloud computing 和 privacy-preserving computation。作者还声明研究遵守相关法律和 ethical guidelines，使用 standard security parameters，并把系统定位为 research prototype。

## Open Science

作者承诺提供 compiler design、optimization techniques 和 experimental setup 的详细说明，并使用 publicly available benchmarks 或 synthetic datasets。论文还说明 source code 与 benchmark configurations 将公开发布，artifact 会提交 artifact evaluation，Zenodo DOI 为 `10.5281/zenodo.17962002`（来源：正文，Open Science）。

## Appendix A. Parameter Optimization

Appendix A 详细说明 Libra 的 level management。Algorithm 4 从 topologically sorted graph 的 sink nodes 反向传播 level requirements，为每个 SIMD-FHE operation 计算 minimal assigned levels；遇到 scheduled bootstrapping 时把 input level 重置为 minimum bootstrap threshold，遇到 SIMD-HMUL 时增加 level consumption，并把需求传播到 parent nodes（来源：Algorithm 4）。

## Appendix B. Cost Model Details

Appendix B 补充 CostLUT 构造和 scheme conversion cost。B.1 给出 SIMD-FHE operator latency 与 bootstrapping latency；B.2 给出 SISD-FHE operator latency，并解释 SISD-LUT 的 KeySwitch、BlindRotate、SampleExtract 结构；B.3 给出 M TO S 和 S TO M conversion latency；B.4 给出 COST-REWRITE Pass 的迭代算法（来源：Table 6；Table 7；Table 9；Algorithm 5）。

## Appendix C. Details in the Evaluation

Appendix C 解释复杂 benchmark 的实现细节。LayerNorm 使用 inverse square root 的 optimized Newton iteration；SoftMax 使用 numerically stable form `exp(xi - M) / Σj exp(xj - M)`，inverse 用 Goldschmidt algorithm，exponential 使用 `(1 + x/2^8)^(2^8)` approximation；Data Analysis 全部编译为 SISD-FHE；K-Means 使用 cross-scheme 并用 [78] 找 nearest centroid；ResNet-20 在 CIFAR-10 上评估，并通过更细粒度的 bootstrapping insertion 降低 bootstrapping 次数（来源：正文，Appendix C.1；Figure 12）。

Appendix C 还列出 benchmark input ranges：inner product、euclidean distance、matrix-vector multiplication 使用 [-128, 128]；softmax、layernorm、min、min-index 使用 [-8, 8]；Fibonacci 使用 16-bit precision；K-Means、ResNet-20、minimum euclidean distance 使用 [-2, 2]；data analysis 假设 8-bit integer inputs。作者称这些参数均满足 128-bit security，并且相关任务的 error probability 可忽略（来源：正文，Appendix C.1）。