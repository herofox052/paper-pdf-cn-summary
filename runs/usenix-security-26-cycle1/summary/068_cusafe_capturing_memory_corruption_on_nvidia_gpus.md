## 总体概括

这篇文章的大致领域是 GPU memory safety / sanitizer，面向 NVIDIA GPU 上 CUDA 程序中的 memory corruption 检测。它要解决的问题是：现代 GPU 应用，尤其是 machine learning、scientific computing 和 LLM workloads，大量依赖 C/C++/CUDA 等 memory-unsafe 语言，但现有 GPU memory safety 方案要么依赖定制硬件或 NVIDIA proprietary toolchain，要么覆盖不完整，要么性能开销过高，难以在 commodity NVIDIA GPUs 上部署。

研究动机来自 GPU 生态中日益增多的 spatial memory corruption、temporal memory corruption、UAF、double free 等问题，以及 PyTorch、TensorFlow、PaddlePaddle 等框架中已经出现的 GPU memory bugs。作者提出 CuSafe，一个基于 LLVM 21 pass 和 CUDA API hook 的 GPU sanitizer。它的核心方法是 hybrid metadata scheme：在 pointer 中编码 alignment/type/identity metadata，同时在 buffer 内部放置 in-band exact bounds；再通过 stack epoch tracking 和 virtual address randomization 减少 temporal corruption 下的 metadata confusion。

重要成果包括：CuSafe 在 33 个安全测试程序上对 spatial 和 temporal bugs 都达到 100% coverage，而 compute-sanitizer、GPUShield、cuCatch、LMI 都有不同程度漏报；在 44 个性能 benchmark，包括 Rodinia、PolyBench、Tango、LLaMA2-7B、LLaMA3-8B 上，CuSafe 平均 runtime overhead 为 13%，LLM throughput 平均下降 11%，平均 memory overhead 约 0.3%，固定额外内存为 16.5 MiB，而 compute-sanitizer 平均 slowdown 为 15x，LLM throughput 下降 98%（来源：Abstract；Table 3；Figure 15；Table 6；正文，Section 6）。

## 1. Introduction

作者指出，GPU 已从图形渲染扩展到 scientific computing、machine learning、computer vision 等领域，但 CUDA/OpenACC 生态仍建立在 C/C++ 等 memory-unsafe 语言之上，因此 GPU 应用开始遭遇 CPU 生态长期存在的 memory corruption 问题。论文列举 PyTorch、TensorFlow、PaddlePaddle 中的相关 bug，并强调这些 bug 不只是 robustness 问题，也可能被攻击者利用，例如 GPU 上的 ROP 或破坏深度学习模型准确性（来源：正文，Section 1）。

现有 GPU memory safety 方案存在三类主要不足：GPUShield、LMI 等依赖定制硬件；cuCatch 依赖不可公开使用的 NVIDIA proprietary toolchain；GMOD、clArmor 等 canary-based 方法只能检测部分线性 overflow，不能覆盖 non-linear overflow。NVIDIA compute-sanitizer 虽可部署，但性能开销过高。CuSafe 的目标是在 commodity NVIDIA GPUs 和 open-source LLVM toolchain 上提供可部署、准确且低开销的 GPU sanitizer（来源：正文，Section 1；Table 1）。

论文贡献包括：首次提出可在 commodity NVIDIA GPUs 上部署且具备强检测能力的 practical GPU sanitizer；设计 pointer tagging、in-band buffer bounds、stack epoch tracking、VA randomization 和 check hoisting 等机制；实现 LLVM 21 prototype，并在 44 个性能程序和 33 个安全程序上评估，报告平均性能开销 13%（来源：正文，Section 1）。

## 2. Background & Prior Work

### 2.1 GPU Architecture

论文介绍 GPU memory hierarchy：GPU 由多个 Streaming Multiprocessors (SMs) 组成，支持大量线程并行执行；memory system 包括 shared memory、local memory 和 global memory。shared memory 是 on-chip memory，低延迟但容量有限，例如每个 SM 约 64 KB，并且文中称其访问速度可比 off-chip memory 快 100x；local memory 位于 off-chip memory，用作每个线程私有 stack；global memory 也位于 off-chip memory，由 CPU 端通过 cudaMalloc/cudaFree 等 API 管理，跨 kernel 持久存在（来源：Figure 1；正文，Section 2.1）。

作者强调 GPU cache/TLB 层级对 sanitizer 设计很关键：out-of-band shadow memory 可能造成大量分散 metadata 访问，引发 TLB/cache 压力。CuSafe 因此选择将 metadata 放在每个 buffer 开头的 in-band 区域，以更适合 GPU 并行访问模式（来源：Figure 1；正文，Section 2.1）。

