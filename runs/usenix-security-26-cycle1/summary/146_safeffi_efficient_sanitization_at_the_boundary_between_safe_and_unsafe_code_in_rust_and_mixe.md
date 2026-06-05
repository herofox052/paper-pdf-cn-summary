## 总体概括

这篇文章的大致领域是 Rust 与 Mixed-Language Applications (MLAs) 中的内存安全动态检测优化，重点关注 Rust safe code、unsafe Rust、C/C++ FFI 边界上的 sanitizer instrumentation。

它要解决的问题是：ASan、HWASan 等 memory safety sanitizers 会对几乎所有 pointer dereference 插入运行时检查，即使其中很多访问已经由 Rust type system 保证安全，导致明显 run-time overhead；已有 RustSan、ERASan 依赖 whole-program points-to analysis，compile-time overhead 高，并且可能错失优化或引入 false negatives。

研究动机是 Rust 项目经常需要 unsafe Rust 或 C/C++ FFI，unsafe code 中的 memory bugs 可能破坏整个 Rust 程序的安全保证；但如果能在 raw pointer 转换为 safe pointer 的边界处一次性检查，就可以把后续安全性“交还”给 Rust type system。

作者的核心方法是 SafeFFI：在 Rust compiler 的 MIR lowering 阶段识别 pointer type 和 raw-to-safe pointer casts，在 LLVM IR 中传播 safe/raw/NOPTR 类型信息，并通过 `safeffi_ensure()` 把 sanitizer checks hoist 到 unsafe/safe 边界；对 raw pointer 保留原 sanitizer checks，对 safe pointer 后续 dereference 尽量 elide checks。SafeFFI 的架构覆盖 Rust 与 C/C++ 编译到 LLVM IR 后的统一 sanitizer pipeline（来源：Figure 1）。

重要成果包括：SafeFFI 在热门 Rust crates 上将 sanitizer checks 减少 72.02% 到 79.63%，ASan 平均 run-time overhead 从 2.71× 降到 2.44×，HWASan 从 3.18× 降到 2.29×；compile-time overhead 为 2.01×，低于 RustSan 的 5.91× 和 ERASan 的 73.05×；在已知真实漏洞数据集上，SafeFFI 检测到与底层 ASan/HWASan 相同的漏洞，并有 21 个漏洞能更早报告到 root cause 附近（来源：Abstract；正文，Section 7.2、7.3、7.5；Figure 5、Figure 6、Figure 7、Figure 8；Table 1）。

## 1. Introduction

论文从 C/C++ memory corruption 的长期安全风险出发，指出 Google 和 Microsoft 的研究显示约 70% severe bugs 与 memory unsafety 有关（来源：正文，Section 1）。Rust 通过 ownership、borrowing 和 lifetimes 提供 safe-by-construction 的内存安全，但现实系统中仍大量依赖 legacy C/C++，Rust 也常通过 FFI 与 C/C++ 组成 MLAs，或者使用 `unsafe` 实现底层数据结构和硬件交互。

作者指出，ASan 和 HWASan 可以保护 C/C++ 与 unsafe Rust，但它们不了解 Rust type system，因此会对 safe Rust 中已经由 compiler 保证安全的访问重复插入 checks。SafeFFI 的关键 insight 是：raw pointer cast to safe pointer 是 sanitizer-enforced memory safety 与 type-system-enforced memory safety 的边界。只要在边界处动态验证 raw pointer 满足 Rust safe pointer 的要求，后续访问就可依赖 Rust type system，从而 elide 多余 sanitizer checks。

本文贡献包括：提出结合 sanitizer 与 strongly-typed language type information 的边界检查算法；实现基于 modified rustc 和 LLVM 的 modular architecture；在 ASan/HWASan、popular Rust crates、known vulnerable Rust code 和 real-world benchmarks 上系统评估，展示最多 79.63% check reduction、ASan overhead 从 2.71× 到 2.44×、HWASan overhead 从 3.18× 到 2.29×、compile-time overhead 2.01× 相比 state-of-the-art 的 5.91× 更低（来源：正文，Section 1）。

