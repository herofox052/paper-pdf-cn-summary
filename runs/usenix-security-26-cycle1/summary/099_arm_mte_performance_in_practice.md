## 总体概括

这篇文章的大致领域是硬件辅助 memory safety 与 ARM Memory Tagging Extension (MTE) 的真实硬件性能评估。它要解决的问题是：MTE 被设计为可在生产环境中启用的低开销安全机制，但此前缺少跨真实 microarchitecture、跨 MTE mode 和跨实际 workload 的系统性性能证据。

研究动机是安全机制能否落地高度依赖性能成本。作者评估 Google Pixel 8/9 的 ARM reference-like cores，包括 Little (A5x)、Big (A7x)、Performance (Cortex-X)，AmpereOne server CPU，以及 Apple M5 的初步结果，覆盖 SPEC CPU、RocksDB、Nginx、PostgreSQL、Memcached，以及 TOCTOU protection、memory tracing、sandboxing、CFI 等扩展用途。

核心结论是：MTE 的平均开销常常较低，但存在严重 performance cliffs。SPEC CPU 2006 上 Pixel Performance core 的 MTE SYNC 最坏达到 6.64× slowdown，Pixel Big core 的 MTE ASYNC/SYNC 在部分 benchmark 上可达约 1.82×，AmpereOne SYNC 在 456.hmmer 上达到 1.43×；server workloads 通常低于 1.18×，但 Memcached 初始可达 1.40×，后被归因于 Linux kernel MTE support 问题而非硬件限制（来源：Figure 2、Figure 3、Figure 4）。作者进一步指出这些问题主要来自 store serialization、tag-check structural hazard、store-to-load forwarding 与 large allocation tagging cost，而非 MTE 概念本身的根本缺陷。

## 1. Introduction

论文首先说明 memory safety vulnerabilities 仍是 systems security 的核心问题，而 ARM MTE 的吸引力在于可在不修改应用、只需较小 allocator/OS 改动的情况下，概率性检测 temporal 与 spatial memory-safety bugs。MTE 的实际成本取决于硬件中 SYNC、ASYNC、ASYMM mode 的实现，因此必须在真实 silicon 上测量。

作者的贡献包括：第一，评估 MTE 在 probabilistic memory safety 中的开销；第二，用 microbenchmark 和 performance analysis 解释不同 microarchitecture 的性能悬崖；第三，评估 MTE 在 memory tracing、TOCTOU prevention、sandboxing、CFI 中的扩展用途；第四，指出若干 prior work 因 analog 或实验 bug 对 MTE 性能判断不准确。

关键发现包括：Pixel Performance core 在 SPEC CPU 2006 的 MTE SYNC 下最高 6.64× slowdown；Pixel Big core 在 MTE ASYNC/SYNC 下部分 benchmark 可超过 1.82×；AmpereOne 多数开销为个位数百分比但最高 1.43×；server benchmark 多数低于 1.18×，但部分 Memcached workload 初始达到 1.40×（来源：正文，Section 1；Figure 2；Figure 3）。

## 2. Why MTE?

这一节解释为什么 MTE 尽管是概率性机制，仍具有实际安全价值。MTE 使用 4-bit tag，把每个 allocation 分入 16 个 congruence classes；allocator 为 allocation 分配随机 tag，并返回 top bits 含匹配 tag 的 pointer。如果 pointer 访问 tag 不匹配的对象，错误有 15/16 概率被捕获（来源：正文，Section 2）。

作者强调 MTE 并不提供 sound memory safety，也可能受 tag leakage、side channel、pointer forging、intra-object bug 等限制影响。但它能让大量 exploit 变得不可靠、可检测，尤其对高价值 zero-click exploit 和 server-side bug detection 有现实防御意义。

### 2.1 How MTE Works

MTE 是 tagged memory 的一种形式，为每个 16-byte granule 维护 4-bit tag。读取或写入 tagged memory 时，virtual address bits[56:59] 中的 tag 必须与 memory tag 匹配；不匹配时，SYNC mode 产生 precise fault，ASYNC mode 产生 deferred fault（来源：Figure 1）。

