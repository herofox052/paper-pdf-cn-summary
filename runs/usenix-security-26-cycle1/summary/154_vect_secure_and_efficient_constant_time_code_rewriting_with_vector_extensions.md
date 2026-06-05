## 总体概括

这篇文章的大致领域是 timing side-channel defense、constant-time code rewriting 和 compiler-based security transformation。它要解决的问题是：现有 Constant-Time (CT) rewriting 通过 Data-Flow Linearization (DFL) 和 Control-Flow Linearization (CFL) 消除 secret-dependent memory access / branch，但会触碰大量 differential set 地址，导致显著性能开销。

研究动机是：Vector Extensions (VE)，尤其 Intel AVX-512，理论上能用 SIMD 降低 CT rewriting 的内存访问和指令数量；但 AVX-512 的 mask、gather/scatter、packed load/store 是否本身满足 CT 语义此前缺乏系统验证，直接使用可能引入新的 timing channel。

作者的核心方法是 VeCT：先用统计测试总结 AVX-512 memory instructions 的安全使用规则，再基于这些规则设计新的 CT load/store 和 vectorized CT load/store rewriting 策略，包括 dummy memory layout、消除 preemptive data loads、以及用 vct_load/vct_store 合并多个 CT 访问。VeCT 基于 LLVM 9.0 和 Constantine 实现。

重要成果包括：作者提出三条 AVX-512 safe-use rules：Packed Load 即使 mask secret-dependent 也满足 CT；Packed Store 只要 mask 至少有一位为 1 即满足 CT；Gather/Scatter 在 all-one mask 下，只要每个 cache line 被统一访问即可满足 CT（来源：正文，Section 4）。他们还发现 Constantine 的 AVX-512 masked scatter 用法存在 CT violation，taken=true 的执行时间约为 taken=false 的 10.3×（来源：正文，Section 4.4；Figure 6）。在真实应用中，VeCT 的 gather/scatter-based Vector 相比 Constantine+ 几何平均降低 46.0% overhead，packed load/store-based Vector 降低 42.9%，最高降低 98.9%（来源：Table 1）。

## Abstract

摘要说明，timing channels 可通过执行时间泄露 secret；CT disciplines 用 DFL/CFL 消除 secret-dependent memory access 和 branch，但通常大幅增加 memory footprint。VeCT 是 compiler-based code rewriter，利用 AVX-512 vector extensions 在保持 CT guarantee 的同时提升性能。作者先通过 rigorous statistical tests 推导 AVX-512 safe-use rules，并发现 state-of-the-art CT rewriter Constantine 的未知漏洞；再设计减少不必要 data loads、支持 vectorization 的 rewriting 策略。实验显示，在 AES、Blowfish 等真实应用中，VeCT 相比 state-of-the-art 最多降低 98.9% transformed-code overhead（来源：Abstract）。

## 1 Introduction

Introduction 首先解释 CT rewriting 的基本代价：DFL 会把 `A[s]` 这类 secret-dependent memory access 改写为遍历整个候选地址集合；CFL 会执行分支两侧并用 CT selection 合并结果。这样可消除 secret-dependent control flow / data flow，但 differential set 往往很大，导致显著 memory footprint 和性能开销。作者在评估中观察到 prior CT rewriting 可带来 3.6× 到 70.5× overhead（来源：正文，Section 1）。

论文的核心观察是 VE/SIMD 指令能一次处理多个数据元素，可能降低 CT rewriting 中重复 memory access 的成本；但 AVX-512 的实现细节是 proprietary，mask register 和 vector indices 是否会影响 timing/cache/word-level state 并不明确。因此，论文的贡献包括：系统测试 AVX-512 CT guarantees，发现 Constantine 的漏洞；设计新的 AVX-512-based CT rewriting；实现 VeCT 并在 microbenchmarks 和 real-world applications 上验证。真实应用中，gather/scatter-based approach 平均降低 46.0% overhead、最高 98.8%，packed load/store-based approach 平均降低 42.9%、最高 98.9%（来源：正文，Section 1；Table 1）。

## 2 Background and Motivation

### 2.1 Timing Side Channels