## 2. Background

### 2.1 Memory Safety and C/C++

C/C++ 缺乏内建 memory safety，常见 memory safety violations 分为空间错误 spatial errors，如 buffer overflows，和时间错误 temporal errors，如 use-after-free。Sanitizers 通常在 compile time 插入 run-time checks，并利用 metadata 记录 memory state；也可通过 interception 重定向 `malloc`、`free`、`memcpy` 等库函数。

论文重点介绍两类 sanitizer metadata：object-based metadata，如 ASan 的 redzones 和 HWASan 的 memory tags；pointer-based metadata，如 bounds 或 temporal metadata。ASan 通过 shadow memory、redzones、poisoned freed memory 检测 out-of-bounds 和 use-after-free；HWASan 使用 tagged pointers 与 memory tags，通常在 ARM 上利用 top-byte-ignore (TBI)，但检测具有概率性，因为 tag collisions 可能发生（来源：正文，Section 2.1）。

### 2.2 Memory Safety and Rust

Rust 的 memory safety 建立在 ownership、borrowing 和 lifetimes 上。对 statically-sized objects，compiler 跟踪对象类型和大小，静态保证 safe pointer dereference 在 bounds 内；对 dynamically-sized types，Rust 在 indexing 或 dereference 时生成 run-time bounds checks。Temporal safety 由 ownership 与 lifetimes 保证，避免 double-free 和 use-after-free。

论文把 `&T`、`&mut T`、`Box<T>`、`[T; N]`、`fn/Fn`、`&[T]`、`&str`、`&dyn T` 等称为 safe pointer-like types，但 SafeFFI 主要关注 pointee size 在 compile time 已知的前五类 safe pointers。相对地，`*const T` 和 `*mut T` 是 raw pointers，不受 borrow checker 和 lifetime tracking 约束，只能在 `unsafe` 中 dereference。unsafe Rust 还允许调用 unsafe/foreign functions、访问 mutable static variables、访问 union fields、实现 unsafe traits，这些都可能破坏 Rust type system 的假设。

在 MLAs 中，Rust FFI 常用 raw pointers 与 C/C++ 交换数据，因为它们布局兼容；FFI 声明错误或 C/C++ bug 会破坏 Rust 安全保证。Miri 能检查 unsafe misuse，但主要解释 Rust MIR，对 mixed-language 支持有限且开销大；ASan/HWASan 可同时 instrument Rust 和 C/C++ LLVM IR，因此更适合 MLAs，但缺少 Rust type-system awareness（来源：正文，Section 2.2）。

## 3. Threat Model

SafeFFI 的攻击者模型是：攻击者可向目标程序提供任意输入，目标是触发 unsafe Rust 或 foreign code 中的 memory safety violations，从而泄露/篡改数据或 hijack control flow；攻击者不能修改 binary 或绕过 sanitizer checks。SafeFFI 继承底层 sanitizer 的能力与局限，例如 ASan/HWASan 能检测常规 spatial 和 temporal bugs，但不覆盖 sub-object overflows/underflows 等更细粒度类别（来源：正文，Section 3）。

SafeFFI 假设 Rust type system 在无 unsafe components 时 sound；compiler toolchain 正确；底层 sanitizer 及其 metadata 正确且不被攻击者破坏；run-time environment，包括 OS kernel 和 mappings，未被攻陷。其保护范围限于 memory safety bugs，不覆盖逻辑错误、不会导致 sanitizer 可检测 memory violation 的 type safety errors、side channels、speculative execution 或 hardware fault injection（来源：正文，Section 3）。

## 4. SafeFFI Overview

SafeFFI 作为 Rust compiler pipeline 扩展实现：Rust code 先降到 MIR，SafeFFI 在 MIR 层分析 pointer types 和 pointer cast locations，再把注解带到 LLVM IR；C/C++ code 经 clang 也编译到 LLVM IR；SafeFFI-Lib 在 LLVM instrumentation 阶段消费这些注解，进行 pointer type analysis、check hoisting，并向 ASan/HWASan 提供 `isSafePtr()` 和 `safeffi_ensure()` 接口（来源：Figure 1；正文，Section 4）。