SYNC mode 提供 precise enforcement 和 precise reporting，适合诊断 faulting instruction，但会给每条 memory instruction 增加 load-tag、check-tag、load-value 的顺序约束，因此实现难度较高。ASYNC mode 放松 tag check 与 load/store 的依赖，只保证 mismatch flag 后续可由 OS 检查，性能潜力更好但 crash triage 更困难。ASYMM mode 对 load 使用 SYNC、对 store 使用 ASYNC，但由于 memory corruption 通常由 store 造成，安全性折中并不理想（来源：正文，Section 2.1）。

## 3. Contrasting MTE implementations

本节比较不同 MTE implementation，因为 ARM ISA 规定接口但允许实现者自行决定 tag storage、cache integration、memory access pipeline 等细节。论文主要分析 Google Pixel、AmpereOne，并简要评估 Apple M5。

### 3.1 Google Pixel MTE implementation

Pixel 8/9 分别基于 Tensor G3/G4，包含 Little (A5x)、Big (A7x)、Performance (Cortex-X) 三类 core，支持 SYNC、ASYNC、ASYMM。作者认为这些 core 很可能使用 ARM reference implementation，因此结果可能泛化到类似 Cortex-X/A7x/A5x 设备（来源：正文，Section 3.1）。

ARM reference design 需要为每 16 bytes physical memory 存储 4-bit tag，因此约 3% physical memory 被预留为 tag storage。cache line fetch 会同时取回 data 和 tag；64-byte cache line 还需 2 bytes tag。如果 cache miss，CPU 对 data 和 tag 执行两个独立 memory read，启用 MTE 时可能增加 memory bandwidth 消耗（来源：正文，Section 3.1）。

### 3.2 Ampere’s MTE implementation

AmpereOne 是 server-class ARM-compatible CPU，最高可包含 192 个 Ampere-1a cores，但只支持 MTE SYNC。与 ARM reference design 不同，Ampere 将 tag co-located 到 data storage hierarchy 中，使用通常用于 ECC bits 的位置保存 tag，这避免了服务器场景中预留约 3% physical memory 的部署成本（来源：正文，Section 3.2）。

Ampere cache line 从 64 bytes 扩展到 66 bytes，额外 2 bytes 保存 tag。cache miss 时可以一次 memory query 同时取回 data 和 tag，因此不像 ARM reference implementation 那样因 tag fetch 产生额外 memory transaction；但 store pipeline 仍需处理 tag check 对 store 执行路径的影响（来源：正文，Section 3.2）。

### 3.3 Apple’s MTE implementation

Apple 在 M5 与 A19 中以 Memory Integrity Enforcement (MIE) 名称加入 MTE-like support。论文只对 MacBook Pro M5 的 performance core 做初步性能分析，不展开 microarchitecture 细节；Apple M5 与 Ampere 类似只评估 SYNC mode（来源：正文，Section 3.3）。

## 4. MTE for Probabilistic Memory Safety

本节是论文核心实验部分，评估 MTE 用作 probabilistic heap memory safety 时在 SPEC 与 server workloads 中的性能，并用 microbenchmark 定位异常开销来源。

### 4.1 Experimental setup

实验设备包括 Pixel 8 (Tensor-G3/12GB)、Pixel 9 Pro (Tensor-G4/16GB)、AmpereOne (A192-32X/512GB)、MacBook Pro M5 (M5/32GB)。OS 分别为 Android 14、Android 15、Fedora 42/Linux kernel 6.14、MacOS Tahoe 26.2。除 Apple M5 外，各 benchmark 使用相同 binary，Clang 18 编译并静态链接 glibc-2.36；Pixel 上通过 glibc.mem.tagging 启用 heap MTE，Apple 使用 modified Mimalloc tag every allocation（来源：正文，Section 4.1）。

Pixel 8/9 benchmark pin 到指定 core，并固定到最大允许频率的 80%；AmpereOne 固定到 2.6GHz；Apple M5 不支持 core/frequency pinning。Pixel 评估 SYNC、ASYNC、ASYMM，AmpereOne 与 Apple M5 只评估 SYNC（来源：正文，Section 4.1）。

### 4.2 Probabilistic memory safety on SPEC CPU

