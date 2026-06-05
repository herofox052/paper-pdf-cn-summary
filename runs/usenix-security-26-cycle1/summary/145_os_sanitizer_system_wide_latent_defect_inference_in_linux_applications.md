## 总体概括

这篇文章的大致领域是 Linux system-wide dynamic testing、eBPF-based observability 和 software defect inference。它要解决的问题是：传统 dynamic testing 多数依赖“触发 failure/fault 的测试样例”，但很多 latent defects 只会在特定上下文、权限边界、文件系统环境或下游使用方式中暴露；作者希望判断能否仅从 benign runtime behavior 推断软件“可能存在 defect”。

研究动机是，静态分析中的 code smells 能在没有失败样例时提示潜在设计问题，而 eBPF 具备跨 user space / kernel space 的细粒度运行时观测能力，适合把这种“从上下文推断 defect”的思想迁移到 dynamic testing。作者提出 prototype 系统 OS-Sanitizer，用一组 eBPF programs / passes 监控 Linux 应用的系统交互、库 API 使用、文件系统环境风险和内存操作模式，并在可疑行为出现时生成带 stacktrace 的 report。

重要成果包括：OS-Sanitizer 直接发现了 12 个 widely-used software projects 中的 defects，并通过进一步调查 code smells 又发现 30 多个额外 defects；总体识别超过 40 个 issues，其中包括 severe vulnerabilities，影响 Golang、Docker、Firefox、PCRE2、dotconf 等软件（来源：Abstract；正文，Section 1；Table 5）。性能方面，除高频 userspace memory-manipulating functions 外，多数 eBPF passes 在真实 benchmark 中影响较小；长期部署在开发者桌面上一个月也被作者认为可行（来源：Section 6.2；Section 6.4；Table 3）。论文的核心结论是：dynamic defect inference 是可行且有效的，但 false positive 的定义、报告聚合、上下文依赖 defect 的责任归属仍然是开放问题。

## 1. Introduction

作者首先区分传统 dynamic testing 和本文关注的 dynamic defect inference。传统 dynamic testing 通常通过运行程序并观察是否产生 failure 来验证行为；而许多 static analysis tools 则会基于代码上下文推断“可能有 defect”的区域，即使没有对应 failure。本文主张，同样的思想可以应用到 runtime：通过运行时事件上下文推断 latent defect，而不是只检测已经发生的 fault。

论文认为 eBPF 适合承担这一角色，因为它可以在 Linux 中观察 user space 和 kernel space 事件，并在 kernel 内执行小程序处理上下文。OS-Sanitizer 将常见 defect 的 runtime heuristics 编码为 eBPF passes，试图把 static testing 中的 code smells 概念扩展到 runtime observation。

作者声称 OS-Sanitizer 在 Golang、Docker、Firefox 等广泛使用的软件中直接发现 12 个 defects，并通过进一步调查 OS-Sanitizer 报告的 code smells 发现 30 多个额外 defects；这些问题包括削弱 security mitigations 的设计缺陷和明显漏洞（来源：正文，Section 1）。论文贡献包括：实现 OS-Sanitizer prototype；从 performance、complexity、maintainability、usage 角度系统评估 eBPF defect inference；展示真实 case studies 及其 ecosystem implications（来源：正文，Section 1）。

## 2. Motivating Example

本节用 Go 程序调用 `os.RemoveAll` 删除路径作为动机案例。表面上，Listing 1 中的程序类似 `rm -rf`，并不显然有漏洞；但 Go 在 2024 年 5 月前的 `os.RemoveAll` 实现会先检查路径是否目录，再打开该路径递归删除。如果文件在 check 和 open 之间从目录变为 symbolic link，就可能触发 TOCTOU 问题（来源：Listing 1；Listing 2；正文，Section 2）。

Figure 1 展示了一个目录结构和路径解析场景，其中 attacker-controlled components 可能位于路径中间。作者给出四个 scenario：在纯 root-owned 且无并发修改环境中行为可能安全；若 Bob 可修改中间目录或 symlink，则可 redirect deletion；若路径解析穿过 Bob-controlled subtree，即使没有 TOCTOU 也可能被重定向；若 Bob-owned executable 被 Alice 以 root 执行，则 Bob 可替换可执行文件导致 root 执行任意代码（来源：Figure 1；正文，Section 2）。