作者将 timing side channels 分为总体执行时间差异和 memory access behavior 差异，例如 cache usage、pipeline behavior、cache bank contention。OpenSSL sliding-window exponentiation 中 secret-dependent branch 会导致是否执行 `BN_mul` 的时间差；BearSSL AES 的 S-box lookup 会因 secret-dependent index 加载不同 cache line，从而泄露信息（来源：正文，Section 2.1）。

### 2.2 Vector Extensions

论文选择 Intel AVX-512 作为代表性 VE。AVX-512 支持 Vector Mask Register，可对 packed contiguous data 或 non-contiguous memory locations 执行 masked Packed Load/Store、Gather/Scatter。Figure 1 展示了 Gather、Scatter、Packed Load、Packed Store 的操作语义：array 在 memory 中，其他 operands 在 vector/general-purpose registers 中（来源：Figure 1）。

### 2.3 Constant-Time Code Rewriting

CT rewriting 的接口包括 `ct_select(taken,t,f)`、`ct_load(src,set,set_size)` 和 `ct_store(dst,value,set,set_size)`。CFL 用 `taken` predicate 执行并合并分支；DFL 将 secret-dependent memory access 替换为访问全部 differential set 的 CT load/store。`ct_store` 通常需要先 preemptive data load，再更新目标值，最后统一写回，这也是性能开销的重要来源（来源：正文，Section 2.3）。

### 2.4 Vector Extension-Based DFL

Constantine 已尝试用 AVX vectorization 和 striding strategy 加速 DFL，支持 Gather/Scatter 与 Packed Load/Store 两类实现。但作者指出两个问题：第一，masked AVX memory instructions 的 CT guarantee 未被充分研究，mask 可能改变实际访问地址；第二，Constantine 没有充分利用 AVX-512 的 masked store / parallelism，仍有大量冗余 memory operations。Listing 1-3 还展示了 CFL-then-DFL 可把两个分支中的 load 合并为一个 vectorized CT memory instruction（来源：正文，Section 2.4；Listings 1-3）。

## 3 Threat Model

VeCT 的目标是满足标准 CT security principles：control flow 不依赖 secret，memory addresses 不依赖 secret，并选择 Data Operand Independent Timing (DOIT) instructions。攻击者模型较强：可与 victim 并发执行 arbitrary code，甚至在同一 physical 或 logical core 上运行；攻击者知道 source code 或 binary，并试图利用 microarchitectural side channels 提取 secret（来源：正文，Section 3）。

作者考虑三类攻击：T1 Execution Timing-Based Attacks，直接测量 victim 程序或指令执行时间；T2 Cache-Level Attacks，在 cache-line granularity 观察是否访问特定 cache line，例如 Flush+Reload、Prime+Probe；T3 Word-Level Attacks，在 word granularity 利用 cache bank conflicts 或 false dependencies，例如 MemJam（来源：正文，Section 3）。

## 4 CT Guarantees for AVX-512 Memory Access

本节通过 statistical testing 研究 AVX-512 mask registers 和 vector indices 是否会影响 execution time、cache-level state、word-level state。核心结论是三条 safe-use rules：G1 Packed Load 即使 mask bits secret-dependent 也满足 CT；G2 Packed Store 只要 mask 至少有一位 set 即满足 CT；G3 Gather/Scatter 在 all-one mask 下，只要每个 cache line 被统一访问，就对 vector index 变化保持 CT（来源：正文，Section 4）。

### 4.1 Methodology

方法上，作者参考 dudect，使用 online Welch’s t-test 比较不同 mask 或 index 下的 timing distributions。每个 configuration 对每条指令测试 100,000 次；阈值设为 `t <= 10` 表示 constant-time，`t > 10` 表示潜在 violation，`t > 500` 标记高统计置信度。测试平台包括 Intel Core i9-11900 和 Xeon Gold 5215，正文主要展示 i9-11900，完整结果在 Appendix A（来源：正文，Section 4.1）。

### 4.2 Mask Register