SPEC CPU 2006 INT 结果显示不同 core 和 workload 的开销差异很大。Pixel Little core 最稳定，最大 slowdown 约 20%；Pixel Performance core 的 MTE SYNC 在 456.hmmer 达到 6.64×，在 464.h264ref 达到 2.37×；Pixel Big core 的 MTE ASYNC 在 403.gcc 达到 1.82×，在 471.omnetpp 与 483.xalancbmk 达到 1.54×（来源：Figure 2）。

几何平均开销方面，Pixel 8 Performance core 的 ASYNC/SYNC/ASYMM 分别为 1.08×/1.56×/1.10×；Pixel 8 Big core 为 1.18×/1.23×/1.17×；Pixel 8 Little core 为 1.08×/1.14×/1.08×；AmpereOne SPEC CPU 2006 SYNC 为 1.10×（来源：Figure 2）。

SPEC CPU 2017 single-core refspeed 在 AmpereOne 与 Apple M5 上总体较低，geomean 分别为 1.03× 与 1.02×。但 502.gcc_r 的 input 5 在 multicore setting 中仍有明显异常，AmpereOne 为 1.25×，Apple M5 为 1.29×，作者将其归因于 large allocation tagging cost（来源：Figure 2；正文，Section 4.2）。

### 4.3 Server Workloads

作者在 AmpereOne 上测试 RocksDB 1.7.0、Nginx 3.0.1、PostgreSQL 1.15.0、Memcached 1.2.0，并基于 Phoronix pts/server benchmark suite 10.8.4.5。为确保所有 heap data 被 tagged，作者用 strace 找出直接 mmap 或替代 allocator 的情况，并修改 source 加入 PROT_MTE；server benchmark figure 的 error bars 表示 95% confidence interval（来源：正文，Section 4.3）。

初始实验中 RocksDB、Nginx、PostgreSQL 的 MTE overhead 类似 SPEC，通常低于 1.18×，部分可忽略；Memcached 在多 core 且 get-heavy workload 下出现最高 1.40× slowdown（来源：Figure 3；正文，Section 4.3）。

作者发现 Memcached regression 来自 Linux kernel MTE support，而非 AmpereOne 硬件。kernel 将所有 kernel address space 标为 taggable 以保留 user page tag metadata，但错误地假设关闭 tag check fault 也会关闭 tag check overhead；Pixel 会完全禁用 tag checks，而 AmpereOne 只 suppress faults，仍对 untagged kernel memory 产生 tag check overhead（来源：正文，Section 4.3）。

作者开发 kernel fix 后，Memcached 最坏 overhead 从接近 1.40× 降到 1.05× 以下，其他 server app overhead 也低于 1.13×。在 remote load generator 的 multi-server setup 中，Memcached 和 Nginx 启用/禁用 MTE 无统计显著性能差异（来源：Figure 4；正文，Section 4.3）。

### 4.4 µ-architectural causes of MTE slowdowns

这一节用 microbenchmark 分析 Pixel Performance core、Pixel Big core、AmpereOne 上的 worst-case slowdown，目标是区分 MTE 的根本成本与当前 implementation 的可修复瓶颈。

#### 4.4.1 MTE SYNC slowdown in Pixel’s Perf. Core

Pixel 8/9 Performance core 在 456.hmmer 与 464.h264ref 上出现最高开销。作者检查 assembly 后发现二者都有包含 store operation 的 tight loop，并构造 store-heavy microbenchmark；该 microbenchmark 出现 7.4× slowdown，接近 456.hmmer 的 6.64×（来源：Figure 2；正文，Section 4.4.1）。

作者将原因归因于 Performance core optimization guide 中的实现选择：MTE SYNC 下 speculative stores 被禁用。两个连续 tagged memory stores 中，第二个 store 必须等待第一个 store 的 tag check 完成，相当于每个 store 充当 memory barrier。插入 DMB ST 后，禁用 MTE 的 microbenchmark 也 slowdown 6.2×，且启用 MTE 后不再额外变慢，从而验证了该解释（来源：正文，Section 4.4.1）。

#### 4.4.2 MTE SYNC slowdown in the Ampere core