该例子的核心论点是：不遵守 best practices 的代码在原始上下文中可能看似安全，但在下游使用或权限边界变化时会变成严重漏洞。OS-Sanitizer 目标正是发现这种 contextually vulnerable behavior、subtle misuse 和 misconfiguration。

## 3. Background and Related Work

### 3.1 Terminology

作者定义了本文使用的软件测试术语：error 是 developer 或 user 的错误；defect 是源代码中的问题；fault 是程序进入不期望行为；failure 是 fault 造成 invalid state 或违反保证；code smell 则是通常指向设计、维护性或最佳实践问题的模式。本文将 code smell 扩展为 runtime behavioral smell，用来提示 latent defect 或未来上下文中的风险。

### 3.2 Related Work in Dynamic Defect Inference

作者指出，先前很多工具并不直接做 defect inference，而是增强 fault detection 或 mitigation；真正从 benign behavior 推断 defect 的工作较少。

#### 3.2.1 Program-Level Inference

Compiler sanitizers 如 Address Sanitizer、Memory Sanitizer、Undefined Behavior Sanitizer、Thread Sanitizer 等通常需要编译期 instrumentation，并多用于测试环境或特定语言。CFI、FORTIFY、stack canaries 等也可被看作在运行时发现或缓解特定错误模式。DYNAMICS 和 Kumar/Chhabra 的工作更接近 code smell inference，但关注 Android 或 object-oriented code smells，范围较窄。

#### 3.2.2 Interprocedural Inference

SystemSan 等工具通过拦截程序间信息流来检测 command injection 等问题。这类工具不局限于单一语言，但通常关注特定攻击模式，且多在 fault 或攻击条件更明显时工作。OS-Sanitizer 与其不同之处在于系统级收集 runtime context，并以 heuristics 推断多类 latent defects。

#### 3.2.3 OS-Integrated Inference

SELinux、seccomp、kernel modules、Linux Security Modules 等可在 OS 层限制或监控行为，但主要目标通常是 mitigation 或 defense，而非 testing。作者认为，OS-level inference 很有潜力，但现有工具要么难部署维护，要么不适合系统级、可组合的 defect inference。

#### 3.2.4 Runtime Predictive Analysis

Runtime predictive analysis 试图通过运行轨迹预测尚未实际 manifest 的 defect，例如 jPredictor、UFO、Thread Sanitizer 对 concurrency bugs 的检测。OS-Sanitizer 与这些工作的共同点是从 benign execution 预测潜在问题，但它更泛化到多种 bug classes，并采取 system-level perspective。

### 3.3 eBPF

eBPF 是 Linux 中可通过 `bpf()` syscall 访问的子系统，可在预定义 attachment points 动态加载小程序，用于 networking、observability、tracing 和 security。本文主要使用三类 attachment：`uprobes/uretprobes` 监控 userspace functions，`fprobes/fretprobes` 监控 kernel functions，LSM eBPF programs 介入 security-relevant operations。eBPF maps 允许不同 eBPF programs 和 attachment types 之间共享状态，因此 OS-Sanitizer 可以在多个 runtime events 间累积上下文并最终生成报告。

## 4. Defect Inference with eBPF

本节介绍 OS-Sanitizer 如何用 eBPF 推断 Linux userspace applications 中的 defects。作者先用 `intercept_path` pass 展示具体设计，再概括所有 passes，并讨论 eBPF 相比其他工具的适用性。

### 4.1 Example Pass: intercept_path

`intercept_path` 用于检测路径遍历过程中是否存在可被 attacker intercept 或 redirect 的中间组件。OS-Sanitizer 为该 pass 附加 6 个 eBPF programs 到不同 kernel functions：`filp_open_fentry` 记录原始 userspace path pointer，`filp_open_fexit` 清理状态，`openat_fentry` 在 path traversal 前清空旧信息，`inode_perm_lsm` 在 `link_path_walk` 中累积可修改路径组件的 users/groups，`may_open_fentry` 记录访问权限，`open_perm_fentry` 在 `security_file_open` 中获得 canonicalized path 并条件性报告（来源：Figure 2；正文，Section 4.1）。

这个例子说明 OS-Sanitizer pass 的通用设计流程：先确定需要收集的信息，再找到对应 kernel/user events，使用 eBPF maps 累积上下文，最后由 reporting program 判断是否可疑并发送 report。

#### 4.1.1 Example Report