Figure 2 的例子展示了核心机制：普通 sanitizer 会在每次 load 前插入 `sanitizer_check()`；SafeFFI 识别 `raw1` 从 unsafe C function 返回，并在其 cast 为 `&mut SomeStruct` 时插入一次 `safeffi_ensure(raw1, 16)`，验证对象仍 alive、大小至少为 pointee type size、pointer provenance 正确。若检查成功，SafeFFI 生成新的 LLVM value 表示 safe pointer，后续从该 safe pointer 派生的 field references 可省略 dereference checks；若失败，程序在 cast location abort，因此比普通 sanitizer 在后续 dereference 才失败更接近 root cause（来源：Figure 2；正文，Section 4）。

## 5. Type-System-Guided Sanitizer Checks

### 5.1 Memory Safety Enforcement Boundaries

SafeFFI 的基本边界定义是：raw pointer 没有 Rust memory safety guarantee，因此其 dereference checks 保留；safe pointer-like types 的 spatial 和 temporal safety 可由 Rust compiler 保证，但前提是 safe pointer 创建时满足 Rust 对非空、对齐、可 dereference、生命周期等要求。唯一不由 compiler 自动验证的关键创建方式是 raw pointer to safe pointer cast，因此该 cast 是 sanitizer 与 Rust type system 交接的 enforcement boundary。

SafeFFI 将 cast from raw to safe pointer 作为插入 `safeffi_ensure()` 的核心位置。检查通过后，safe pointer 生命周期内的后续 dereference checks 可被 elide；这在 checks 被 hoist 出 loops 时尤其有 run-time benefit（来源：正文，Section 5.1；Figure 2）。

### 5.2 Local Type Analysis for Check Hoisting

SafeFFI 使用 function-local pointer type information 来减少 checks。safe pointer 在当前函数中可能来自四类情况：新 stack object allocation；从 local stack object 或另一个 safe reference 派生；通过 Reborrow 或 `Box<T>::from_raw(raw_ptr)` 从 raw pointer cast；从 memory 中 load 出 safe pointer。前两类由 Rust lifetime/borrowing 机制管理，无需额外检查；raw-to-safe cast 需要 `safeffi_ensure()`；从 memory load 出来的 safe pointer 也需要检查，因为 unsafe Rust 或 foreign code 可能篡改 heap/stack 上存放的 pointer value（来源：正文，Section 5.2）。

对 spatial safety，SafeFFI 在 cast site 验证 raw pointer 指向的对象大小满足 safe pointer pointee type，之后依赖 Rust type system 保证后续访问在 bounds 内。对 temporal safety，SafeFFI 区分 Free-Before-Scope 与 Free-During-Scope：前者通过 safe pointer scope 起点处检查可靠检测；后者需要额外机制，因为对象可能在 safe pointer scope 内经 alias pointer 被释放（来源：正文，Section 5.2）。

### 5.3 Catching Free-During-Scope Violations

为检测 Free-During-Scope，SafeFFI 可在 safe pointer dereference 之前插入额外 checks，条件是从潜在 heap deallocation call 可到达该 dereference。算法遍历函数内 memory instructions，如果其 operand 是 safe pointer，并且有可到达的 call 指向可能 transitively deallocate 的函数，则在对应位置插入 check；作者称该算法在 LLVM 中可线性于函数 instruction 数实现（来源：Algorithm 1；正文，Section 5.3）。

SafeFFI 认为当前函数 stack frame 在 safe pointer local scope 内不会被释放，因此重点处理 heap deallocations，如 `__rust_dealloc()` 或 `libc::free()`。在 single-threaded applications 中，这些额外 `safeffi_ensure()` 可保证 safe pointer 在整个 scope 内保持有效；在 multi-threaded programs 中，如果另一个线程在 check 与 dereference 之间释放对象，Free-During-Scope 仍可能漏检，这是该设计的概念性限制（来源：正文，Section 5.3）。