AmpereOne 总体开销较低，但 456.hmmer 仍有 1.43× overhead。perf 显示启用 MTE 后 ld_from_st_fwd 明显下降，说明与 store-to-load forwarding 相关。作者在 BIOS 中关闭 store-to-load forwarding 后重新运行 CPU 2006，456.hmmer 的 MTE overhead 降到 1% 以下，suite geomean 从 1.10× 降到 1.05×（来源：Figure 2；正文，Section 4.4.2；Figure 9）。

作者还在 PolyBench/C 的 jacobi-2d 中观察到 MTE overhead 8.8×，同样伴随 ld_from_st_fwd 下降，并可通过关闭 store-to-load forwarding 缓解。Ampere 确认 AmpereOne 存在 MTE tag 与 store-to-load forwarding 交互导致的性能问题，并称下一代实现已修复（来源：正文，Section 4.4.2）。

#### 4.4.3 MTE-ASYNC/SYNC slowdown in Pixel’s Big Core

Pixel Big core 上 403.gcc、471.omnetpp、483.xalancbmk 在 ASYNC 与 SYNC 下都明显变慢，尤其 403.gcc ASYNC 为 1.82×。perf 显示主要来自 increased back-end stalls，进一步分析表明与 random 和 sequential memory access 混合模式有关（来源：Figure 2；正文，Section 4.4.3）。

作者构造 parameterized microbenchmark：linked list 有 L 个 node，每个 node 指向 size A 的 byte array，遍历 linked list 时以 stride S 访问 array。该设计可控制 random pointer dereference 与 strided sequential access 的比例，并压力测试 in-flight memory operations、cache miss、prefetcher、tag-check structures（来源：正文，Section 4.4.3；Appendix A）。

结果显示，当 A × L ≥ 8MiB，即接近 Pixel last-level cache size 时，MTE ASYNC overhead 开始明显；最大 overhead 对 stride S 敏感，S=4 时约 1.5×，S=128 时约 3.8×（来源：Figure 5；正文，Section 4.4.3）。作者解释为 concurrent MTE tag-checking 与 memory access hardware 存在 structural hazard，tag check 与 memory access 的 in-flight tracking structure 被填满后导致 stalls。Performance core 的 ASYNC 没有类似严重开销，说明这不是 MTE 的根本限制（来源：正文，Section 4.4.3）。

#### 4.4.4 Tagging cost on AmpereOne and Apple M5

502.gcc_r 在 AmpereOne 与 Apple M5 上的异常开销被归因于 large memory regions 的 tag assignment cost，例如 stg 指令。作者修改 allocator，只对小于 32KiB 的 allocation 打 tag，大 allocation 则类似 production allocator 依赖 guard pages（来源：正文，Section 4.4.4）。

这种 selective tagging 对多数 SPEC workload 的 geomean 只改善 0-2%，但对特定 benchmark 有明显帮助：SPEC 2006 的 403.gcc 在 AmpereOne 上从 1.23× 降到 1.15×，在 Pixel 8 Little core 从 1.26× 降到 1.15×；SPEC 2017 的 502.gcc_r input 5 在 AmpereOne 从 1.25× 降到 1.17×，Apple M5 从 1.29× 降到 1.08×（来源：正文，Section 4.4.4）。

## 5. Additional Applications of MTE

本节评估 MTE 在 memory safety 之外的用途。结论是：TOCTOU protection 与 memory tracing 有明确收益；sandboxing 和 CFI 则结果混合或缺乏明显优势。

### 5.1 Positive Results: BufLock & Mem. Tracing

作者认为 MTE 可作为 copying 的快速替代，用于防止 TOCTOU；也可作为比 page permissions 更快、比 hardware watchpoints 更可扩展的 memory tracing 机制。

#### 5.1.1 TOCTOU protections via revocation (BufLock)

作者以 Firefox 的 sandboxed XML parser 为例。Firefox 为避免 compromised XML parser 修改已解析数据，传统做法是把 sandbox output copy 出 sandbox memory，但 Mozilla 工程师报告 copying 会带来约 10% slowdown（来源：正文，Section 5.1.1）。

BufLock 的思路是用 MTE tag 将 parser 产生的数据结构“lock”起来，使 untrusted sandboxed parser 无法用普通 untagged pointers 继续访问这些数据，从而以 revocation 替代 copying。SFI/WebAssembly 编译器天然保证 sandboxed code dereference 的 pointer tag bits 为零，并禁止 stg 等可改变 memory tag 的指令（来源：正文，Section 5.1.1）。