Packed Load 在 execution time、cache flush time、word-level access time 三种 threat model 下，所有 t-statistics 均低于 10，说明 mask 中 1-bit 数量和位置都不会产生可观察 timing difference（来源：Figure 2）。Packed Store 则对 all-zero mask `0x0000` 表现出不同 execution/cache behavior，但所有 non-zero masks 在测试中保持 CT（来源：Figure 3；正文，Section 4.2）。Gather/Scatter 对 mask 更敏感，mask 的数量和位置变化都会破坏 CT，因此安全使用时应固定 all-one mask（来源：正文，Section 4.2；Appendix A）。

### 4.3 Vector Indices

作者在 all-one mask 下测试 Gather/Scatter 的 vector indices。单 cache-line setup 将 indices 限制在 0 到 15；multi-cache-line setup 使用跨 8 个连续 cache lines 的 indices，并在 Appendix A 的 Table 2 给出 11 组 index layout（来源：正文，Section 4.3；Table 2）。结果显示：只要访问的是同一组 cache lines，即使 cache line 内元素位置不同、每个 cache line 内访问次数不同、甚至重复访问同一位置，t-values 仍保持低；但若访问不同 cache line 集合，则出现 CT violation（来源：Figure 4；Figure 5）。

### 4.4 Case Study: CT Violation in Constantine

作者用 Constantine 的 `ct_store` 展示漏洞：原程序中 `if (c > 0) out[i] = v;` 被改写后，若 `taken=false`，指针为 `NULL`，masked scatter 产生 all-zero mask；若 `taken=true`，目标地址对应 mask bit 被置 1。这违反 G3。实验显示，`taken=true` 的 execution time 约为 `taken=false` 的 10.3×；cache flush time 还能显示是否访问了 array，以及大致访问 index 范围（来源：正文，Section 4.4；Figure 6）。

## 5 Design of VeCT

VeCT 的整体流程是：用 information flow analysis 检测 CT violations，先做 CFL，再识别可 vectorize 的 memory access region，随后对 single-element access 和 vectorized access 做 DFL，最终由 LLVM 生成 CT binary。Figure 7 展示了 end-to-end rewriting procedure（来源：Figure 7）。

### 5.1 CT Violation Detection and Linearization

VeCT 复用既有 CT violation detection 和 CFL 方法，但刻意选择 CFL-before-DFL。这样在 branch 两侧访问同一 array 的场景中，可先线性化控制流，再把多个 secret-dependent load 合并成一个 `vct_load`，从而减少 memory operations，同时保持语义和 CT guarantees（来源：正文，Section 5.1；Listings 1-3）。

### 5.2 Baseline: a Naive Adoption of AVX-512

作者定义 Constantine+ 作为修复 Constantine 漏洞后的 baseline：`ct_load` 使用 all-one mask 的 Packed Load 或 Gather，并覆盖所有 cache lines；`ct_store` 先执行 preemptive data loads，再更新 vector 中目标值，最后用 all-one mask 写回。该 baseline 安全性更强，但 store 的额外 load 代价很高（来源：正文，Section 5.2）。

### 5.3 VeCT Rewriting Strategy

VeCT 的优化来自三点：一是基于 G2/G3，通过 dummy element 保证每个 store 至少写一个安全位置，从而消除 preemptive data loads；二是基于 G1，Packed Load 可使用 secret-dependent mask，只取目标元素；三是多个 CT memory accesses 可合并为单个 vector instruction，利用 AVX-512 parallelism（来源：正文，Section 5.3）。

#### 5.3.1 Memory Layout

VeCT 对 protected memory regions 做 layout transformation：按 cache line size 对齐，并在每个 64-byte cache line 开头保留一个 dummy element，其余元素顺移。该 dummy slot 是保证 Packed Store non-zero mask 和 Scatter 每个 cache line 都被写入的 fallback target。该转换覆盖 global memory、heap 和 stack（来源：Figure 8；正文，Section 5.3.1）。

#### 5.3.2 Constant-Time Load

`ct_load` 有 Packed Load 和 Gather 两种实现。Packed Load 可使用 mixed/secret-dependent masks，只激活目标元素，减少后续 mask selection 和 reduction。Gather 版本固定 all-one mask，并让每个 vector index 顺序对应相邻 cache line；目标值再通过 mask selection 和 reduction 提取（来源：正文，Section 5.3.2）。