### 2.2 GPU MMU

CuSafe 利用 GPU MMU 操控 memory object 的 virtual address (VA) 来嵌入 metadata。论文以 Blackwell GPU 页表格式为例，说明现代 GPU 支持 2 MB、64 KB、4 KB page sizes，并通过 PD5 到 PD0 等 page directory 层级完成 VA 到 physical page 的转换（来源：Figure 2；正文，Section 2.2）。

核心观察是：VA 到 physical page 的映射由 MMU page directory 内容决定，因此 CuSafe 可以调整 buffer VA 的特定位，让带有 tag 的 VA 仍映射到正确 physical page。这个机制是 global pointer tagging 的基础（来源：Figure 2；正文，Section 2.2）。

### 2.3 Memory Safety Solutions on GPUs

论文将已有 GPU memory safety 方案分为 hardware-based 和 software-based。GPUShield、IMT、LMI、GPUArmor 等 hardware-based 方法性能开销较低，例如 GPUShield/LMI 小于 1%、GPUArmor 小于 5%，但需要专用硬件，因此不可直接部署。GMOD 和 clArmor 是 software-based canary 方案，部署性较好但 detectability 有限。compute-sanitizer 可部署，但文中报告平均 slowdown 约 15x；cuCatch 性能较好但依赖 proprietary toolchain，并且 pointer tag 可能被 overflow 或攻击者破坏（来源：Table 1；正文，Section 2.3）。

CuSafe 的差异在于：它是 software-based，依赖 commodity NVIDIA GPU 已有 MMU 与 LLVM pass；使用 pointer tagging + in-band metadata 来同时覆盖 spatial 和 temporal corruption。Table 1 中还总结了各方案的 metadata、deployability、performance overhead 和 memory overhead；CuSafe 的性能开销为 13%，memory overhead 为固定 16.5 MiB 加 8 bytes/buffer（来源：Table 1）。

## 3. Motivation

作者认为 GPU workload 的高并行性要求 sanitizer metadata 访问必须高吞吐、低带宽压力。out-of-band shadow memory 方案在 GPU 上会引入大量分散 metadata 查询，增加 memory footprint 并给 memory system 带来压力（来源：正文，Section 3）。

部署性也是关键动机：现有 commodity NVIDIA GPU 上可直接使用的 compute-sanitizer 性能开销很高，而 cuCatch、LMI 等方案依赖 proprietary toolchain 或 custom hardware。CuSafe 因此选择使用 off-the-shelf GPU MMU 与 open LLVM toolchain，实现可部署的 hybrid metadata design（来源：正文，Section 3；Table 1）。

## 4. Design of CuSafe

### 4.1 CuSafe Overview

CuSafe 由两个组件组成：custom memory allocator 和 compiler-based instrumentation。allocator 负责分配带 in-band metadata 的 buffer，并返回 tagged pointer；compiler instrumentation 在 pointer dereference 前插入 check，并在必要位置更新 metadata（来源：Figure 3；正文，Section 4.1）。

CuSafe 将 metadata 附着到 pointer 和 buffer 两类对象上。pointer metadata 包括：2^n-aligned size，用于获取 exact bounds 和验证 pointer arithmetic；pointer type bit，用于区分 local/global；identity metadata，用于防止 temporal reallocation 后的 metadata confusion，其中 local pointer 使用 stack epoch，global pointer 使用 randomized VA。buffer metadata 则是在 buffer 开头保存 in-band exact bounds，同时用于 bounds checking 和 liveness tracking；free 时将 exact bounds 清零，使后续访问失败（来源：Table 2；正文，Section 4.1）。

对于 global memory，CuSafe 通过配置 GPU page table 操作 VA bit 来实现 pointer tagging。对于 local/shared memory，由于 NVIDIA runtime 管理其 VA，CuSafe 使用 compiler instrumentation 生成带 tag 的 pseudo-pointer，并在真正 dereference 或传给 uninstrumented external function 前去除 tag（来源：正文，Section 4.1）。

### 4.2 Spatial Corruption Detection

CuSafe 的 spatial detection 由 alignment tagging、in-band exact bounds 和 pointer arithmetic validation 组成。alignment tag 被编码在 pointer 中：global pointer 使用 bits [46:41]，local pointer 使用 bits [53:48]；local/global type 通过 bit 47 区分。6-bit alignment tag 以 logarithmic manner 编码 buffer size，最小 buffer size 为 16 bytes，最大可表示 2^66 bytes（来源：Figure 4；正文，Section 4.2）。