实验中作者使用 Firefox XML parser benchmark：解析来自 Google Docs 的 large SVG image，垂直 tile 10 次，忽略 10 次 run 后报告 100 次 render 的 median。Figure 6 比较 insecure、data copies、BufLock 三种构建。Data copy overhead 在各平台约 1.037× 到 1.415×；BufLock 在 AmpereOne、Pixel Big/Little core 上降低开销，例如 Pixel8 Big 从 copy 的 1.118× 降到 1.031×，AmpereOne 从 1.097× 降到 1.051×；但 Pixel Performance core 因 Section 4.4.1 的 store serialization 问题，BufLock 反而变差，例如 Pixel8 Performance 为 1.415×（来源：Figure 6）。

#### 5.1.2 Memory Tracing

作者开发三种 tracer/baseline：MTE-tracer 用 MTE tag 目标数据结构，访问时触发 MTE tag mismatch 并执行 log-step-and-resume；MTE-kernel-tracer 通过 kernel module 减少 user-kernel context switch；Page-tracer 用 page permissions；另以 DynamoRIO 动态插桩为 baseline（来源：正文，Section 5.1.2）。

实验在 OpenSSL-speed 的 RSA sign 与 RSA verify 上追踪 variable-sized input buffer，buffer size 从 64 bytes 到 1024 bytes。为避免 SIGALRM 与 DynamoRIO 问题，作者改成固定 iteration：RSA Signing 1000 次、RSA Verification 10000 次，并加入 10 次 warm-up（来源：正文，Section 5.1.2）。

Pixel 8 Performance core 上，小 buffer 情况下 Page-tracer 的 RSA sign 与 RSA verify slowdown 分别为 2.9× 和 22.5×；MTE-tracer 分别为 1.7× 和 11×；MTE-kernel-tracer 进一步降到 1.7× 和 8×。总体上 MTE-based tracer 比 DynamoRIO 快几个数量级，并比 Page-tracer 快约 2-3×，buffer 变大时差距缩小（来源：Figure 7；正文，Section 5.1.2）。

### 5.2 Mixed Results: Sandboxing, CFI

作者评估 MTE 是否能优化 sandbox enforcement 与 control-flow integrity。总体结论是：MTE 不适合作为 sandboxing 的普遍替代，因为 overhead 高且变化大；CFI 方面也没有明显性能收益，但可能为 JIT compiler 场景提供额外设计选项（来源：正文，Section 5.2）。

#### 5.2.1 Enforcing/Optimizing Sandboxing schemes

作者实现 ColorGuard-MTE，用 wasm2c 编译器为每个 sandbox 分配单一 MTE color/tag，并把 per-sandbox tag 存入 sandbox memory address，用 tag check 限制 sandbox 访问指定 memory。评估使用 PolyBench/C，每个程序运行 10 次，报告 median，并用 normalized min/max 作为 error bars（来源：正文，Section 5.2.1）。

结果显示 Pixel Little、Pixel Big、Ampere 在许多 workload 上有竞争力，但 worst-case overhead 较高：Pixel Little 1.31×、Pixel Big 1.26×、Pixel Performance 3.65×、Ampere 5.6×。这高于现代 ARM SFI tools 通常期待的 single-digit overhead，原因与 Section 4.4 的 tag-check bottleneck 有关，并因 Wasm 会将 stack arrays 移到 heap 而加剧（来源：正文，Section 5.2.1）。

作者结论是，MTE runtime overhead 使其难以替代 ColorGuard 通常使用的 page-level tagging mechanism；但由于当前 ARM 硬件尚未提供 page-level tagging，如 POE，ColorGuard-MTE 在某些场景仍可能是可接受选项（来源：正文，Section 5.2.1）。

#### 5.2.2 Enforcing/Optimizing Control-Flow Integrity

作者评估两类 CFI 用途：一是用 MTE tag check 消除 software-CFI runtime check；二是 tag code pointers 以保护 pointer integrity。总体发现是当前 MTE hardware 相比现有 software/hardware CFI approach 没有明显收益（来源：正文，Section 5.2.2）。