#### 5.3.3 Constant-Time Store

Packed Store-based `ct_store` 会在目标 cache line 中同时激活 dummy bit 和 target bit；没有目标时只写 dummy bit，因此满足 G2 且避免 preemptive load。Figure 9 中示例用 mask `0x0005` 写目标和 dummy，后续 cache lines 用 `0x0001` 只写 dummy（来源：Figure 9）。Scatter-based `ct_store` 固定 all-one mask，并把每个 cache line 的 index 设置为目标元素或 dummy element，避免 Constantine+ 的 gather-preload 步骤（来源：Figure 10）。

### 5.4 Vectorized Constant-time Load and Store

VeCT 新增 `vct_load(src_list,set,set_size)` 和 `vct_store(dst_list,value_list,set,set_size)`。动机来自 AES S-box 等场景：多个独立 lookup 若分别 rewritten，会反复遍历同一 table；vectorized CT access 可一次处理多个 secret-dependent addresses（来源：正文，Section 5.4）。

#### 5.4.1 Vectorization Identification

VeCT 用简单扫描过程识别连续需要 DFL 的 load 或 store；遇到可能破坏 correctness 的 function jumps 或 interleaved load/store 时停止。收集到的 batch 再按 vector width 分成 mini-batches，并重写为 `vct_load` 或 `vct_store`（来源：正文，Section 5.4.1）。

#### 5.4.2 Packed Load- and Store-based

Packed Load-based `vct_load` 的难点是 target addresses 可动态、乱序地落在同一 cache line 内。VeCT 每轮读取一个 cache line，然后构造 permutation index vector，用 AVX-512 masked permutation 把目标值放到最终输出 slot；Figure 11 展示了 `vct_load([2,15,0], A, 680)` 的过程（来源：Figure 11）。Packed Store-based `vct_store` 反向构造 reverse mapping，把 `value_list` permute 到当前 cache line 对应位置，并用包含 target bits 和 dummy bit 的 mask 执行 store；Figure 12 展示了 `vct_store([2,15,0], [5,7,9], A, 680)`（来源：Figure 12）。

#### 5.4.3 Gather- and Scatter-based

Gather/Scatter-based vectorized access 固定每轮访问 `W = N - |src/dst_list| + 1` 个连续 cache lines，其中 `N` 是 gather/scatter 一次可处理的元素数。这样即使多个目标都落在同一 cache line，也能保持每轮固定 memory footprint（来源：正文，Section 5.4.3）。Gather-based `vct_load` 将真实 target indices 放入 vector，其余 slots 填 dummy indices；Scatter-based `vct_store` 将真实 values 放前面，其余填 benign placeholder，并把 indices 指向 target 或 dummy locations（来源：Figure 13；Figure 14）。

## 6 Implementation and Evaluation

VeCT 基于 LLVM 9.0 和 Constantine 实现，复用 Constantine 的 information flow analysis 和 CFL，并新增优化的 `ct_load/store` 与 `vct_load/store`。实验机器为 Intel Core i9-11900、32 GB DRAM、Ubuntu 24.04；每个 transformed function warm up 后执行 10,000 次，报告 10 次运行的 median。指标是相对 original insecure code 的 execution time overhead，VeCT 的表格结果则报告相比 Constantine+ 的 overhead reduction（来源：正文，Section 6；Table 1）。

### 6.1 Microbenchmark

Microbenchmark 执行同一 array 内多个连续随机读/写。作者测试 array size 从 10 到 10,000，int32 access count 为 12，int64 access count 为 6。array size 增大时，所有 DFL strategy overhead 都上升，因为 memory traffic 增多（来源：Figure 15）。相比 Constantine+，Vector 在 store 上降低 22.6% 到 80.4% overhead，在 load 上降低 13.9% 到 81.7%；Single 的 `ct_store` 和 `ct_load` 最高分别降低 71.3% 和 32.7%（来源：正文，Section 6.1；Figure 15）。