Listing 3 展示了 `intercept_path` 对 Section 2 Scenario 2 的报告。报告包含可疑访问描述、相关 users、访问权限、stacktrace 和 severity。severity 在 userspace launcher 中设置；例如 read/write 类路径拦截风险为 `warning`，execute 类风险为 `error`，TOCTOU pattern 可设为 `info`，以便用户按风险过滤报告（来源：Listing 3；正文，Section 4.1.1）。

### 4.2 eBPF Passes

OS-Sanitizer 每类 defect 对应一个 pass。每个 pass 中的 programs 有四种功能：report suspicious code regions、enrich report context、cleanup outdated context、filter known false positives。作者实现的 passes 总计约 2.8k 行 Rust code（来源：正文，Section 4.2）。

第一类是 Fault-Prone System Interactions，包括 `access`、`fixed_mmap`、`rwx_mem`，用于发现与 kernel 交互中的潜在错误模式。第二类是 Fault-Prone Library Usage，包括 `filep_unlocked`、`gets`、`snprintf`、`printf_mut`、`system_mut`、`system_abs`，用于发现 C/library API misuse。第三类是 Environmental Defects，包括 `sec_file_open` 和 `intercept_path`，关注文件权限、路径中间组件权限等由执行环境诱发的问题。第四类是 Unsafe Memory-Manipulating Function Usage，包括 `memcpy`、`strcpy`、`strncpy`、`sprintf`，用 heuristics 检查可能的 unsafe memory manipulation。

### 4.3 Prototype Infrastructure

OS-Sanitizer 的 launcher 负责 attach eBPF programs、接收 reports、格式化输出，并通常作为 systemd unit 在后台持续运行。report processing 分为 5 个阶段：deserialization、stacktrace mapping、filtering、reporting、symbolization。symbolizer 会把 executable offsets 映射到 source code locations，但由于成本较高，不持续在线执行。launcher 约 2.5k 行 Rust code（来源：正文，Section 4.3）。

### 4.4 eBPF vs. Other Tools

作者比较 static analysis、compiler instrumentation、userspace interception、kernel monitoring、strace、ptrace、ltrace、seccomp、Falco 和 eBPF 对各 passes 的实现能力。Table 1 显示，eBPF 对 15 个 passes 均可实现或可在限制下实现，而其他工具常因缺少系统级状态、无法跨进程扩展、不能持久化上下文、不能监控 userspace behavior 或 race-prone 等原因受限（来源：Table 1）。

作者特别强调 TOCTOU detection：静态工具可能发现 race-prone calls，但无法可靠判断运行上下文；传统动态工具往往需要 kernel modification、syscall interposition 或 sandbox filesystem。eBPF 能在原始 path traversal 期间观察权限与路径解析状态，因此更适合检测 `access`、`sec_file_open`、`intercept_path` 这类问题。

## 5. Limitations

本节讨论 eBPF 和 OS-Sanitizer 的硬限制与软限制。

### 5.1 Hard Limits

eBPF 是 dynamic tool，不能替代 static analysis。它可以监控任何语言程序的 system interactions，但无法 attach 到不以 native executable 为编译目标的语言 API，例如 Java API misuse；这类语言层问题需要其他 dynamic inference 策略。另一个硬限制是 eBPF verifier：它要求 loaded programs 终止且安全，因此限制了 eBPF program complexity。作者使用 Rust 和 aya library 编写 eBPF programs，以便更容易通过 verifier，但理论复杂度上限仍存在（来源：正文，Section 5.1）。

### 5.2 Soft Limits

`u(ret)probe` 会引入 userspace 到 kernelspace 的 context switch，因此对高频 userspace functions 成本较高。作者预期 `memcpy`、`strcpy`、`strncpy`、`sprintf` 这类 pass 会有明显 overhead。另一个软限制是报告重复：OS-Sanitizer 对每次观察到的可疑行为发报告，且不终止程序，因此 duplicate reports 较多。由于 heuristics overapproximate defective behavior，也会产生 false positives（来源：正文，Section 5.2）。

## 6. Evaluation

作者进行三类评估：benchmarking study 衡量性能影响；reproduction study 检查用 OS-Sanitizer 重现已有 TOCTOU 检测方法的复杂度；long-term usage study 评估在真实 Linux desktop 上持续部署的可行性。

### 6.1 Experimental Setup