### 5.4 Interprocedural Memory Safety

函数内，SafeFFI 建立 invariant：当前函数中创建的 safe pointer 在其 scope 内可安全 dereference。跨函数时，SafeFFI 通过 function signature annotations 处理 safe pointer parameters，例如 Figure 2c 中 `safePtrArg(4)`。如果 Rust function 由 Rust caller 调用，type system 保证参数类型匹配；如果 Rust function 具有 external visibility，可能被 foreign code 以 ABI-compatible 但 type-unsafe 的方式调用，因此 SafeFFI 在 prologue 中插入 `safeffi_ensure()` 检查 safe pointer 参数（来源：Figure 2；正文，Section 5.4）。

对 safe pointer return values，SafeFFI 通常可依赖 callee 的 invariant；但如果返回的 safe pointer 指向 callee stack frame，就会出现 stack use-after-return。Figure 3 展示了 C code 返回指向 Rust callee stack object 的 raw pointer，再 cast 为 safe reference 并返回给 caller 的场景；SafeFFI 通过在每个返回 safe pointer 的 function call 后插入额外 `safeffi_ensure()` 来捕获该类 stack temporal violation（来源：Figure 3；正文，Section 5.4）。

## 6. SafeFFI’s Implementation

SafeFFI 实现在 Rust nightly-2021-02-22，对应 rustc 1.52.0 和 LLVM 12。它在 MIR 到 LLVM IR lowering 时附加 pointer type annotations 并插入 pointer cast checks，之后由 LLVM optimization、sanitizer passes 和 sanitizer runtime 处理；C code 也编译到 LLVM IR 并链接到同一流程。为了集成现有 sanitizers，SafeFFI 只要求 sanitizer 查询 `is_safe_pointer(Value* ptr)`，并提供 `safeffi_ensure(void* p, u64 size)` 实现；ASan 使用 `__asan_region_is_poisoned()`，HWASan 使用 `__hwasan_test_shadow()`（来源：正文，Section 6）。

### 6.1 Pointer Type Annotation in MIR

SafeFFI 需要知道 LLVM IR 中每个 pointer 的类型，因此对 local variables、function arguments、global variables 和 constants 添加 metadata/attributes。实现上，它 hook MIR lowering 到 LLVM IR 的流程，将 MIR symbol 对应到生成的 LLVM values。难点在于 MIR type 到 LLVM representation 取决于 target ABI。

作者按 Rust compiler 的 ABI 分类处理：`Uninhabited` 无需注解；`Scalar` 若为 pointer 则标注，覆盖 references、arrays、raw pointers、`Box<T>` 以及单 pointer field 的嵌套 struct，Union 只有所有 field 都是 safe pointers 时才可标 safe；`ScalarPair` 多对应 slices 等 fat pointers，SafeFFI 因不能推理 dynamic size 而标 raw，但 `&dyn Trait` 的 vtable pointer 由 compiler 管理，标 safe；`Aggregate` 的 stack `alloca` 指针标 NOPTR 并视为 safe；`Vector` 与本方法无关（来源：正文，Section 6.1）。

### 6.2 Pointer Type Analysis on LLVM IR

由于 MIR field access 可能降为 GEP、BITCAST、LOAD 等多条 LLVM instructions，且中间值不一定保留 MIR-level annotations，SafeFFI-Lib 在 LLVM IR 层做 intra-procedural pointer type analysis。分析以 rustc 插入的 annotations 初始化 pointer type map，然后对 BITCAST、GEP、INTTOPTR、PHI 等产生 pointer 的 instructions 传播 safe/raw/NOPTR。

GEP 需要特殊处理：若 base pointer 是 raw，结果总是 raw；若 base pointer 是 safe 且 GEP offsets 是常量，SafeFFI 用 LLVM 的 `GEP::accumulateConstantOffset()` 计算 resulting offset，若仍在 original allocation bounds 内则标 safe，否则 conservatively downgrade to raw。最终，sanitizer 可通过 `isSafePtr()` 查询每个 LLVM pointer value 是否 safe（来源：正文，Section 6.2）。

