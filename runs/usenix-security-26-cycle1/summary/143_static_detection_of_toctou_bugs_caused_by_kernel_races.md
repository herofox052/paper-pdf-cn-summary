## 总体概括

这篇文章的大致领域是 OS kernel 静态漏洞检测，聚焦 TOCTOU (Time Of Check to Time Of Use, CWE-367) bug 中由 kernel-space race 引发的一类，即 KRT bug。

它要解决的问题是：现有 double-fetch、lacking-recheck、unsafe hardware access、data race 检测方法能覆盖 URT/HRT 或部分 race，但缺少系统性检测“shared variable 的 check-use atomicity 被破坏”这一 KRT bug 的方法。作者对 2020 年 8 月到 2025 年 7 月的 Linux kernel patch 做经验研究，发现 203 个 TOCTOU 修复 patch 中 138 个、即 68.0% 属于 KRT bug，且 KRT bug 平均在内核中存在超过 5 年，说明 kernel race 是 kernel TOCTOU 的主要根因之一（来源：Table 1，正文 Section 2.2）。

作者提出 KERAT，这是一个基于 LLVM/Clang 的 static analysis 系统。核心思想是从 kernel code 中自动挖掘 atomicity rules：某个 shared data field 的 check-use 操作应由哪个 lock field 一起保护；再用 finite state machines (FSMs) 检查违反这些规则的危险 lock/check/use 序列。KERAT 的两个关键技术是 atomicity-rule mining method 和 state-based validation strategy（来源：Figure 1，Section 4）。

实验中，KERAT 检查 Linux-5.16、Linux-6.8 和 FreeBSD-14.1，共分析 49.3K 个源文件、31.1M 行代码，挖掘 4.2K 条 atomicity rules，发现 671 个 real KRT bugs，false positive rate 为 18.7%。在 Linux-6.8 和 FreeBSD-14.1 上共发现 351 个 real bugs，其中 287 个被判定为 harmful，65 个已被 kernel developers 确认，10 个获得 CVE IDs（来源：Table 5，正文 Section 6.1）。

## 1 Introduction

论文首先说明 TOCTOU bug 的危险性：变量在 check 和 use 之间被修改，会让攻击者用安全值通过检查，再在使用前替换为恶意值，触发 buffer overflow、division by zero、system crash、privilege escalation 等问题。作者将 kernel TOCTOU 按 race 来源分成三类：User-space race TOCTOU (URT)、Hardware-I/O race TOCTOU (HRT)、Kernel-space race TOCTOU (KRT)。

文章强调 KRT bug 的特殊性：它不是简单的数据竞争，而是 check-use pair 的 atomicity violation。即使每次单独访问 shared variable 都被 lock 保护，只要 check 和 use 分处两个 critical sections，中间仍有 TOCTOU window，另一个 kernel thread 可修改该变量。由此提出两个挑战：如何挖掘 atomicity rules，以及如何用这些 rules 检测多种危险 lock/check/use 模式（来源：Section 1）。

KERAT 的整体 workflow 是：输入 OS kernel source code，先进行 atomicity-rule mining，得到 atomicity rules；再执行 state-based validation，输出 KRT bugs（来源：Figure 1）。

## 2 Background and Motivation

### 2.1 TOCTOU Bugs in OS Kernels

作者用 Figure 2 展示三类 kernel TOCTOU bug。URT bug 来自 user space 与 kernel space 的数据交换，例如 user data 第一次 copy 后被检查，第二次 copy 后直接使用，攻击者可在两次 copy 之间修改 user-space data。HRT bug 来自 hardware I/O 与 kernel space 的数据交换，例如 DMA buffer 或 mapped I/O 中的字段在 check 后被不可信硬件修改。KRT bug 来自多个 kernel threads 对 shared variable 的并发访问：一个 thread check 后 use，另一个 thread 在中间修改变量，可能导致 null-pointer dereference 等后果（来源：Figure 2，Section 2.1）。

### 2.2 Study of Linux Kernel TOCTOU Patches

作者从 2020 年 8 月到 2025 年 7 月的 300K+ Linux patches 中，用 “TOCTOU/time-of-check”、double-fetch 相关词和 invalid-check/recheck 相关词筛选出 860 个候选 patch，并人工确认其中 203 个确实修复 TOCTOU bugs。分类结果为：URT 42 个，占 20.7%；HRT 23 个，占 11.3%；KRT 138 个，占 68.0%（来源：Table 1）。

这一研究还发现 KRT bug 在内核中的平均存活时间超过 5 年，说明这类 bug 难以被现有开发和测试流程发现，也支撑了论文针对 KRT bug 设计专门静态检测方法的动机（来源：正文，Section 2.2）。

### 2.3 Static Analysis of TOCTOU Detection and Concurrency Checking in OS Kernels

