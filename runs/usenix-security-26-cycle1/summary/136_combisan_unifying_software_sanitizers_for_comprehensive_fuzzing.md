## 总体概括

这篇文章的大致领域是 C/C++ 软件安全测试、software sanitizers 与 coverage-guided fuzzing。它要解决的问题是：主流 sanitizers，尤其是 AddressSanitizer (ASan)、MemorySanitizer (MSan) 和 UndefinedBehaviorSanitizer (UBSan)，在实际 fuzzing 中互操作性差，常需要分开运行，导致 CPU 时间浪费、测试路径不一致，并且一个 sanitizer 的早停可能遮蔽另一个 sanitizer 能发现的 bug。

研究动机是当前 OSS-Fuzz 等生产级 fuzzing 框架依赖 ASan/MSan/UBSan，但 MSan 难以部署到含未插桩依赖的项目，ASan/MSan 影子内存布局不兼容，MSan/UBSan 插桩冲突，而 ASan+UBSan 即使能组合也会因先触发的 bug 终止执行而影响后续检测。作者提出 CombiSan，一个面向 fuzzing 的统一 sanitizer，用单一方案同时覆盖 addressability issues、Use of Uninitialized Memory (UUM) errors 和 UBSan 类 undefined behavior。

核心方法是设计 1 program byte 到 2 metadata bits 的 unified shadow memory，同时记录 addressability 与 initialization 状态；用 compile-time instrumentation 插桩内存访问、分配、释放与初始化；对 uninitialized loads 先做 opportunistic detection，再用 binary-based accurate UUM detector 过滤是否真正成为 UUM；对多类 bug 采用 deferred analysis，在 test case 结束后统一分析，避免早停遮蔽（来源：Figure 1、Figure 4）。

重要成果包括：在 10 个 OSS-Fuzz 日常测试项目上发现 81 个新 bug，其中 38 个 UUM、17 个 addressability issues、13 个 UB、13 个非 sanitizer 直接相关 crash（来源：Table 1）；在 Google Fuzzer Test Suite、Juliet Test Suite、已知 CVE/issue 上基本达到 ASan/MSan/UBSan 的检测能力（来源：Table 2、Table 7、Table 8、Table 9）；fuzzing 中 CombiSan with UB 的 geomean slowdown 为 4.68x，而顺序运行 ASan+UBSan 和 MSan 等价为 7.89x，因此约快 1.7x（来源：Table 4）。

## 1. Introduction

作者指出 memory safety violations 仍是系统安全核心威胁，而 C/C++ 因性能和底层控制仍被广泛使用。现代检测通常结合 fuzzing 和 software sanitizers；OSS-Fuzz 已用 ASan、MSan、UBSan 在数千项目上发现超过 50,000 个 bug（来源：正文，Section 1）。

问题在于这些 sanitizers 不能很好组合。MSan 与 ASan 影子内存和插桩冲突；MSan 与 UBSan 虽可由编译器同时启用，但会因插桩交互损失检测保证；ASan 与 UBSan 可组合，但一个 sanitizer 早停仍会遮蔽后续 bug。CombiSan 的目标是在单一 fuzzing 运行中统一检测 ASan/MSan/UBSan 覆盖的 bug 类别。

CombiSan 的设计包括 unified shadow memory、ASan-like memory access/allocation instrumentation、与 UBSan 的无缝组合，以及在 test case 结束后再分析聚合错误。实验显示它在 10 个不支持 MSan 的 OSS-Fuzz 目标上发现 81 个新 bug；fuzzing 平均比顺序运行 ASan+UBSan 和 MSan 快 1.7x；在 SPEC CPU2006/2017 上 UUM 与 addressability 逻辑平均 slowdown 约 150%，低于 ASan 和 MSan 开销之和（来源：正文，Section 1）。

## 2. Background

### 2.1 Undefined Behavior

本节定义 C/C++ 中作者关注的 UB 类别。Spatial errors 是越界访问；temporal errors 是 use-after-free、double free 等失效指针使用；二者合称 addressability issues。UUM 指未初始化内存参与敏感操作，例如条件分支、地址计算或 system call 参数。作者还将 signed integer overflow 等其他未定义行为归入 “UBSan-class” undefined behavior。