### 6.3 Pointer Cast Detection in MIR

SafeFFI 在 MIR 层检测 raw pointer 到 safe pointer 的 casts，主要包括两类：`Box::from_raw(p)`；以及 raw pointer 到 reference 的 reborrow，如 `q = &*p`。后者在 MIR 中显式出现，因为 Rust 不允许这种隐式 coercion。若 `p` 是 projection，如 `&*a.b.c` 或 `&*x[y][z]`，SafeFFI 迭代 MIR projections 来判断最内层元素是否 raw pointer。

在 lowering rvalue 时，rustc 会记录 MIR rvalue 到 LLVM value 的映射。SafeFFI 在这里插入 `safeffi_ensure()` 并替换 rvalue mapping，使 cast 后 safe pointer 拥有新的 LLVM value。Figure 2 中 `%raw1` 经 `safeffi_ensure()` 生成 `%raw1_safe`，后续 field accesses 使用 `%raw1_safe`，从而让 LLVM IR 层能区分 raw pointer 与 safe pointer（来源：Figure 2；正文，Section 6.3）。

### 6.4 Callgraph-Based Deallocation Checking

为支持 Free-During-Scope 检测，SafeFFI 需要判断函数是否可能 deallocate。它在 LLVM 中基于默认 call graph analysis 实现 SCC pass，自底向上遍历 call graph；若函数不调用已知 deallocation functions、未标 nofree 的函数或 unknown callees，则标注为 `nofree`。如果 SCC 中任一函数不能证明 nofree，则整个 SCC 被视为 potentially deallocating（来源：Figure 4；正文，Section 6.4）。

跨 compilation unit 或 Rust dependency 的 deallocation 信息通过持久化 nofree annotations 到文件解决，后续 compilation process 读取并恢复这些 annotations。对 C/C++ dependencies，SafeFFI 提供 clang build flags 纳入分析；若 C dependencies 动态链接或预编译，则 conservatively 假设所有 external C functions 都可能 deallocate（来源：Figure 4；正文，Section 6.4）。

## 7. Evaluation

论文评估回答五个问题：SafeFFI 是否影响 sanitizer detection capability；能减少多少 sanitizer checks；能降低多少 run-time overhead；在 MLA FFI 场景是否 robust；compile-time overhead 多大。实现基于 Rust 1.52.0/LLVM 12，并集成 ASan 与 HWASan（来源：正文，Section 7）。

### 7.1 Methodology

ASan x86_64 实验在 AMD EPYC 9645、384 cores、1.5 TB RAM、Ubuntu 20.04 Docker 上进行。作者选择 RustSan 和 ERASan 论文中相同 crates 的共同可编译版本；Rocket 和 RustPython 因与 Rust 1.52.0 兼容版本存在编译错误而缺失。为了公平比较，所有工具和配置都 rebuild Rust standard library，因为 RustSan/ERASan 的 whole-program points-to analysis 需要 standard library 的完整信息；SafeFFI 虽然理论上可以 separately instrument standard library，但评估中也保持一致重建（来源：正文，Section 7.1）。

作者说明 ERASan 原论文未把 standard library 纳入评估，因此其测量与本文重测结果可能不同。论文还释放 datasets、scripts 和 tools 用于复现（来源：正文，Section 7.1）。

### 7.2 Correctness

正确性评估使用由 ERASan 和 RustSan 数据集合并去重得到的 known real-world memory safety vulnerabilities；由于 RustSan 作者未公开数据集，本文根据 RustSec advisories 手工重建。Table 1 比较 Interceptor、HWASan、SafeFFI+HWASan、ASan、SafeFFI+ASan、RustSan、ERASan 的 vulnerability detection（来源：Table 1；正文，Section 7.2）。