评估使用两个系统。System A 是 Fedora Linux 39 Server VM，4 vCores、24 GiB RAM，宿主 CPU 为 Intel Xeon Gold 6248R；System B 是 Fedora Linux 39 Desktop baremetal，Lenovo ThinkPad X1 Carbon Gen 10，Intel Core i7-1260P CPU，32 GiB RAM（来源：正文，Section 6.1）。

### 6.2 Benchmarking

作者用 microbenchmarks 和 real program benchmarks 两种方式评估性能。microbenchmarks 用 C 程序在 tight loop 中反复执行会触发 pass 的 event，并用 10 秒 timer 统计迭代次数；每个 scenario 运行 10 trials（来源：正文，Section 6.2.1）。real benchmarks 使用 SPEC CPU 2017 和 Browserbench Speedometer 3.0，每个 benchmark 测 18 个 scenarios：15 个单独 passes、non-memory-safety passes 全开、all passes 全开、baseline；每个 scenario 10 trials（来源：正文，Section 6.2.2）。

#### 6.2.1 Microbenchmarks

Table 2 显示，大部分系统交互或低频库调用的绝对 iteration time 增加有限，但 ratio 可能因基线极短而较高。例如 `access` 从 1.98 µs 到 7.33 µs，ratio 3.70；`fixed_mmap` 从 7.19 µs 到 27.05 µs，ratio 3.76；`intercept_path` 从 1.53 µs 到 6.13 µs，ratio 4.00。高频 userspace functions 的 ratio 很高：`memcpy` 140.19、`strcpy` 106.38、`strncpy` 103.90、`sprintf` 46.56（来源：Table 2）。

#### 6.2.2 Real Program Benchmarks

在 SPEC CPU 2017 和 Browserbench 中，依赖 C APIs 或 system interactions 较少的 workloads，如 `mcf`、`xalancbmk`、`deepsjeng`、`exchange2`，几乎没有明显影响。高频内存函数对部分 workloads 影响严重，例如 `memcpy` 在 `perlbench` 为 6.33x、`x264` 为 6.01x、Browserbench 为 8.38x；`All Passes` 在 Browserbench 为 8.62x（来源：Table 3）。非 memory-safety passes 的真实负载影响总体较低，但 `gcc` 的 `filep_unlocked` 达到 1.32x，`All Previous` 达到 1.36x（来源：Table 3）。

#### 6.2.3 Performance of Memory-Safety Passes

作者认为 `memcpy`、`strcpy`、`strncpy` 这类高频 userspace functions 不适合 eBPF 实践部署，因为 uprobes 带来的 context switch 会放大成本。`sprintf` 在真实 benchmark 中影响较小，原因是调用频率和性能关键性较低。论文的 takeaway 是：eBPF probes 总体适合 dynamic defect inference，但不适合监控不与系统交互的高频 userspace functions（来源：正文，Section 6.2.3；Table 2；Table 3）。

### 6.3 Reproduction Study

作者重现了 Wei and Pu 的 CUU model（check, use, use）TOCTOU 检测方法。由于未获得原作者源码，他们根据论文描述实现了一个 OS-Sanitizer pass。实现总耗时 4 小时：2 小时初始实现，2 小时 debugging/finalization；最终代码变更 260 行，其中 151 行在 eBPF programs，74 行在 launcher/report formatting，35 行为 serialization routines（来源：正文，Section 6.3）。该 pass 在测试系统上发现多个违反 CUU model 的程序，但没有证明为 defective。作者结论是，eBPF 大幅简化复杂 dynamic defect inference work 的实现。

### 6.4 Usage Case Study

作者让一名作者在 System B 上连续一个月运行 OS-Sanitizer，并在正常 8-hour workdays 中用于软件开发工作，包括 graphical IDEs、browsers、compilers、containerization software。除 `memcpy`、`strcpy`、`strncpy` 因性能开销过高只在调查期间运行外，其余 passes 连续运行；作者报告正常 workload 下性能影响可忽略，用户体验未明显受影响（来源：正文，Section 6.4）。

#### 6.4.1 Investigation Process

作者每周花约 2 小时调查 reports，一个月约 8 小时。调查流程从 `journalctl` 读取报告开始，明显 false positives 会记录用于未来过滤；其余报告通过 `debuginfod`、`debuginfo-install` 和 symbolizer 映射到 source code regions。多数报告能在几分钟内定位到对应代码位置，并可通过重复执行相关应用行为验证（来源：正文，Section 6.4.1）。

#### 6.4.2 Report Volume