Access count 实验中，int32 从 2 到 15，int64 从 2 到 7。Gather-based Vector 的收益先升后降，因为 access count 增大时每条 gather 为保持 CT 只能覆盖更少 cache lines，导致指令数增加；Packed Load 的收益随 access count 增大更明显，因为每轮仍稳定处理一个 cache line（来源：Figure 16）。安全验证中，作者对 access count=2、array size=100 的 generated code 做 t-test，所有 setups 的 t-values 均低于 10，说明生成代码保持 CT（来源：正文，Section 6.1）。

### 6.2 Real-World Applications

真实应用评估复用 Constantine 和 BIA 的 benchmarks，覆盖 BearSSL、CHRONOS、APP-CR、RACCOON、LIBGCRYPT、S-CP、PYCRYPTO 等需要 DFL 的程序；对 read-only benchmarks，作者省略 memory layout modification 作为优化。密码库中测量 key generation 和 encryption time，Ghostrider 类程序测 core operations（来源：正文，Section 6.2）。

总体结果显示，Constantine+ 的 gather/scatter-based 几何平均 overhead 为 22.6×，packed load/store-based 为 16.6×；VeCT gather/scatter-based Single 和 Vector 分别降低 17.6% 与 46.0%，packed load/store-based Single 和 Vector 分别降低 21.5% 与 42.9%（来源：Table 1）。CHRONOS `aes` 上，gather/scatter-based Vector 降低 98.8%，packed load/store-based Vector 降低 98.9%；PYCRYPTO `blowfish` 上分别降低 95.2% 和 94.7%（来源：Table 1）。但并非所有程序都受益，例如 `heappop` 的 Vector 出现 overhead 增加，packed load/store-based Vector 为 64.2% ↑（来源：Table 1）。作者认为 VeCT 对 write-intensive programs 和具有高 memory-access vectorization potential 的密码算法最有效（来源：正文，Section 6.2）。

## 7 Related Work

相关工作分三类。第一类是 CT Programming Analysis，例如检测 CT violations 的分析工具，以及研究 compiler optimizations 是否破坏 CT implementations 的工作。第二类是 CT Programming Rewriter，包括 SC-Eliminator、Lif、differential set analysis、partial CFL 和 Constantine；其中 Constantine 是本文最直接的 baseline。第三类是 AVX-related attacks，例如 AVX-TSCHA 和 Downfall；与这些攻击不同，VeCT 研究如何把 AVX-512 作为 timing-channel mitigation，同时也揭示了不当使用 AVX-512 会在 CT rewriter 中引入漏洞（来源：正文，Section 7）。

## 8 Conclusion and Future Work

论文总结，VeCT 是利用 vector extensions 提升性能的 CT code rewriter。它基于 AVX-512 CT guarantee 分析设计 rewriting strategy，相比 state-of-the-art rewriter 最高降低 98.9% overhead，同时保持 CT guarantees，并揭示了 prior rewriter 的新漏洞（来源：正文，Section 8；Table 1）。

未来工作包括扩展到 ARM SVE 和 RISC-V “V”等其他 vector extensions，并复用 t-test framework 分析不同硬件平台的 CT guarantees；若新平台 guarantees 类似 Intel，VeCT 可直接复用，若依赖更多或更少，则相应退回保守 all-one mask 策略或采用更激进优化。作者还计划引入 alias analysis、specialized function call handling、loop unrolling、instruction graph transformations 等技术，以识别更复杂的 vectorization opportunities（来源：正文，Section 8）。

## Ethical Considerations

作者说明实验均在自有硬件的隔离实验环境中完成，没有影响外部系统、公共数据或用户服务。Constantine 漏洞按 responsible disclosure 报告给开发者，开发者已确认并修复；作者建议使用 Constantine 的开发者和 vendors 更新到最新版本或使用 VeCT（来源：Ethical Considerations）。

## Open Science

作者公开了 VeCT 工具源码和实验 benchmarks，以支持 reproducibility 和 fair comparison。论文给出的公开位置包括 Zenodo DOI 和 GitHub 仓库 `qisheng-jiang/VeCT`（来源：Open Science）。