结果显示，SafeFFI 捕获了 ASan 和 HWASan 各自能捕获的所有漏洞；由于 checks 被 hoist 到 pointer cast 边界，SafeFFI 对 21 个漏洞能更早报告到 root cause 附近，从而改善 debuggability。作者在后续实验中也未观察到 false positives（来源：Table 1；正文，Section 7.2）。

局限方面，Free-During-Scope 额外 checks 在 single-threaded 环境中可保证对象在 use point 仍 allocated，但 multi-threaded 场景中若 concurrent deallocation 发生在 check 与 dereference 之间，仍可能漏检。SafeFFI 当前对 inline assembly 和 Rust `transmute()`/`transmute_copy()` 支持有限，程序可编译运行但可能导致 false negatives，因为这些机制可绕过 type system 和 sanitizer instrumentation 任意操纵 pointer bits（来源：正文，Section 7.2）。

与 baselines 相比，RustSan 也检测到 ASan 能检测的所有已知漏洞；ERASan 表现更差，作者认为其实现未正确标注所有 unsafe pointers，导致删除了必要 checks，从而产生 false negatives。ERASan 仍能检测部分漏洞，是因为保留了 ASan interceptors，如 `free()` 和 `memcpy()`（来源：Table 1；正文，Section 7.2）。

### 7.3 Effectiveness

#### Elided Checks

Figure 5 衡量 x86_64 上相对原始 ASan checks 的 remaining checks，且 crates 的 remaining checks 包含其 dependencies。SafeFFI 平均保留 3.77% raw pointer checks，新增 5.17% cast checks、4.58% stack checks、8.67% heap checks，总体平均 remaining checks 为 22.22%。RustSan 平均 remaining ASan checks 为 30.70%，SafeFFI 在所有 benchmarks 上 consistently beats RustSan。ERASan 删除超过 96% checks，但因 Section 7.2 中 false negatives，其 elision rate 不可与 SafeFFI/RustSan 直接比较（来源：Figure 5；正文，Section 7.3）。

排除 standard library 后，SafeFFI 平均保留 18.69% checks，单个 crates 范围从 5.89% (num-integer) 到 42.75% (indexmap)，作者认为平均 elision rate 与包含 standard library 的情况一致（来源：Figure 5；正文，Section 7.3）。

#### Run-time Performance

Figure 6 评估 ASan、SafeFFI、RustSan、ERASan 相对 uninstrumented binary 的 run-time overhead，并加入 ASan Base 作为 100% elidable checks disabled 的下界。SafeFFI toolchain 上，ASan Base 平均 overhead 为 2.10×，ASan instrumentation 后平均为 2.71×、median 2.78×；SafeFFI 将平均 overhead 降到 2.44×、median 2.45×（来源：Figure 6；正文，Section 7.3）。

SafeFFI 对 regex 和 num-integer 等 crates 无法改善 runtime，原因包括 hot paths 差异，以及 SafeFFI 的 cast checks 需要验证整个 pointed-to object 的 ASan shadow memory，而被 elide 的原始 checks 可能只验证实际 access size。Heap checks 对 runtime 影响较小，因为 Free-During-Scope 检查只需检查 allocated object 的第一个 byte；尽管 heap checks 占所有 remaining checks 的 39.00%，SafeFFI 与 SafeFFI without Heap Checks 在 Figure 6 中差距较小（来源：Figure 6；正文，Section 7.3）。

RustSan toolchain 上 ASan 平均 overhead 为 3.22×、median 2.94×；ERASan toolchain 上 ASan 平均 overhead 为 3.48×、median 3.42×。RustSan 将 runtime 降至平均 2.63×、median 2.58×；ERASan 降至平均 2.80×、median 2.81×。以 vanilla ASan 与 ASan Base 的差值作为 instrumentation overhead，ERASan 接近下界，平均 remaining instrumentation overhead 为 17.20%，RustSan 为 19.86%，SafeFFI 为 53.04%；但作者强调 ERASan 的结果伴随 false negatives，而 RustSan 的较好 runtime 部分来自 whole-function instrumentation suppression 和 redzone optimization，代价是 impractical compile-time overhead（来源：Figure 6；正文，Section 7.3）。