作者比较了六类相关 static approaches：double-fetch detection、lacking-recheck detection、unsafe DMA/mapped-I/O access detection、data race detection。Wang et al.、DEADLINE、LRSan、SADA 主要忽略 kernel concurrency 和 shared variables，因此不能有效检测 KRT bug；LR-Miner 和 CPALockator 关注 data race，但忽略 check-use atomicity，因此会漏掉很多 atomicity violation 型 KRT bug（来源：Table 2）。

## 3 Basic Idea and Challenges

KRT bug 的本质是 shared variable 的 check-use 操作未被同一个 lock 作为一个整体保护。因此，检测目标不是“每次访问是否加锁”，而是“check-use pair 是否满足 atomicity rule”。

作者指出两个核心挑战。C1 是如何挖掘 atomicity rules，即哪个 lock 应保护哪个 shared variable 的 check-use 操作。LR-Miner 的 locking rule 只要求每次访问被 lock 保护，不能保证 check-use atomicity。C2 是如何有效验证 atomicity rules，因为 KRT bug 不只有一种模式，而涉及 lock、unlock、check、use 的多种排列组合；同时 kernel codebase 很大、指针和数据结构复杂，要求分析兼顾准确性与效率（来源：Section 3）。

## 4 Key Techniques

### 4.1 Atomicity-Rule Mining Method

作者认为不能直接复用 LR-Miner 的 statistical locking-rule mining。第一，locking rule 只保护单次访问，不能保证 check-use pair 原子性。Figure 3 中每次访问 `dev->state` 都被 `dev->lock` 保护，但 check 和 use 分属两个 critical sections，中间仍可被另一个 thread 修改，因此仍是 KRT bug（来源：Figure 3）。

第二，统计式 mining 会被 intentional reads 影响。Figure 4 中 `info->xmit_cnt` 存在大量出于性能考虑的未加锁 read，使 lock-protection proportion 降低，导致 LR-Miner 漏掉真实 atomicity rule；但 `mxser_put_char` 中 check 后再加锁 use，仍会产生 TOCTOU bug（来源：Figure 4）。

KERAT 的 atomicity-rule mining 包括两步。S1 是 checked-field identification：通过 flow-sensitive、inter-procedural analysis，识别 conditional statements 中可能作为 security checks 的 data fields，并利用 field graph 处理嵌套结构体与 access path。Figure 5 展示了在 `mxser` driver 中识别 `info->xmit_cnt`、`tty->flow.stopped`、`info->board->must_hwid` 等 checked fields 的过程（来源：Figure 5）。

S2 是 atomicity-rule mining：对每个 checked field，检查它的 modification 是否总由某个 lock field 保护。若是，则挖掘出规则 `<APvar, APlock>`，表示该 field 的 check-use 操作应一起受该 lock 保护。Figure 6 给出算法；Figure 7 显示 `tty->hw_stopped` 因存在未被 `info->slock` 保护的修改路径而不生成规则，而 `info->xmit_cnt` 的修改总由 `info->slock` 保护，因此生成 `<info.xmit_cnt, info.slock>`（来源：Figure 6，Figure 7）。

### 4.2 State-Based Validation Strategy

KERAT 将 lock/check/use 组合归纳为一个 safe pattern 和四个 dangerous patterns。SafePat1 是 lock 后 check 和 use，再 unlock。DanPat1 是 check 和 use 都未被 lock 保护；DanPat2 是 use 被保护但 check 未保护；DanPat3 是 check 被保护但 use 未保护；DanPat4 是 check 和 use 分别被 lock 保护但不在同一个 critical section 内（来源：Figure 8）。

为检测这些模式，作者构建两个 finite state machines：`FSMKRT1` 检测 DanPat1 和 DanPat2，`FSMKRT2` 检测 DanPat3 和 DanPat4。FSM 的输入符号为 `lock`、`unlock`、`check`、`use`，当状态到达 `SKRT` 时报告潜在 KRT bug（来源：Table 3）。

KERAT 还处理 alias relationships 和 inter-procedural analysis。它用 field graph 识别 lock/data field 的 alias set，并以 alias set 为粒度维护状态，减少因局部变量别名造成的 false positives/false negatives。跨函数分析中，KERAT 为函数生成 summary，记录有序的 `<operation, AP>` 列表，在 call site 直接实例化 summary，避免重复分析（来源：Section 4.2）。

Figure 9 展示了 KERAT 如何利用 `<info.xmit_cnt, info.slock>` 规则检测 Figure 4 中的 bug：状态序列为 check、lock、use，触发 `FSMKRT1` 的 buggy state `SKRT`（来源：Figure 9）。

## 5 KERAT Approach

KERAT 基于 Clang/LLVM 实现，约 12K 行 C++ 代码，分析 kernel LLVM bytecode。架构包含三个 phase（来源：Figure 10，Section 5）。