仅依赖 2^n-aligned bounds 会漏掉位于 padding 内但超出真实对象大小的 OOB access，因此 CuSafe 在 buffer 开头放 8 bytes exact size metadata。访问时，它根据 pointer tag 清零低 n 位，将 pointer 定位回 buffer 开头读取 exact bounds，再检查 access 是否在真实 bounds 内（来源：Figure 5；Figure 6；正文，Section 4.2）。

in-band metadata 的 GPU 优势在于 memory broadcast：当 N 个线程访问同一 buffer 的不同位置时，CuSafe 读取同一 metadata 地址，可由 GPU 合并为一次额外 memory transaction；shadow metadata 方案则可能需要 N 次额外访问（来源：Figure 7；正文，Section 4.2）。

CuSafe 还验证 pointer arithmetic 是否破坏 tag metadata。它将 pointer 的可修改部分限制在由 alignment tag 定义的 2^(n+3) 地址范围内；若 arithmetic 后高位发生变化，则将结果 pointer 最高 bit 置 1，延迟到 dereference 时报告，而不是在产生 invalid pointer 时立即终止，以兼容循环末尾等合法但未 dereference 的 invalid pointer（来源：Figure 8；正文，Section 4.2）。

### 4.3 Temporal Corruption Detection

CuSafe 将 temporal detection 融入 spatial metadata：free 时把 buffer 的 in-band exact bounds 清零，因此任何 UAF 访问都会因为 valid size 为 0 而失败。global buffer 通过 instrumentation of cudaFree 清零 metadata 并检测 double-free；local buffer 没有显式 free site，因此在 function exit 时 invalidation（来源：Figure 9；正文，Section 4.3）。

单纯清零 metadata 会受到 metadata confusion 影响：local stack memory 可能被复用，旧 dangling pointer 可能把新 local variable 误认为 metadata；global memory 的 VA 也可能被重新分配给新 buffer。论文用 Figure 10 展示这种 confusion（来源：Figure 10；正文，Section 4.3）。

对 local memory，CuSafe 使用 stack epoch tracking。每个 epoch 包含 5-bit stack depth 和 5-bit generation；local pointer dereference 时要求 pointer 的 stack depth 不大于当前线程 stack depth，且 generation 与对应 depth 当前 generation 相同。作者为并行线程分配两个 global arrays 记录 depth/generation，按 2048 threads/SM 和 256 SMs 保守配置，总共约 524,288 个元素，并导致约 16.5 MiB 固定内存开销（来源：Figure 11；正文，Section 4.3）。

对 global memory，CuSafe 使用 VA randomization。它根据 allocation alignment 随机化 bits [40:A]，其中 A 由 buffer alignment 决定。例如 16 B buffer 可随机化 37 bits，即 bits [40:4]；即使每个 allocation 为 8 GiB，对应 A=33，也仍有 2^8=256 个可能 VA，而 80 GiB H100 最多只能容纳约 10 个此类 allocation；常见 1 MiB allocation 下随机空间为 2^21（来源：Figure 12；正文，Section 4.3）。

### 4.4 Optimization

CuSafe 通过三类优化减少 redundant checks。第一类是 recurring checks：同一地址被多次 dereference 时，只保留 dominance 关系中的 dominating check。第二类是 neighboring checks：同一 basic block 中对同一 base address 的多个 offset check，只保留最大 offset 和最小 offset。第三类是 loop-inductive checks：如果循环内 offset 是 loop-inductive variable，则将 check hoist 到 loop prologue，只检查初始值和最大值；loop-invariant check 是其特殊情况（来源：Figure 13；正文，Section 4.4）。

## 5. Implementation

CuSafe 实现为 LLVM 21 transform pass 和一个用于 hook CUDA APIs 的 dynamic library，总计 2,964 行 C/C++ 代码。编译流程中，CuSafe pass 在 LLVM IR 上插入 check；随后 NVIDIA nvcc backend 将 instrumented IR 编译为 executable；运行时通过 LD_PRELOAD 替换 cudaMalloc 等 memory management API，使分配的 memory 带有所需 metadata（来源：Figure 14；正文，Section 5）。

## 6. Evaluation

论文的 evaluation 分为 security evaluation 和 performance evaluation。实验环境为 Linux 6.12.21、NVIDIA driver 570.144、CUDA 12.8；硬件为 AMD Ryzen 9950X 和 32 GiB NVIDIA RTX 5090（来源：正文，Section 6）。

### 6.1 Security Evaluation