#### ARM and HWASan

ARM/AARCH64 实验在 Mac Studio M2 Ultra、24 ARMv8 cores、192 GB RAM、Ubuntu 20.04 Docker on ASAHI Linux 6.12.0 上运行。Figure 7 比较 ASan/HWASan 与 SafeFFI。ARM 上 SafeFFI 将 ASan overhead 从平均 3.40× 降到 3.16×，median 从 3.35× 到 3.24×；对 HWASan 效果更明显，将 overhead 从平均 3.18× 降到 2.29×，median 从 3.06× 到 2.20×（来源：Figure 7；正文，Section 7.3）。

作者解释，ASan 的 base overhead 很大部分来自 metadata maintenance 和 redzone poison/unpoison，而非 load/store checks；HWASan 中 load/store checks 对 runtime 影响更大，因此 SafeFFI 的 check elision 对 HWASan 更有效（来源：Figure 7；正文，Section 7.3）。

### 7.4 Robustness in MLA Scenarios

正确性和有效性实验已经包含真实 MLAs，例如 bat 依赖 libgit2、rusqlite 对应 CVE-2021-45713 且依赖 libsqlite3、xcb 对应 RUSTSEC-2020-0097 且依赖 libxcb。作者未观察到 FFI-related compilation issues 或 false positives/false negatives，因此认为 SafeFFI 在 MLA 场景按设计工作（来源：正文，Section 7.4）。

作者还构造了系统化 minimal FFI test cases，覆盖 allocation 来源，包括 Global、C stack/heap、Rust stack/heap；deallocation 来源，包括 Global、C stack/heap、Rust stack/heap；pointer invalidation，包括 pointer arithmetic、deallocation、invalid pointer crafting 或 benign no invalidation；以及 pointer casts、invalidations、dereferences 的 control-flow permutations。最终评估 45 个 distinct test cases，其中 35 个有 vulnerabilities、10 个无 vulnerabilities；SafeFFI 在这些测试中没有 false positives 或 false negatives（来源：正文，Section 7.4）。

### 7.5 Compile-Time Performance

Figure 8 显示 compile-time overhead。RustSan 和 ERASan 需要 single compilation unit，因此作者也测量了该 modified build process 的额外开销：小 crates 上通常 2.28× 到 2.39×，大 crates 最高 5.30×。SafeFFI 可用于默认 multi-compilation-unit build process，因此不承担这一项开销（来源：Figure 8；正文，Section 7.5）。

在 SafeFFI toolchain 上，ASan compile-time overhead 平均 1.38×、median 1.34×；SafeFFI 增至平均 2.01×，最大为 ripgrep 上 3.25×。去掉 Free-During-Scope heap checks 的 SafeFFI 平均为 1.49×，说明 call graph analysis 只增加 moderate overhead。RustSan 平均 compile-time overhead 为 5.91×、median 4.87×，outliers 最高 53.21×；ERASan 平均 73.05×、median 51.69×，outliers 最高 701.83×（来源：Figure 8；正文，Section 7.5）。

内存消耗方面，SafeFFI 平均 1.04×、最大 1.07×；RustSan 平均 5.92×、最大 54.91×；ERASan 平均 12.70×、最大 153.37×。作者结论是 SafeFFI 相比 state of the art 在 compile-time scalability 上优势明显，更适合 larger software projects（来源：正文，Section 7.5）。

## 8. Related Work

### Run-time Check Reduction for Rust

Rust for Morello 在 CHERI architecture 上运行 Rust，尝试依赖硬件 memory safety 省略软件 bounds checks，但收益有限。RustSan 和 ERASan 与 SafeFFI 目标相似，都是减少 Rust 中 ASan overhead；它们在 lowering 到 LLVM IR 时标注 raw pointer types，再用 SVF 做 whole-program points-to analysis，保留可能 alias raw pointers 的 ASan checks。