### 2.2 Sanitizers

ASan 通过 redzones、shadow memory 和 heap quarantine 检测 spatial/temporal memory errors。MSan 通过 shadow propagation 跟踪初始化状态，但需要目标和依赖都插桩，因此兼容性差。UBSan 对可能触发 undefined behavior 的操作插入运行时检查，例如 integer overflow。作者强调 sanitizers 只能检测被执行路径上的 bug，因此与 fuzzing 结合最有效。

## 3. Motivation

作者提出四个动机。第一，ASan/MSan/UBSan 互操作性有限，特别是 MSan 的复杂 UUM shadow propagation 与其他插桩冲突。第二，即使可组合，多个 sanitizer 的早停机制也会造成 bug interference，例如某些目标中 UBSan 每个 test case 都报错，阻止正常 fuzzing。第三，顺序部署 sanitizer 会导致更慢且不均匀的 fuzzing，因为不同运行探索到的路径不同。第四，MSan 需要插桩依赖，导致部署困难；截至论文写作时 OSS-Fuzz 中 547 个 C/C++ 项目只有 218 个重新启用 MSan（来源：正文，Section 3）。

作者认为二进制级组合工具如 Valgrind/DrMemory 虽可检测多类 bug，但 10-20x slowdown 不适合 fuzzing；QMSan 改善 UUM 兼容性但只面向 UUM。CombiSan 则尝试用 compiler instrumentation 同时获得准确性、速度和多 sanitizer 统一。

## 4. Design

### 4.1 Overview

CombiSan 的架构包括 compile-time instrumentation、runtime library、fuzzer integration 和 accurate UUM detector。编译阶段为 stack/global objects 增加 redzones，对 allocations、stores、loads 插入 shadow memory 更新和检查；runtime 提供 shadow memory 管理、custom heap allocator、library function hooks；UBSan instrumentation 可直接叠加（来源：Figure 1）。

运行 fuzzing 时，CombiSan 对 addressability bugs 视作 fatal，对首次出现的 UB 进行记录，对重复 UB 忽略以继续探索；对 uninitialized loads 调用 accurate detector 判断是否后续成为真正 UUM，并用 violation map 记住已知 false positives（来源：Figure 4）。

### 4.2 Sanitizing with CombiSan

#### 4.2.1 Shadow Memory Layout

CombiSan 的关键是 unified shadow memory：每个 program byte 映射到 2 bits，一个 bit 表示 addressability，另一个 bit 表示 initialization。shadow value 为 0 表示有效，非 0 表示不可访问或未初始化，因此 load 检查只需一次 metadata lookup 和比较（来源：Figure 3）。

这种 4-to-1 byte shadow mapping 默认带来 25% shadow memory overhead；ASan 是 8-to-1，MSan 是 1-to-1。作者认为由于 CombiSan 同时覆盖 ASan/MSan 能力，且最终内存开销主要由 heap quarantine 主导，因此该 overhead 可接受（来源：正文，Section 4.2.1）。

#### 4.2.2 Memory Allocations and Accesses

分配时，CombiSan 为对象添加 redzones，将 redzones 标为 unaddressable，将可用对象内存标为 uninitialized。释放时，整个 chunk 标为 unaddressable，并放入 quarantine 以捕获 use-after-free。

load 操作检查 shadow 是否全零；store 操作先屏蔽 initialization bits 检查 addressability，再将对应 shadow 清零表示已初始化。对 4-byte aligned 且访问 4 字节以上的 load/store，CombiSan 可直接操作完整 shadow bytes；对 1/2 字节访问，需要 slow-path 提取 sub-byte metadata（来源：Listing 2、Listing 3）。

该设计检测所有 uninitialized loads，是 UUM 的 overapproximation：所有 UUM 前都有 uninitialized load，但并非所有 uninitialized load 都会成为 UUM。因此 CombiSan 保留敏感性，再由 accurate detector 过滤 false positives。

#### 4.2.3 Optimizations