Backward-edge CFI 方面，作者实现 MTE-protected shadow stack 和 tag return address 两种方案。MTE isolate shadow stack 的 overhead 很低，在所有 core 上约 1.023× 到 1.028×，但与 PACStack 等已有方案相当；tag return address 在 Pixel Big 和 Performance core 上过于昂贵，分别达到 1.164× 与 1.335×，主要因为频繁 retagging（来源：正文，Section 5.2.2）。

Forward-edge CFI 方面，作者尝试用 MTE tag checks 替代 vtable/indirect jump table 上的软件检查，也考虑用 tagging 替代 landing-pad instruction。结果是 MTE 的性能惩罚抵消了软件检查减少带来的收益，整体性能相近；但在 JIT environments 中，tagging-based CFI 可能因避免 out-of-band landing pads 而有一定价值（来源：正文，Section 5.2.2）。

## 6. Analyzing prior work on MTE performance

本节指出 prior work 对 MTE 性能的部分判断不可靠，原因包括使用不准确的 performance analog、实现 bug，以及未完整计算全进程 MTE overhead。

### 6.1 Accuracy of MTE performance analogs

作者评估 HAKC 与 SFITag 两种用于模拟 MTE ASYNC cost 的 analog。HAKC 用普通 memory store 模拟 stg 等 tagging instruction，并假设 tag checks 没有额外成本；SFITag 也用 store 模拟 stg，但还在每个 memory operation 后插入 dummy load，以模拟 tag fetch 带来的 memory bandwidth（来源：正文，Section 6.1）。

在 SPEC CPU 2006 上与真实 Pixel 8 MTE hardware 对比后，作者发现两种 analog 都不能准确预测真实 overhead 或哪个 benchmark 会变慢。HAKC 几乎预测所有 workload 接近零开销；SFITag 会在真实 overhead 可忽略时预测任意高开销，例如在 Pixel 8 Big core 的 456.hmmer MTE ASYNC 上预测超过 3.5× runtime，而真实硬件开销可忽略（来源：正文，Section 6.1；Figure 8）。

### 6.2 Leveraging MTE for fast isolation

作者复查一项用 MTE SYNC 加速 WebAssembly sandboxing 的 prior work。该工作报告 Wasm speedup 为 1.037×、1.051×、1.339×，但作者自己的测量看到最高 3.65× slowdown。作者检查其 artifact 后发现两个 bug：其 Wasmtime fork 只给 startup 时分配的 memory 加 PROT_MTE，未给后续 pages 加；部分 static data 是 copy-on-write file-backed mapping，而 file-backed mapping 不支持 PROT_MTE（来源：正文，Section 6.2）。

结果是大量 sandboxed application memory 实际没有 enforce MTE checks。例如 PolyBench/C cholesky benchmark 中只有 16/784 pages 正确带 PROT_MTE，因此 prior work 的性能看起来更好（来源：正文，Section 6.2）。

作者还指出，一些完全依赖 MTE tags enforce isolation 的 sandbox scheme 必须把进程内所有 pages 都映射为 PROT_MTE，因此 overhead 应计入整个 application，而不只是 sandboxed library。ColorGuard 例外，因为它将细粒度 MTE isolation 叠加在 coarse-grained SFI isolation 上，只需 sandbox memory 启用 PROT_MTE（来源：正文，Section 6.2）。

### 6.3 Improving performance by reusing tags

作者测试 prior work 提出的 tag reuse 是否能解释 Pixel Big core 上的 MTE ASYNC overhead。他们重复 Figure 2 中的 gcc benchmark，但使用 modified allocator 在 program initialization 时只对 benchmark 使用的 memory pages tag 一次。结果这只能解释 1.82× overhead 中的 1.14×，说明 re-tagging 虽有帮助，但不是 403.gcc 等 extreme slowdown 的主因（来源：正文，Section 6.3；Figure 2）。

## 7. An MTE Wishlist

作者提出未来 MTE standard 和 implementation 的改进方向。第一，MTE ASYNC 应提供更 precise reporting，例如保存 faulting instruction 的 PC，或在 tag mismatch 时更早触发 interrupt，而不是等到 next system call，这会显著改善 crash diagnosis（来源：正文，Section 7）。