作者构造并扩展了类似 cuCatch 和 LMI 论文描述的 security benchmarks，共 33 个程序，其中 15 个包含 spatial memory corruption，18 个包含 temporal memory corruption。spatial cases 包括 linear 和 non-linear overflow，并覆盖 local memory 的 in-frame 与 cross-frame overflow；temporal cases 包括 immediate/delayed access、UAF、invalid free 和 double free（来源：正文，Section 6.1）。

在 spatial corruption 上，CuSafe 检测 15/15，coverage 100%。compute-sanitizer 检测 3/15，coverage 20%；GPUShield 检测 8/15，coverage 53.3%；cuCatch 检测 10/15，coverage 66.7%；LMI 检测 9/15，coverage 60%。CuSafe 的优势来自 exact bounds metadata，可检测 2^n padding 内的 OOB；相比之下 LMI/GPUShield 只编码 2^n-aligned size，cuCatch 则无法推断 local/shared memory exact bounds（来源：Table 3；正文，Section 6.1）。

在 temporal corruption 上，CuSafe 检测 18/18，coverage 100%。compute-sanitizer 检测 10/18，coverage 55.6%；cuCatch 检测 15/18，coverage 83.3%；LMI 检测 12/18，coverage 66.7%；GPUShield 不支持 temporal memory corruption。compute-sanitizer 漏掉 delayed UAF 和一个 immediate local UAF；cuCatch 因 256-tag random space 出现 tag collision；LMI 因 metadata 只嵌在 pointer 中，free-site invalidation 无法传播到已复制 pointer（来源：Table 3；正文，Section 6.1）。

### 6.2 Performance Evaluation

性能评估覆盖 44 个 testcases：Rodinia 17 个、PolyBench 19 个、Tango 6 个、LLM 2 个，即 LLaMA2 和 LLaMA3。所有 overhead 为 5 次迭代平均值（来源：Table 4；正文，Section 6.2）。

#### 6.2.1 Runtime Overhead

CuSafe 的 execution slowdown 使用 cudaEventElapsedTime 测量，并排除 host-device memcpy 和 initialization。整体上，CuSafe 平均 execution overhead 为 13%，LLM throughput 平均下降 11%。compute-sanitizer 平均 overhead 为 15x，LLM throughput 下降 98%。最坏情况下，CuSafe 在 PolyBench 的 gemm 上 overhead 为 83%，LLaMA3 throughput 下降 18%；compute-sanitizer 在 gemm 上 overhead 达 153x，LLM throughput 最多下降 98.5%（来源：Figure 15；正文，Section 6.2.1）。

memory overhead 方面，Table 5 将 CuSafe 与 LMI、cuCatch 对比：LMI 的 overhead 来自 2^n-aligned fragmentation；cuCatch 固定 160 MiB，加 12.5% scalable overhead；CuSafe 固定 16.5 MiB，加每个 allocation 8 bytes。CuSafe 的 2^n alignment 只施加在 VA 上，不需要为 padding 分配额外 physical memory（来源：Table 5；正文，Section 6.2.1）。

实测 memory overhead 中，CuSafe 平均 overhead 为 0.3%，平均额外内存约 16.5 MiB；cuCatch 平均 15%，约 0.73 GiB；LMI 平均 23%，约 1.10 GiB。LLM benchmark 上，cuCatch 最大 absolute overhead 为 3.79 GiB，LMI 为 6.89 GiB，而 CuSafe 为 16.51 MiB（来源：Table 6；正文，Section 6.2.1）。

#### 6.2.2 Occupancy and Divergence

作者使用 nsight 测量 instrumentation 前后的 CUDA kernel occupancy。在 113 个 CUDA kernels 中，只有 13 个在 CuSafe instrumentation 后 occupancy 下降超过 10%，其中 6 个涉及 matrix multiplication；最大下降为 Rodinia lavaMD 中的 50%。但 occupancy drop 与 runtime overhead 不直接相关，例如 gemm overhead 最高为 83%，但 occupancy drop 为 24%；lavaMD occupancy drop 为 50%，但 runtime overhead 小于 1%。作者据此认为 CuSafe overhead 主要来自 instrumentation instruction 执行时间，而非 kernel occupancy 降低（来源：正文，Section 6.2.2）。

对于 divergence，CuSafe 插入的 conditional branches 只用于 memory access validity check；如果这些 branch 发生 divergence，说明存在 memory corruption，程序应终止。作者测量 instrumentation 前后 divergence rate，未观察到可测量增加（来源：正文，Section 6.2.2）。

#### 6.2.3 Optimized Checks