作者选取报告量最高的 5 天分析，原始日志 276 MiB，经 journald 压缩为 7.2 MiB，包含约 679K log entries；stacktraces 中出现 2,784 个 unique binary offsets，涉及 127 个 unique binaries。作者将 2,784 视为 unique reports 的近似上界，由此得到每个 unique report 平均对应至少 244 条 log entries 的 lower-bound observation frequency（来源：正文，Section 6.4.2）。尽管重复报告是 usability limitation，作者认为可用 shell tools 手动过滤和聚合，生产版本可用数据库自动聚合。

#### 6.4.3 Prevalence Study

Table 4 给出了 24 小时内各 pass 的 event 和 report prevalence。高频但低风险的 events 很多，例如 `filep_unlocked` 触发 417M events 但无 reports；`access` 触发 13.5M events 并产生 839K INFO reports；`fixed_mmap` 触发 2.5M events 并产生 707K INFO reports。更高风险报告较少：`rwx_mem` 4.6M events 中产生 62.9K WARN reports，`snprintf` 34.3M events 中产生 11.3K WARN reports，`sec_file_open` 6.2M events 中产生 1 个 WARN 和 345 个 INFO，`intercept_path` 7.9M events 中产生 1 个 ERROR、275 个 WARN、1545 个 INFO（来源：Table 4）。作者认为 severity filtering 能把用户需要调查的事件量降到相对可管理范围。

## 7. Defect Case Studies

本节展示真实发现的代表性 defects。Table 5 汇总了 confirmed issues，涉及 stack buffer overflow、arbitrary file deletion/read、root execution of user file、RWX memory、user-modifiable command、globally RWX files、stat/open TOCTOU、memory safety issues、implementation divergence 等（来源：Table 5）。

### 7.1 C API Misuse leading to Buffer Overflow

OS-Sanitizer 在开发期间发现 `speech-dispatcher` 的依赖 `dotconf` 中存在 `strcpy` 使用问题：目标是 stack buffer，且 source buffer 之前没有 `strlen` 检查。源码分析确认这是 buffer overflow vulnerability；能够诱导加载 malicious configuration file 的 attacker 可获得 code execution。该 defect 至少存在 20 年，并默认安装在许多 Linux distributions 中（来源：正文，Section 7.1；Table 5）。

作者随后把该报告视作 code smell，开发 fuzzer 进一步测试对应代码区域。虽然 fuzzer 未触发原始 defect，但发现了另外 3 个 bugs，包括 2 个 memory safety issues 和 1 个 improper escaping issue（来源：正文，Section 7.1；Table 5）。这说明 OS-Sanitizer 可引导传统 fuzzing 聚焦到高风险代码区域。

### 7.2 Unsafe Language-System Interaction

OS-Sanitizer 在 Docker 中发现由 Go standard library 引入的问题，即 Section 2 中 `os.RemoveAll` 的 TOCTOU 风险。在 privileged container deletion 场景中，local attacker 可在删除 container 时递归删除任意目标目录；Kubernetes 和 runc 也受影响。作者先报告给 Go security team，但 Go 认为是 developer error；之后报告给受影响 containerization systems，由其推动 Go 修复并协调 disclosure（来源：正文，Section 7.2；Table 5）。

后来 OS-Sanitizer 又发现 Go 中类似问题，会导致 Docker 出现不期望的文件复制而非删除，可把 host 系统任意文件复制进 container，从而泄露敏感信息；Kubernetes 也受影响。Go 承认该问题与文档不一致，但由于函数 specification 无法完全正确实现，只能更新文档说明其 privileged operations 限制（来源：正文，Section 7.2；Table 5）。该案例说明，观察 system interactions 的 passes 可发现任意编程语言乃至语言标准库引入的 defects。

### 7.3 User-Owned File Executed as Root

长期使用研究中，OS-Sanitizer 发现一个研究项目 build script 在 Docker container 内由 root 执行，但脚本位于用户目录且由 local user 拥有。`intercept_path` 以最高 severity 报告该问题，因为请求权限包含 execution permissions。若 local attacker 能替换该文件，就可在 container 内获得 root privileges。该问题被 locally fixed（来源：正文，Section 7.3；Table 5）。

### 7.4 Just-In-Time Compilers