第二，MTE 可加入更低成本的 tag mismatch logging。当前 SYNC 每次 mismatch 都 trap，包含 interrupt handler 与 pipeline flush，代价很高；如果能像 Intel PT 一样把 precise PC 和 operands 写入 buffer，将显著加速 memory tracing，并可能与 ASYNC 兼容（来源：正文，Section 7）。

第三，BufLock 在 re-entrant 单线程场景有效，但多线程程序中需要 DMB fences 保证 tag update synchronization，可能抵消相对 copying 的性能收益。因此作者建议 MTE 标准加入 synchronized tag update 的专用指令，让硬件提供更高效实现（来源：正文，Section 7）。

## 8. Conclusion

论文结论是，理解真实硬件上的 MTE 性能对未来硬件实现和软件采用都很关键。当前 MTE implementation 确实存在多种性能陷阱，包括 Pixel Performance core 的 store serialization、Pixel Big core 的 tag-check structural hazard、AmpereOne 的 store-to-load forwarding issue、Linux kernel policy 导致的 unnecessary tag checks，以及 large allocation tagging cost。

但作者强调这些结果不应被解读为反对 MTE。相反，许多问题是可修复 implementation pitfall；Ampere 已确认其 store-to-load forwarding 相关问题在下一代 silicon 中修复。MTE 同时也为 software systems 提供新优化机会，尤其是 memory tracing 和特定 TOCTOU prevention 场景（来源：正文，Section 8；Section 4.4.2；Figure 6；Figure 7）。

## Ethical Considerations

作者说明研究目标是理解并改进 ARM MTE 这一安全特性的性能，实验均在本地系统上进行，不涉及个人数据或 human subjects。实验对象包括 commercially available 的 Google Pixel 8/9 与 AmpereOne。研究没有寻找或披露 security bug；性能发现已报告给 Ampere 和 Google，双方均知悉并认可公开发表（来源：正文，Ethical Considerations）。

作者也讨论潜在负面影响：性能结果可能被硬件或软件厂商误读，导致延迟部署 MTE；也可能让厂商低估自身 workload 的 overhead。因此论文强调需要基于真实 workload 测量，而不是简单泛化 worst-case 或 best-case（来源：正文，Ethical Considerations）。

## Open Science

作者发布了 tools、source code、build scripts、benchmark scripts 与 results，artifact 位于 GitHub repository `UT-Security/mte-root` 与 Zenodo DOI `10.5281/zenodo.17953065`。artifact 包括 SPEC benchmark scripts、BufLock/MemTrace/server benchmark 数据、MTE ASYNC microbenchmark、ColorGuard-MTE implementation、PolyBench/C benchmark 等内容（来源：正文，Open Science）。

## Appendix

### Appendix A. Detailed algorithm for identifying structural hazards

Appendix A 给出 Section 4.4.3 中用于识别 Pixel Big core structural hazard 的 microbenchmark algorithm。其核心是构造 linked list，每个 node 分配大小为 A 的 array，然后遍历 linked list 并以 stride S 累加元素，用 L、A、S 控制 random access、sequential access、cache miss 与 tag-check pressure（来源：Appendix A；Figure 5）。

### Appendix B. Server benchmark setup

Appendix B 补充 server benchmark setup。Nginx 测 static file serving 并改变 incoming connections；RocksDB 测 7 种 database access patterns；PostgreSQL 用 pgbench 测不同 database size、clients、worker threads、read-only/read-write workload，最大连接数 6000，shared memory buffer 为 8GB；Memcached 用 Memtier workload，改变 Memcached threads、Memtier threads、set/get ratio，最大连接数 4096。server benchmark 重复 4 组 core 数量：8、32、64、96 cores；每个 benchmark 至少 3 次，直到稳定，最多 15 次（来源：Appendix B）。

### Appendix C/D/E

Appendix C 包含额外 microbenchmarks，正文说明其完整内容在 extended paper。Appendix D 提供 MTE-based CFI implementation 细节。Appendix E 提供额外 figures，包括 Pixel 9 的 SPEC 结果、analog 与真实 MTE 对比、关闭 AmpereOne store-to-load forwarding 后的 SPEC 结果、额外 server benchmark 和其他 core 的 tracing 数据等（来源：正文，Appendix C/D/E；Figure 8；Figure 9）。