作者用三类 compile-time optimizations 减少无意义 uninitialized load 报告。第一，识别 va_start 与 C++ constructor 初始化的 stack objects，将其标为 initialized。第二，区分 target module 内可见 heap allocations 与外部库 allocations；外部 allocations 仍加 redzones，但默认视为 initialized，以避免未插桩库引起 false positives。第三，做 static taint analysis，沿 use-def chains 判断 load 值是否可能流向 MSan-class use sinks，若不会则省略检查。

这些优化在 SPEC CPU2006 中对部分程序显著减少 violation sites，例如 gcc unique violation sites 减少 82%、绝对 violations 减少 759M/88%；h264ref unique violation sites 减少 96%、绝对 violations 减少 700M/99%（来源：Table 5）。

#### 4.2.4 Runtime Management

runtime 负责 heap allocations、redzones、quarantine 和 library calls。对于 memcpy 等库函数，CombiSan 同时检查 source/destination 的 addressability，并将 source 的 initialization state 传播到 destination。作者实现了 ASan 与 MSan interceptors 的并集，以支持 addressability 与 initialization 两类语义。

#### 4.2.5 Undefined Behavior

CombiSan 可直接集成 UBSan，因为其插桩粒度与 ASan 类似，主要针对 memory accesses 和 allocations，不像 MSan 那样需要对算术和数据流做 shadow propagation。因此它避开了 MSan/UBSan 在相同 IR 操作上插桩导致的冲突。

### 4.3 Fuzzing with CombiSan

#### 4.3.1 Bugs Detection and Management

传统 sanitizer 一触发 bug 就终止程序，fuzzer 将其视作 crash。CombiSan 改为记录错误并继续执行，test case 结束后再把聚合错误交给 fuzzer 分析，从而避免早期 bug 遮蔽后续 bug。

默认策略是：触发 addressability 或确认的 UUM 的输入视为 crashing input；UB 只在首次出现时视为 crash，后续重复 UB 允许继续执行。这使 CombiSan 能处理项目中长期存在或开发者接受的 UB，而不会像 UBSan 那样让每个输入都提前终止。

#### 4.3.2 UUM Errors

CombiSan 每次执行中收集所有 uninitialized load violations，但不立即报错。执行结束后，它只对新的 violation 调用 accurate detector 判断是否真正形成 UUM。violation map 用 load instruction address、spatial locality（调用上下文）和 temporal locality（当前与上一次 violation 标识组合）来区分上下文，降低 false negatives 风险。

为解决 MSan 的依赖插桩问题，CombiSan 对外部库分配内存默认视为 initialized，并依赖 binary-based accurate detector 过滤未插桩 store 造成的 false positives。因此它在不插桩依赖的情况下仍能做 UUM detection。

## 5. Implementation

作者在 LLVM 20.1.0 和 AFL++ 4.32c 中实现 CombiSan。实现复用并修改 ASan 的 LLVM IR pass、shadow memory model、runtime allocator、function hooks 等；UBSan 可通过原有 flags 直接启用。AFL++ patch 很小，主要用于与 violation map 和错误聚合机制集成（来源：正文，Section 5）。

UUM accurate detector 使用 Valgrind，以黑盒方式重放未插桩版本目标程序；violation map 在 fuzzing startup 创建，由 runtime 维护，并使用 offending address、spatial locality、temporal locality hash 记录历史 violation。spatial locality 只取 callstack 前 3 项，作者早期测试发现更多项只会增加 accurate detector 调用而不发现新 bug（来源：正文，Section 5）。

## 6. Evaluation

实验机器为 Ubuntu 24.04 LTS、AMD Ryzen Threadripper PRO 7995WX、96 physical cores、500 GB RAM；fuzzing 使用 Docker 27.5.1，每次绑定一个物理核；默认用 AFL++ persistent mode；UBSan 配置与 OSS-Fuzz bug categories 对齐（来源：正文，Section 6）。

### 6.1 Finding New Bugs