OS-Sanitizer 的 `rwx_mem` pass 报告多个应用分配同时 readable、writable、executable 的 RWX memory。RWX memory 本身不一定是 defect，但常是 JIT compilers 的安全 hardening smell。作者观察到 Java、Firefox 和 PCRE2 相关报告，其中重点分析 PCRE2（来源：正文，Section 7.4；Table 5）。

PCRE2 是广泛使用的 regular expression library，其 JIT compiler 组件此前缺少自动化测试。作者围绕该组件引入测试基础设施后，发现 12 个 security-relevant defects 和 22 个 JIT implementation 与 interpreter consistency 相关的 correctness issues（来源：正文，Section 7.4；Table 5）。该案例说明 behavioral code smells 不一定直接等于 defect，但能指向需要更强测试的复杂代码区域。

### 7.5 Mutable system Argument in modprobe

`modprobe` 会根据 kernel module 配置执行 install/remove commands。OS-Sanitizer 的 `system_mut` pass 报告其将 mutable memory 中的字符串作为 command 执行，这在一般情况下是严重 code smell。但在 `modprobe` 场景中，该输入本身就是要加载进 kernel 的受信任代码配置，因此作者将其视为 false positive / works as intended（来源：正文，Section 7.5；Table 5）。该案例说明，用 heuristics 推断 defect 必然会产生上下文相关 false positives。

## 8. Discussion

作者讨论实验有效性威胁、false positive 定义和 dynamic defect inference 的更广泛影响。

### 8.1 Threats to Validity

性能实验中，由于 scenarios 数量较多且 benchmark variance 较高，部分 statistically significant findings 可能是 multiplicity 导致的偶然结果。作者观察到某些 median execution time 甚至比 baseline 低约 8%，认为不合理，因此建议不要对低于 10% 的 effect size 作强结论（来源：正文，Section 8.1）。

reproduction study 也有限制：只重现了一个已有方法，且作者不知道原始实现复杂度；4 小时实现时间来自 OS-Sanitizer 作者本人，不是正式 human expert study。因此这些结果主要用于提供一般复杂度印象，而非严格的人因实验结论（来源：正文，Section 8.1）。

### 8.2 False Positives

作者没有计算 false positive rate，因为他们认为在 dynamic defect inference 和 code smell 场景中，判定 report 是否“真阳性”高度依赖上下文。例如 RWX memory 报告准确指出 JIT compiler 使用潜在不安全内存，但 JIT 的设计本身可能有意如此；Go filesystem API 的实现违反 best practice，如果在无 privilege boundary 的场景中使用，是否应视为 defect 也不清晰（来源：正文，Section 8.2）。

作者认为，许多 true positives 来自 developer intent 与 downstream usage expectations 的不一致；许多 false positives 也揭示了未来可能产生这种不一致的风险。因此，OS-Sanitizer 的价值不只是给出二元漏洞判断，而是暴露需要人工审查的 behavioral code smells 和 context-sensitive risks。

## 9. Conclusion

论文结论是，eBPF 可有效用于基于 runtime-observed behavior 推断 defects 的位置和存在。OS-Sanitizer 通过监控一组实践中常见的 Linux application defects，显示了这种方法的可行性、性能特征和真实发现能力。作者强调，许多问题存在于成熟软件中，且长期未被传统测试和安全研究发现，说明当前 testing status quo 对 latent contextual defects 覆盖不足。

作者也指出，动态推断暴露了“什么算 defect”以及“谁负责修复”的复杂性：许多漏洞根源是开发者意图、API 文档、best practices 和下游运行上下文之间的不一致。论文呼吁进一步研究 behavioral code smells 和 heuristic-based defect inference，以避免 latent defects 长期 dormant。

## Ethical Considerations

作者承认 OS-Sanitizer 是 dual-use tool，因为它能帮助发现软件弱点，也可能被攻击者滥用。研究在 controlled, non-production systems 上进行，并对新发现 defects 采用 coordinated disclosure。作者依据 Menlo Report 原则，强调研究目标是提升软件安全和可靠性，同时通过负责任披露降低风险（来源：Ethical Considerations）。

## Open Science

作者公开了完整 artifact，包括 OS-Sanitizer prototype、experimental setup、evaluation targets、anonymized evaluation data 和 analysis scripts。artifact 中 launcher 约 2.5k 行 Rust code，passes 约 2.8k 行 Rust code；项目发布在 GitHub 和 Zenodo，作者计划将 OS-Sanitizer 作为 living artifact 维护，同时在 Zenodo 保留 acceptance-time snapshot（来源：Open Science）。