Phase 1 是 code compilation：Clang 将 kernel source files 编译为 LLVM bytecode，function analyzer 收集函数名和函数体位置，用于后续 inter-procedural analysis。Phase 2 是 atomicity-rule mining：rule miner 使用 Section 4.1 的方法挖掘 atomicity rules，并引入 virtual root node 来处理 global locks 和 global variables。Phase 3 是 KRT bug detection：bug detector 使用 Section 4.2 的 FSM validation 检测 rule violations，并用 Z3 检查 code-path feasibility，同时忽略 `probe`、`remove` 等 module initialization/removal functions，因为这些函数执行时通常无并发（来源：Figure 10，Section 5）。

## 6 Evaluation

实验对象为 Linux-5.16、Linux-6.8 和 FreeBSD-14.1。Linux-6.8 与 FreeBSD-14.1 是 KERAT 实现时的 latest minor release versions；Linux-5.16 用于验证是否能发现已知 bug。Linux-5.16 有 30.7K 个 C source files、15.9M LOC；Linux-6.8 有 33.7K 个 C source files、17.8M LOC；FreeBSD-14.1 有 19.9K 个 C source files、9.3M LOC（来源：Table 4）。

实验环境是 16 核 Intel Xeon CPU@2.10GHz、128GB memory 的 x86-64 PC。Linux 使用 `allyesconfig`，FreeBSD 使用默认 `GENERIC` configuration（来源：Section 6）。

### 6.1 Bug Detection

KERAT 总共分析 49.3K 个源文件、31.1M LOC，耗时少于 57 小时；未分析的文件主要是未被对应 configuration 启用。它识别超过 283K 个 checked data fields，挖掘 4.2K 条 atomicity rules，处理 2.5M 次 FSM state transitions，发现 825 个候选 KRT bugs，经人工确认其中 671 个是真实 bugs，false positive rate 为 18.7%（来源：Table 5，Section 6.1）。

分系统看，Linux-5.16 发现 320/392 个 real/all bugs，Linux-6.8 发现 315/388 个，FreeBSD-14.1 发现 36/45 个。Linux-5.16 的 320 个 real bugs 中，76 个已在 Linux-6.8 中被修复；Linux-6.8 的 315 个 real bugs 中，244 个继承自 Linux-5.16，71 个来自新开发代码（来源：Table 5，Section 6.1）。

Bug 特征方面，671 个 real KRT bugs 中 78% 位于 drivers，其余位于 sound subsystem、filesystems、network modules；15% 的 bug 在 check 和 use 之间跨越多个 function calls；use 操作类型中 65% 是 variable reads，30% 是 dereferences，5% 是 writes（来源：正文，Section 6.1）。

安全影响方面，671 个 real bugs 中 122 个被认为无安全影响，549 个 harmful。harmful bugs 包括 memory corruption 167 个、system crash 187 个、undefined behavior 112 个、logic error 83 个；其中 Linux-6.8 分别为 86、84、51、37 个，FreeBSD-14.1 分别为 9、10、6、4 个（来源：Figure 11，正文 Section 6.1）。

对 Linux-6.8 和 FreeBSD-14.1 的 287 个 harmful KRT bugs，作者已报告给 kernel developers；65 个被确认，21 个 patches 修复 36 个 bugs 已被合入，55 个 confirmed bugs 已被修复，10 个 confirmed bugs 获得 CVE IDs（来源：正文，Section 6.1）。

### 6.2 False Positives and Negatives

KERAT 在三个 OS kernels 上仍报告了 154 个 false bugs。主要原因包括：76 个来自 lock over protection，即某些字段总是随真正保护目标一起加锁修改，KERAT 误挖 atomicity rule；40 个来自 redundant variable checks，例如 free null pointer 本身安全；38 个来自复杂情况，包括 multiple nested loops 和 non-constant index 的 array element accesses（来源：Section 6.2）。

False negatives 主要有两类：KERAT 只在 data field modification 总由 lock field 保护时挖掘规则，因此会漏掉 wait queues、reference counts 等 non-lock synchronization primitives 相关 bug；同时它未处理 `atomic_set` 等 atomic variable modification functions/macros，因此漏掉 atomic variables 相关 KRT bugs（来源：Section 6.2）。

### 6.3 Case Studies of the Found KRT Bugs

作者展示三个已确认 case。第一个是 Linux SCSI driver 中的 memory corruption：Thread1 检查 `ctxp->rqb_buffer` 非空后，Thread2 将其置空并释放 buffer，Thread1 随后使用旧指针成员，导致 use-after-free，可被利用进行 data buffer corruption 和 malicious data injection（来源：Figure 12(a)，Section 6.3）。