作者选择 OSS-Fuzz 中 2024 年至测试时 security-related bugs 排名前列、且没有 MSan support 的 top 10 C/C++ 项目；每个项目选择 bug 数最多的 harness。每个 subject 运行 5 次、每次 72 小时，使用 OSS-Fuzz 公开队列作为 seeds，并按错误类型和位置去重，再人工确认 true positives（来源：正文，Section 6.1）。

CombiSan 共发现 81 个新 bug：libredwg 14、assimp 2、ghostscript 7、libdwarf 0、libucl 14、gpac 14、serenity 0、opensc 6、inchi 23、libheif 1。按类型分为 13 个 Crash、17 个 addressability issues、38 个 UUM、13 个 UB（来源：Table 1）。

案例上，ghostscript 每个输入都会触发一个函数指针类型相关 UB，普通 UBSan 会阻止 fuzzing，而 CombiSan 忽略已知 UB 后继续探索，并最终发现 3 个新的 UB bug。OpenSC 初始 harness 发现 6 个 UUM，后续根据维护者反馈额外测试 6 个 harness，又发现 15 个 UUM（来源：正文，Section 6.1）。

### 6.2 Detection Accuracy

Juliet 实验选择 14 个相关 CWE 类别，并与 ASan/MSan/UBSan 对比。CombiSan 对 buggy bad tests 检测到与对应 sanitizer 相同的 bug；部分 good tests 出现额外报告，是因为其中存在 safe uninitialized loads 或 stack use-after-scope，后者作者认为是真阳性（来源：Table 7）。

Google Fuzzer Test Suite 实验包含 c-ares、guetzli、json、libxml2、openssl、pcre2、re2、woff2，每个 subject/configuration 运行 11 次、每次 24 小时。除 libxml2 外，CombiSan 找到与 ASan/MSan/UBSan 相同的 bug；libxml2 少找到 1 个 addressability issue 和 1 个 UUM，但作者手动确认给定输入时 CombiSan 可检测，差异来自 fuzzer 未生成触发输入（来源：Table 2、正文，Section 6.2）。

在 pcre2 上，CombiSan 找到 11 个 UB，而 UBSan 单独只找到 5 个；作者分析认为未同时启用 memory safety sanitizer 使 UBSan run 稳定性降低，导致 fuzzing 质量下降。ASan+UBSan 组合后 UBSan 找到 9 个 UB，接近 CombiSan（来源：Table 2、正文，Section 6.2）。

Replay 实验用相同 100,000 个 test cases 比较 sanitizers。CombiSan 对所有 subjects 检测到与 ASan 和 UBSan 相同的 unique crashes 且无 false positives；对 UUM 比 MSan 少 8 个，但人工检查发现这些是 addressability issues，被 MSan 因未初始化值后续使用而偶然报为 UUM，CombiSan 则正确归类为 addressability（来源：Table 8）。

已知 CVE/issue 实验中，CombiSan 成功检测 15 个 spatial/temporal memory CVEs 以及 3 个 OSS-Fuzz UUM issues，覆盖 stack-buffer-overflow、heap-buffer-overflow、heap-use-after-free、global-buffer-overflow、stack-UUM、heap-UUM 等类型（来源：Table 9）。

### 6.3 Performance

SPEC CPU 实验比较 runtime 与 memory overhead。CombiSan 有 zero mode 和 recovery mode：zero mode 将 initialization bits 恒为 0，用于估计 memory access instrumentation 下界；recovery mode 正常维护 shadow memory 并在错误后继续执行。CombiSan geomean runtime overhead 在 CPU2006 上为 124.3%/149.0%，在 SPECrate2017 上为 116.6%/147.6%（zero/recovery）；recovery mode 约 150% overhead，低于 ASan+MSan 组合开销 222%/197%（来源：Figure 5）。

内存方面，ASan 在 CPU2006/CPU2017 上 geomean overhead 为 240%/200%，MSan0 为 107%/107%，MSanR 为 111%/112%，CombiSan 为 292%/247%。作者认为 memory overhead 主要来自 heap quarantine，而非 shadow ratio；CombiSan 约比 ASan 多 15% memory（来源：Table 3）。