CuSafe 的三类优化平均移除了接近 20% 的 checks，Figure 16 给出的平均 optimized percentage 为 19.32%。这些优化平均减少 execution time 3.5%，并使 LLM throughput 提升接近 2%。最大收益出现在 lud，优化使 execution time 降低超过 60%，作者将其归因于 lud 中大量 shared memory accesses，移除 redundant checks 后 compiler 能更好优化 shared memory access pattern（来源：Figure 16；正文，Section 6.2.3）。

## 7. Related Work

论文将 CuSafe 放到 CPU memory safety 工作脉络中比较。SoftBound 使用 disjoint/out-of-band metadata 实现 spatial memory safety；BaggyBounds 使用 2^n-aligned allocation 降低 metadata 大小；LowFat 通过重排 VA space 将 metadata 嵌入 pointer；DeltaPointer 使用 pointer high bits 模拟 pointer arithmetic 以实现 auto-invalidation；MTE、PAC、MPX 等硬件机制也被用于 memory safety（来源：正文，Section 7）。

另一类工作使用 shadow memory 记录 byte status，例如 ASan，但 ASan overhead 接近 100%。RSan 使用 in-band redzone 保存 buffer size，与 CuSafe 在概念上有相似性。作者强调两者目标不同：RSan 面向 CPU，主要减少 redundant metadata retrieval；CuSafe 面向 GPU，高并行访问下通过 in-band metadata 利用 broadcast，并额外加入 pointer arithmetic validation、temporal protection for global/local pointers 等机制（来源：正文，Section 7）。

## 8. Discussion

CuSafe 当前以 object-level bounds 为单位，因此不能检测同一 object 内部两个 fields 之间的 intra-object overflow。理论上可将每个 field 视作单独 object，但会显著增加 tracked objects 数量和性能开销（来源：正文，Section 8）。

对于 benign overflow，CuSafe 能容忍仍在 2^n-byte boundary 内的临时 overflow；例如 600 B object 按 1 KB alignment 处理时，p += 700 后再恢复不会被 invalidated，因为没有修改 tag metadata。但如果 pointer arithmetic 跨过 2^n-aligned boundary，即使之后恢复，也会被标记 invalid，可能产生 false alarm；作者认为此类情况较少（来源：Figure 17；正文，Section 8）。

对于 uninstrumented libraries，例如 cuDNN、cuBLAS，CuSafe 可在调用前 stripping local/shared pointer metadata；global pointer tagging 由 MMU 和 LD_PRELOAD 分配路径支持，因此 uninstrumented library 仍可安全 dereference global pointers。对未带 tag 的 local/shared pointer，CuSafe 可通过 tag bits 为 0 避免 false positive（来源：正文，Section 8）。

CuSafe 不支持 dynamic shared memory 和 in-kernel malloc，因为这些 allocation 由 NVIDIA proprietary runtime 或 kernel 内部机制管理，难以拦截并绑定 metadata。作者认为这两类特性实践中较少使用：dynamic shared memory 容量有限，static allocation 通常足够；in-kernel malloc 相比 host-side cudaMalloc 有显著性能开销（来源：正文，Section 8）。

CuSafe 虽针对 NVIDIA GPU 设计，但其底层依赖的是现代 GPU 普遍具备的 MMU。AMD HIP 的开放性可能更利于移植；Intel 和 Apple 的低层 memory management API 更受限。当前 prototype 只实现于 LLVM framework，因此不支持 JIT compilation 等场景（来源：正文，Section 8）。

## 9. Conclusion

论文总结 CuSafe 是第一个 practical GPU memory sanitizer，能够在 commodity NVIDIA GPUs 上有效检测 spatial 和 temporal memory errors。它只依赖 off-the-shelf hardware 和 open toolchain，通过 pointer tagging 与 in-band metadata 实现精确、低开销检测。实验表明，CuSafe 在安全测试中达到 full detection coverage，同时在多类 GPU benchmarks 和 LLM workloads 上保持 13% runtime overhead 和很低的 memory overhead（来源：正文，Section 9；Table 3；Figure 15；Table 6）。

## Ethical Considerations

作者认为 CuSafe 旨在提升 commodity NVIDIA GPUs 上 CUDA 程序的 reliability 和 security，不引入新的攻击面。security evaluation 使用本地 synthetic benchmarks，而非真实程序 exploit；研究重点是检测 memory bugs 而不是利用漏洞。作者还说明了三类 stakeholder：GPU manufacturers、system developers 和 general users，并认为公开 CuSafe 有助于 GPU 生态更安全（来源：Ethical Considerations）。

## Open Science

论文声明遵循 USENIX Security '26 open science policy，并公开 CuSafe 的 source code，包括 LLVM pass、dynamic linking library 和全部 benchmarks，计划在论文接收后继续维护代码（来源：Open Science）。