SafeFFI 与 RustSan/ERASan 的关键区别是 conservative local reasoning：当 pointer type unknown 时 SafeFFI 视为 raw 并保留 checks；而 RustSan/ERASan 依赖 points-to set 是否包含 raw pointer，遗漏 raw pointer annotations 或 alias analysis 不精确可能导致 false negatives。RustSan/ERASan 还要求将 dependencies 和 standard library 的 LLVM IR 合并进单个 monolithic compilation unit，带来 Section 7.5 展示的高 compile-time overhead（来源：正文，Section 8；Figure 8）。

### General Sanitizer Optimizations

C/C++ 中已有 ASAP、loop bounds-check hoisting、ASan--、SanRazor 等 sanitizer optimization 方法，有些通过删除 hot paths checks 换性能，有些用 static/dynamic analysis 减少 redundant checks。作者认为这些方法与 SafeFFI 互补，可用于 Rust raw pointers 或 MLA 的 C/C++ 部分（来源：正文，Section 8）。

### Run-time Isolation for Rust

Sandcrust、Fidelius Charm、XRust 等隔离 safe Rust 与 unsafe code；TRust、PRKUSafe 和相关工作使用 Intel MPK；Galeed、Omniglot 针对 cross-language attacks 依赖硬件 in-process isolation。作者认为这些隔离方法主要限制 unsafe code 漏洞向 safe Rust 扩散，而 SafeFFI 试图在边界处发现并阻止 memory vulnerabilities，并且不需要 source 或 OS changes（来源：正文，Section 8）。

### Static and Dynamic Analyzers for Memory Safety in Rust

MIRChecker、Rudra、Yuga、SafeDrop 等使用 static analysis 检测 Rust memory bugs；FFIChecker 和 CRust 关注 FFI safety。这些方法可能有 false positives 和 compile-time overhead。Miri 是动态解释器式 Rust analysis，可精确跟踪 pointer provenance，但只解释 Rust MIR，不适合 MLAs；MiriLLI 尝试桥接 Miri 与 LLVM IR interpreter，但解释执行比 native execution 慢数个数量级。SafeFFI 则基于 sanitizer native instrumentation，在保持较高精度的同时降低 Rust code 上的 sanitizer overhead（来源：正文，Section 8）。

## 9. Conclusion

论文提出 SafeFFI：在 Rust programs 和 MLAs 中将 sanitizer checks hoist 到 raw-to-safe pointer casts 等 unsafe/safe 边界，用 function-local reasoning 和 compositional deallocation analysis 替代 whole-program points-to analysis。其设计保守、模块化，可适配 ASan/HWASan，未来也可能适配 SoftboundCETS 等更强 sanitizer（来源：正文，Section 9）。

实验显示 SafeFFI 将 popular Rust libraries 的 sanitizer checks 总量减少 72.02% 到 79.63%，ASan 平均 run-time overhead 从 2.71× 降至 2.44×，HWASan 从 3.18× 降至 2.29×；在 existing real-world vulnerabilities 数据集上，SafeFFI 检测到底层 sanitizer 能检测的相同 violations，并通过在 safe/unsafe 边界附近提前失败改善 debugging（来源：正文，Section 9；Figure 5、Figure 6、Figure 7；Table 1）。

## Ethical Considerations

作者认为 SafeFFI 与底层 memory sanitizers 一样主要是 defensive tool，用于 software hardening 和 bug finding，但也可能 dual use：开发者可更早发现和修复漏洞；攻击者也可 instrument open-source software 寻找可利用漏洞；用户则受益于开发阶段漏洞修复或 production sanitizer deployment 带来的更高攻击难度。论文使用的所有漏洞均已公开，作者未尝试发现新漏洞（来源：正文，Ethical Considerations）。

## Open Science

作者表示将发布 SafeFFI prototype 用于 artifact evaluation，包括 rustc 和 LLVM 修改、test sets、benchmarks、build/run scripts 以及 raw evaluation data。Artifact 可通过 Zenodo 获取，项目仓库计划托管于 GitHub `https://github.com/SafeFFI/`（来源：正文，Open Science）。