Fuzzing performance 使用同一组 Google FTS subjects。CombiSan no UB 的 geomean slowdown 为 3.72x，with UB 为 4.68x；ASan 为 3.27x，MSan 为 4.11x，UBSan 为 1.44x，ASan+UBSan 为 3.78x。若要分别测试 ASan+UBSan 与 MSan 覆盖的 bug 类，顺序运行开销为 7.89x，而 CombiSan with UB 为 4.68x，即约快 1.7x；CombiSan no UB 相比顺序运行 ASan 和 MSan 约快 2x（来源：Table 4）。

优化效果方面，19 个 SPEC CPU2006 程序中 5 个初始没有 violations，5 个改善不显著，9 个有明显结果。mcf、milc、libquantum 的 unique violation sites 减少 100%；sphinx3 减少 99%；gcc 减少 82%；h264ref 减少 96%（来源：Table 5）。

## 7. Limitations

CombiSan 的 metadata model 专为 fuzzing 优化。非 fuzzing 场景下，它可作为 addressability、uninitialized loads 和 UBSan-class bugs 的 standalone sanitizer，但若程序含大量 uninitialized loads，会频繁调用 slow-path accurate detector，影响实用性。

当前 8-to-2 bits shadow mapping 不是 thread-safe，因为多个 program bytes 共享同一个 shadow byte，初始化状态更新可能发生 race。作者认为 fuzzing harness 通常是单线程，因此限制可接受；改为 1-to-1 bit mapping 可解决但会增加内存开销。

Kernel 目标方面，CombiSan 插桩本身支持 kernel，但当前 accurate detector 依赖 Valgrind，不能运行 kernel。作者认为 kernel 通常自包含，未来可使用 KMSan 作为 accurate UUM detector。

## 8. Related Work

Bug detectors 方面，已有大量工具分别检测 spatial errors、temporal errors、type confusion、UUM、data races 等。CombiSan 的区别是用一个方案覆盖 heap/stack/global memory 的 spatial errors、temporal errors、UUM errors 和 UB errors。

Sanitizer optimization for fuzzing 方面，FuZZan、ReZZan、SAND 等主要优化 fork-mode fuzzing 中 sanitizer metadata 与 runtime 管理；CombiSan 关注 source-available 场景下更快的 persistent-mode fuzzing，这也是 OSS-Fuzz 默认推荐的模式。

Combined sanitizers 方面，Valgrind 和 DrMemory 是二进制级组合方案，但性能和准确性有限；SoftBoundCETS、EffectiveSan、Bunshin 等也组合不同检测机制，但要么未统一 metadata，要么依赖多变体执行。QMSan 对 CombiSan 影响最大：两者都用 multi-layered design 解决 MSan 兼容性问题，但 QMSan 只关注 UUM，CombiSan 进一步统一 addressability 与 UB sanitization。

## 9. Conclusion

作者总结 CombiSan 是一个 fuzzing-oriented software sanitizer，统一 ASan、MSan、UBSan 的 bug detection capabilities。它通过 unified shadow memory 同时表示 addressability 与 initialization，通过 deferred bug analysis 避免多个 sanitizer 之间的早停干扰，并通过 binary-based accurate detector 缓解 MSan 对依赖插桩的要求。论文主张 CombiSan 可在生产 fuzzing 中提升 throughput 与 bug discovery 效率。

## Ethical Considerations

作者认为 CombiSan 的目标是帮助开发者在漏洞被利用前发现并修复 bug，但 bug finding 工具也存在 dual-use 风险。所有发现的 bug 都先检查是否已报告；未报告的按项目 security policy 私下披露，或在维护者要求时公开提交。私下报告通常提供 PoC 和细节，并提出 90 天公开窗口；作者称该窗口足以让开发者采取必要行动（来源：正文，Ethical Considerations）。

## Open Science

作者表示遵守 open science policy，公开 CombiSan prototype 并参与 Artifact Evaluation。artifact 包含修改版 LLVM 20.1.0、修改版 AFL++ 4.32c 和测试基础设施，原型发布在 Zenodo（来源：正文，Open Science）。