第二个是 FreeBSD LAGG network module 中的 system crash：Thread1 检查 `sc->sc_proto` 非 `PROTO_NONE`，Thread2 调用 `lagg_proto_detach` 将其清为 `PROTO_NONE`，Thread1 随后访问 `lagg_protos[sc->sc_proto]->pr_start`，导致 null-pointer dereference 和 denial of service（来源：Figure 12(b)，Section 6.3）。

第三个是 Linux HWMON driver 中的 undefined behavior：Thread1 检查 `data->fan_source[chan]` 不是 `SOURCE_INVALID`，Thread2 将其设为 `0xff`，Thread1 随后把该值作为 unsigned integer `1` 的 bit shifting length，超过整数长度，引发 undefined behavior，可干扰 driver execution 并造成 denial of service（来源：Figure 12(c)，Section 6.3）。

### 6.4 Comparison Experiment

由于此前没有专门的 KRT bug static detector，作者选择 LRSan、CPALockator、LR-Miner 比较。实验对象为 Linux-5.16，因为 LRSan 和 CPALockator 在 Linux-6.8、FreeBSD-14.1 上会产生大量 fatal errors（来源：Section 6.4）。

结果显示，LRSan 报告 3,652 个 bugs，作者随机检查 300 个，只确认 3 个 real bugs，且 0 个 real KRT bugs；CPALockator 报告 773 个 bugs，确认 23 个 real bugs，其中 5 个 real KRT bugs；LR-Miner 报告 373 个 bugs，确认 257 个 real bugs，其中 12 个 real KRT bugs；KERAT 报告 392 个 bugs，确认 320 个 real bugs，全部 320 个均为 real KRT bugs。耗时分别为 LRSan 5h21m、CPALockator 132h21m、LR-Miner 17h24m、KERAT 21h03m（来源：Table 6）。

作者认为 KERAT 优势来自三点：相比 LRSan，它考虑 kernel concurrency；相比 CPALockator，它通过 mined atomicity rules 降低并发分析复杂度；相比 LR-Miner，它检测 check-use pair 的 atomicity，而不是单次访问的 locking rule，并避免统计式 mining 被 intentional unlocked reads 干扰（来源：Section 6.4）。

## 7 Discussion

作者指出，攻击者如果掌握 KRT bug 的代码位置，可构造 workloads 触发 race，并利用 TOCTOU windows 将其转化为 use-after-free、buffer overflow 等 deterministic vulnerabilities；已有研究表明可通过扩大 race window 提升 exploitability（来源：Section 7）。

局限性方面，KERAT 仍有 false positives，主要来自 lock over protection 和 redundant checks；仍有 false negatives，主要来自 non-lock synchronization primitives 和 atomic variable accesses。未来工作包括降低 false positives、支持特殊同步操作、自动或半自动生成 PoC inputs 以复现 bug、自动 patch generation，以及借助 LLM 辅助 bug report analysis（来源：Section 7）。

## 8 Related Work

作者将相关工作分为三类。第一类是 TOCTOU detection，包括 user-level applications、file operations、Intel SGX，以及 kernel double-fetch、lacking-recheck、unsafe hardware access 检测；这些工作通常不处理 kernel concurrency，因此无法系统检测 KRT bug。第二类是 TOCTOU attacks and defenses，包括 remote attestation、IoT、file operation、SGX、compiler-introduced double-fetch，以及 kernel double-fetch/DMA/race exploitability。第三类是 kernel concurrency analysis，包括 dynamic fuzzing/sanitizer 与 static data race/deadlock/use-after-free/multi-variable bug 检测；这些方法通常不验证 shared variable check-use atomicity（来源：Section 8）。

## 9 Conclusion

论文结论是：kernel race 是 kernel TOCTOU bug 的最常见根因之一，但此前缺少针对 KRT bug 的系统性 static analysis。KERAT 通过 atomicity-rule mining 确定哪个 lock 应保护哪个 shared variable 的 check-use 操作，再用 FSM-based state validation 检测 rule violations。作者在 Linux-6.8 和 FreeBSD-14.1 上发现 351 个 real bugs，其中 65 个已被确认（来源：Section 9）。

## Ethical Considerations

作者说明其工作只对公开 Linux/FreeBSD source code 做 offline static analysis，不运行 test cases、不发布 PoCs、不生成 exploitation code。发现的 bugs 按 Linux 和 FreeBSD 的 reporting/disclosure process 报告给 developers，并协助修复。作者认为潜在危害主要来自攻击者研究 bug reports 和 patches 构造 exploit，但这类风险可通过 patch release 和 kernel update 缓解；总体上，公开该研究有助于促使社区重视并修复 KRT bugs（来源：Ethical Considerations）。

## Open Science

作者提供了 KERAT artifact，包含 source code、executable binary 和 usage instructions，artifact DOI 为 `10.5281/zenodo.17898451`（来源：Open Science）。