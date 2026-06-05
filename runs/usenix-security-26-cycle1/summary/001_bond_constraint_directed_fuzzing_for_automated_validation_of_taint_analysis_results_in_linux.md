## 总体概括

这篇文章的大致领域是 Linux-based IoT firmware 的漏洞验证，具体聚焦于如何自动验证 static taint analysis 产生的大量 source-to-sink 报告。

它要解决的问题是：现有 firmware taint analysis 工具能发现潜在漏洞路径，但输出通常只有 taint source、sink 和 call trace，缺少 entry point、参数、路径约束和协议格式，导致 PoC 构造仍高度依赖人工，且 false positives 很多。

研究动机是：IoT 固件黑盒验证吞吐低、缺少源码和运行时可观测性，传统 black-box fuzzing、directed greybox fuzzing、symbolic execution 或 rehosting-based fuzzing 都难以高效验证 taint reports。作者希望把 static taint analysis 的路径信息转化为 directed black-box fuzzing 的约束输入。

作者的核心方法是 Bond，一个 constraint-directed black-box fuzzing framework。Bond 从 firmware binary 和 taint analysis reports 出发，自动识别 entry points 与参数，划分 reachable region，提取 mandatory constraints、partial constraints 和 non-constraint 参数，并结合六类语义约束与 LLM-assisted HTTP fuzzing template 来生成协议合规、路径定向的 PoC（来源：Figure 2、Figure 3）。

重要成果包括：Bond 在 19 个来自 8 个厂商的真实 IoT 设备上处理 2,776 个 taint alerts，成功验证 1,349 个，验证率 48.60%；发现 155 个 0-day vulnerabilities，其中 108 个已分配 CVE/PSV；在 60 个 known vulnerabilities 上达到 91.67% recall，显著超过 GreenHouse、FIRM-AFL、SNIPUZZ 和 BooFuzz 等 baseline（来源：Table 2、Table 3、Table 5、Table 7）。

## 1 Introduction

论文指出，static taint analysis 已成为 IoT firmware vulnerability detection 的主流方法，但在复杂嵌入式系统中会产生大量 false positives。现有工具通常提供 source、sink、call traces 或 basic block paths，却不直接提供 PoC 构造所需的 entry point、参数集合、路径约束和字段语义约束（来源：Table 1）。

作者认为，自动化验证可以通过“taint report + firmware binary 静态分析 + constraint-directed black-box fuzzing”实现。Bond 的四个核心组件是：entry point identification、reachable region partitioning、constraint analysis、directed black-box fuzzing。它避免依赖源码、动态插桩或高保真 emulation，而是利用二进制静态分析提取约束，再用这些约束指导黑盒 fuzzing。

论文的主要贡献包括：提出首个面向 IoT firmware taint reports 验证的 directed fuzzing framework；设计三类约束和六类语义约束来定义 mutation space 和 mutation priority；在 19 个真实设备上验证 2,776 个 alerts，并发现 155 个 0-day vulnerabilities，其中 108 个已有 CVE/PSV 编号（来源：正文，Section 1；Table 5）。

## 2 Motivation

作者用一个 D-Link router 的真实漏洞说明问题：taint report 给出 user-controlled IP 字段到 strcpy 的路径，但仅靠 source、sink 和 call trace 不足以构造 PoC。攻击请求必须命中正确的 entry point SetWan，并满足多个参数约束，例如 Save、Mode、MTU、STATIC、Domain、IP 等字段，否则执行会偏离目标路径，即使到达同一函数也可能不会触发 overflow（来源：Figure 1）。

该例子展示了两个核心挑战。第一，firmware entry points 往往隐藏在 proprietary parsing 和 dispatching logic 中，例如 nested conditionals、function pointer tables 或 registration functions，无法像普通 API 一样直接调用。第二，即使找到 entry point，也必须满足参数约束和 HTTP/protocol 格式，否则请求会在 parser 层被拒绝或走到无关路径。

Bond 的思路是从 taint report 出发，反向遍历 CFG/CG，结合 front-end keyword 交叉验证 entry point；再对 reachable region 做 interprocedural data-flow analysis，提取 mandatory constraints、partial constraints 和 non-constraint 参数；最后用 LLM-assisted template generation 保证 HTTP request 结构合规，并按约束优先级 mutation（来源：Figure 1、Figure 2）。

## 3 Design of Bond

### 3.1 Overview

Bond 的输入是 IoT firmware 和 taint analysis reports。它先把不同工具的输出统一为 source、sink、call traces 格式，然后解包 firmware、识别文件类型、反汇编 binary，并收集 CFG、CG、function pointer tables 等辅助信息。之后进入三个主要模块：Reachability Analysis、Constraint Analysis 和 Directed Black-box Fuzzing（来源：Figure 2）。

Reachability Analysis 负责定位与目标 sink 相关的 entry point、枚举 user-controlled parameters，并计算从 entry point 到 sink 的 reachable region。Constraint Analysis 在 reachable region 内跟踪参数对 branch predicates 和 library calls 的影响，提取路径约束。Directed Black-box Fuzzing 则结合 LLM 生成的 HTTP templates 和约束优先级进行 mutation。

### 3.2 Reachability Analysis

该模块的目标是从 taint report 中的 sink 和 source-sink pair 出发，找到能到达 sink 的真实 entry point，并提取与该 entry point 绑定的参数和 reachable basic blocks。

#### 3.2.1 Entry Point Identification

Bond 将 IoT firmware 中常见的 entry point dispatch 逻辑归纳为两类：conditional-branch dispatching 和 function-pointer dispatching。前者通过 nested if-else 或 switch 等匹配控制字段；后者通过静态 function pointer table 或动态 registration function 建立 keyword 到 handler 的映射。

算法上，Bond 从 sink 所在 basic block 开始，沿 CFG predecessor 反向遍历；遇到 nested compare structure 时提取候选 entry points 和 keywords。如果没有匹配，则切换到 CG，检查 caller、function dispatch、registration function 和 function pointer table。提取出的 keywords 会与 front-end files 中的 control-related keywords 交叉验证，以确认真实 entry point（来源：Algorithm 1）。

#### 3.2.2 Reachable Region Partitioning

Bond 对每个 source-sink pair 计算 reachable region，即从 entry point 到 sink 控制可达的 basic blocks 集合。它先检查 entry point 和 sink 在 CG 上是否可达，再通过 interprocedural traversal 枚举路径上的 basic blocks，包括 custom functions 和 library functions。

由于 taint reports 通常只包含 source-sink 路径，不包含 entry point 到 source 的调用链，Bond 保守选择最短调用链来辅助 reachable region 计算。它还会在 reachable region 内查找同一 taint source function 的其他 callsites，将这些 callsites 的 string argument 作为参数 keyword，并绑定到对应 entry point。reachable region 外的参数会被排除，因为它们通常不会影响目标漏洞触发。

### 3.3 Constraint Analysis

该模块在 reachable region 中识别 input-dependent constraints，判断哪些参数影响目标 sink 的可达性，以及它们需要满足什么类型和值域。

#### 3.3.1 Data Flow Analysis

Bond 将每个 entry point 下的 user-controllable parameters 标记为 taint sources，但它不是追踪到 strcpy 等 sensitive sinks，而是专门追踪这些参数是否影响 branch predicates 或 constraint-related library functions。对 strcmp、strtol 等 libc APIs，Bond 会把返回值继续打上 taint label，并在其参与 branch predicate 时记录约束（来源：Algorithm 2）。

Bond 扩展了 WindRanger 中 deviation basic block 的概念。如果某个 tainted branch 的某些 successor 会离开 reachable region，则对应的 negated predicates 被记录为 mandatory constraints，确保 fuzzing 保持在通向 sink 的区域内。如果 tainted branch 的 successor 都在 reachable region 内，则这些条件被记录为 partial constraints，用于探索可达区域内部的替代路径。若参数从不影响 branch predicate，则归类为 non-constrained parameter。

#### 3.3.2 Constraint Extraction

作者基于过去两年 NVD 中 200 个 firmware-related CVEs 的触发条件，归纳出六类语义约束，并为每类设计处理策略（来源：正文，Section 3.3.2）。

六类约束包括：string-matching constraints，例如 strcmp、strcasecmp、strchr、index；numeric-parsing constraints，例如 atoi、strtol family 的数值范围；byte-level constraints，例如 input[offset] 与常量比较；null-value constraints，例如某参数必须不存在或为空；network-format constraints，例如 IPv4 格式检查；heuristic semantic constraints，例如根据参数名中的 mac 等语义线索提供 expert dictionary values。

这些约束不是完整 symbolic execution，而是轻量级地提取能指导 fuzzing 的 value domain。例如 partial string matching 会构建 lightweight symbolic models 并用 Z3 求解；numeric constraints 会转为 DNF 并抽取 bounded ranges；byte-level constraints 会保留受约束 offset，只 mutation 其他位置。

### 3.4 Directed Black-box Fuzzing

Bond 的 fuzzing 面向 IoT device web interfaces，目标是利用 entry point、parameters 和 constraints 优先 mutation 会影响路径可达性的字段。

#### 3.4.1 Fuzzing Template Generation

因为错误的 HTTP/protocol 结构会导致请求在 parser 层被丢弃，Bond 使用 LLM-assisted approach 生成 HTTP fuzzing templates。作者认为最关键的可变结构集中在四处：HTTP method、entry point keyword location、entry point keyword prefix、parameter format，例如 key=value、JSON、XML 等（来源：正文，Section 3.4.1）。

LLM 会从 NVD、VulDB、GitHub、vendor advisories 或相关设备 PoC 中检索 HTTP request examples，并抽取 method、entry location、entry prefix、param format。每个设备只需生成一次 template，后续 fuzzing 只替换 entry keyword 和参数值。Figure 3 展示了从 Netgear R7000P 相关 PoC 推断 POST、entry location、key-value 参数格式，并生成可复用 fuzzing template 的过程（来源：Figure 3）。

#### 3.4.2 Mutation Prioritization

Bond 采用两阶段、层级化 mutation priority。优先级为 mandatory-constrained parameters，其次 partial-constrained parameters，最后 non-constrained parameters。

第一阶段固定 non-constrained 参数，只组合 mandatory 和 partial constraints 的参数值，以快速触发浅层漏洞。小值域小于 10 时全部测试；大值域例如 1-1000 时按 1:100 无放回采样。第二阶段在第一阶段未触发时扩大 mutation 范围，加入 non-constrained parameters，并放宽 partial constraints 的 mutation 范围，用于探索更深或更复杂路径。

#### 3.4.3 Mutation Operators

对受路径约束控制的参数，Bond 使用 Section 3.3.2 中得到的 dictionary selection 或 range-based sampling。对 unconstrained parameters，则从初始 seed 开始做 havoc-style mutation。

针对 buffer overflow，Bond 会生成超长字符串，并加入 separator、数字加空格、IP 地址加空格等组合来绕过 atoi 或 inet_addr 等检查。针对 command injection，Bond 会填入 telnetd、ping 等命令以产生可观测响应。作者强调，这些 vulnerability-oriented mutations 只应用在 source-sink mapping 内的参数上，避免触发无关参数中的漏洞而造成 special false positives。

## 4 Evaluation

论文围绕三个问题评估 Bond：RQ1 验证 taint analysis reports 的准确性；RQ2 与 SOTA fuzzing tools 在 known vulnerabilities 复现上的效果和效率；RQ3 各核心组件的贡献。

### 4.1 Experiment Setup

Bond prototype 包含 3.3K lines of core Python code，其中 reachability analysis 1.1K LoC、constraint analysis 0.8K LoC、directed black-box fuzzing 1.4K LoC。系统使用 Binwalk 解包，IDA Pro 重建 CG/CFG 和元数据，VEX IR 做统一分析，并扩展 EmTaint 的 interprocedural data-flow engine；directed fuzzer 基于 BooFuzz 改造，LLM-assisted template synthesis 使用 GPT-4o（来源：正文，Section 4.1）。

数据集分两部分：第一部分用于验证 taint analysis results，包含 19 个来自 8 个厂商的真实 IoT 设备，覆盖 WiFi Router、Range Extender、DSL Modem、NAS、IP Camera、Wireless Access Point、Outdoor Wireless Bridge 等类型；第二部分用于与 SOTA IoT fuzzing tools 对比，包含 60 个真实 1-day CVE vulnerabilities（来源：Table 2；正文，Section 4.1）。实验机器为 Intel Core i9-11950H、8 cores/16 threads、64 GB RAM；时间指标包含 static analysis 和 fuzzing 的端到端耗时（来源：正文，Section 4.1）。

### 4.2 Validating Taint Analysis Reports-RQ1

Bond 使用 SaTC、Mango、OctopusTaint 和 EmTaint 产生的 reports 作为输入。目标不是比较 taint analyzers 本身，而是评估 Bond 能自动验证多少 alerts。

#### 4.2.1 Results Analysis

在 19 个设备最新 firmware 上，Bond 对每个 report 设置 1 小时时限，总共处理 2,776 个 alerts，成功触发 1,349 个，验证率 48.60%，单线程总耗时 35 days；80% alerts 在 2 分钟内完成端到端验证，其余 20% 在 2 分钟到 1 小时内完成（来源：Table 3；正文，Section 4.2.1）。

按 taint tool 划分，SaTC 产生 4 个 alerts，Bond 验证 1 个；Mango 产生 193 个，验证 35 个；OctopusTaint 产生 1,273 个，验证 461 个；EmTaint 产生 1,306 个，验证 852 个（来源：Table 4）。作者强调 Bond 不绑定具体 taint tool，只要未来工具能导出 source、sink、call-trace triplets 就可以集成。

对未自动验证的 alerts，4 名经验超过 5 年的安全分析人员进行了人工分析。结果显示，285 个 alerts 可由人工触发，因此是 Bond 的 false negatives；1,142 个 alerts 在 exhaustive attempts 后仍不可触发，可能是 taint analysis imprecision 导致的 false positives（来源：Figure 4）。

Bond 的 false negatives 被分为六类：input complexity 104 cases、state dependency 78 cases、multi-taint triggering 52 cases、dynamic parameter keywords 36 cases、encoding format issues 11 cases、non-standard interface 4 cases（来源：Figure 4）。这些失败主要来自复杂字节级操作、运行时状态依赖、多输入共同触发、动态构造参数名、前端编码以及非标准接口。

#### 4.2.2 New Vulnerability Discovery

Bond 通过大规模验证发现 155 个 previously unknown 0-day vulnerabilities，包括 35 个 command injection 和 120 个 buffer overflow。作者通过 NVD、vendor advisories 等公开数据库，并匹配 affected products、firmware versions 和 vulnerability semantics 来判断是否为 0-day（来源：Table 5；正文，Section 4.2.2）。

截至论文写作时，108 个漏洞已分配 CVE/PSV，47 个尚未分配；其中已评估影响的漏洞中，3 个为 critical，可在无需认证时实现 remote code execution 和 full device takeover，68 个为 high severity，37 个为 medium severity（来源：Table 5；正文，Section 4.2.2）。

这些 0-day 覆盖 TP-Link、Linksys、D-Link、TOTOLink、Tenda、Belkin、Netgear、Motorola 等厂商。作者已向对应 vendor 或 Bugcrowd/VulDB 等渠道进行了 responsible disclosure；D-Link 部分设备因 EOL 不再修复，Belkin、Tenda、TOTOLink 在 90-day disclosure window 内未有效回应（来源：正文，Section 4.2.2）。

#### 4.2.3 Fidelity

为验证 Bond 生成的 PoC 是否真的沿 taint report 指定路径执行，作者选择 4 个具有 root shell access 的设备，即 ID 4、8、13、16，并人工检查 40 个 Bond 生成的 PoCs，每个设备 10 个，其中包括 10 个 command injection 和 30 个 buffer overflow cases。实验使用 gdbserver 和 gdb 做 remote debugging（来源：正文，Section 4.2.3）。

结果显示，40 个 PoCs 中 38 个遵循 taint analysis reports 指定的 intended execution path。两个例外中，一个偏离目标 sink 并触发并行分支上的漏洞，另一个到达 sink 后 taint 继续传播到 downstream callee，最终在更深层 return address 发生 overwrite（来源：正文，Section 4.2.3）。

#### 4.2.4 Firmware Diversity

作者统计了每个 firmware 中 Bond 识别到的 entry points、每个 taint report 涉及的平均 parameters、constraints，以及 constrained parameters 的比例 C/P。结果显示，Bond 平均每个 firmware 识别 158.17 个 entry points，方差 4347.81；每个 report 平均涉及 16.50 个 parameters，方差 74.54；平均 constraints 为 9.41，平均 C/P 为 52.43%，方差 226.86（来源：Table 6）。

这些结果说明数据集中的 firmware 具有较高复杂性和多样性，且真实 firmware 中语义约束普遍存在，这支持了 Bond 以 constraint analysis 指导 fuzzing 的设计动机（来源：Table 6）。

### 4.3 Reproducing Known Vulnerabilities-RQ2

该部分评估 Bond 复现 known vulnerabilities 的能力。作者从 CVE reports 和 vendor advisories 中收集 60 个 1-day cases，并为每个 case 提取 source 和 sink 提供给 Bond。

对比工具包括 GreenHouse、FIRM-AFL、SNIPUZZ 和 BooFuzz。GreenHouse 与 FIRM-AFL 是 emulation-based fuzzers，SNIPUZZ 和 BooFuzz 是 black-box fuzzing approaches。由于这些 fuzzers 不支持 entry point identification，作者用 Selenium replay 真实 HTTP requests 作为初始 seeds；每个实验重复 10 次并记录 average time-to-exposure, Avg.TTE/s（来源：正文，Section 4.3）。

#### 4.3.1 Effectiveness and Efficiency

Bond 在 24 小时内验证 55/60 个 known vulnerabilities，recall 为 91.67%，平均触发时间 5m53s；其中 49 个 cases 在 2 分钟内触发。相比之下，GreenHouse 验证 1 个，recall 1.67%，Avg.TTE 15h45m49s；FIRM-AFL 和 SNIPUZZ 均为 0；BooFuzz 验证 10 个，recall 16.7%，Avg.TTE 25s（来源：Table 7、Table 8）。

作者解释，Bond 通过 constraint analysis 显著缩小输入空间。额外开销较小：LLM 每个设备只调用一次生成 fuzzing template；Z3 只处理 lightweight symbolic expressions，而不是复杂 path constraints，求解开销低于 0.05 秒（来源：正文，Section 4.3.1）。

#### 4.3.2 Compare to SOTA

GreenHouse 只在可 emulated 的 5 个设备上发现 1 个漏洞，且人工验证发现其触发的是 HTTP header parsing 中的 memory corruption，并非目标漏洞；此外它无法 emulated 另外 11 个 firmware images。FIRM-AFL 也只成功 emulated 1 个设备且未发现漏洞（来源：正文，Section 4.3.2）。

SNIPUZZ 在该数据集上没有发现漏洞。作者认为其 response-guided field probing 耗时较高，byte-by-byte string inference 产生冗余数据，后续 Havoc mutation 难以生成满足约束的输入。BooFuzz 是 baseline 中表现最好的，验证 10 个漏洞且平均 25 秒，但这些主要是无需复杂路径约束、只需协议格式正确即可触发的浅层漏洞（来源：Table 7；正文，Section 4.3.2）。

### 4.4 Ablation Studies-RQ3

作者做了两类 ablation：component-wise ablation 评估 entry point identification、constraint analysis 和 mutation prioritization 的贡献；constraint-type ablation 单独评估六类约束的作用。实验对象是 100 个漏洞，包括随机选择的 40 个 0-day cases 和 60 个 known 1-day cases，每个 validation task 限时 1 小时（来源：正文，Section 4.4）。

#### 4.4.1 Component-Wise Ablation

四个配置分别是 Bond_n、Bond_e、Bond_e+c 和完整 Bond。Bond_n 使用 Selenium 和 BrowserMob Proxy 从 web interface 捕获 HTTP requests；Bond_e 加入 entry point identification 但使用 random mutation；Bond_e+c 加入 constraint analysis 但不使用 prioritization；完整 Bond 同时包含 entry point identification、constraint analysis 和 mutation prioritization（来源：正文，Section 4.4.1）。

结果显示，Bond_n 验证 15/100，recall 15%，Avg.TTE 12.7s；Bond_e 验证 23/100，recall 23%，Avg.TTE 16s；Bond_e+c 验证 82/100，recall 82%，Avg.TTE 230.4s；完整 Bond 验证 93/100，recall 93%，Avg.TTE 67.5s（来源：Table 9）。

entry point identification 将识别的 entry points 从 64 提升到 100，使 36 个原先不可达的漏洞变为可验证；entry point analysis 每个任务平均只增加 3.3s，因为它对同一设备可复用。constraint analysis 是提升最大的组件，使 validated vulnerabilities 从 23 增至 82，提升 3.57x，但平均静态分析开销为 214s。mutation prioritization 将 Bond_e+c 的平均触发时间从 230.4s 降至 67.5s，约 3.41x speedup，并将验证数从 82 提升到 93（来源：Table 9；正文，Section 4.4.1）。

#### 4.4.2 Constraint-Type Ablation

constraint-type ablation 显示，没有 constraints 时只能验证 23 个 alerts；启用全部 constraints 时验证 93 个。移除 string matching 后验证数降至 60，移除 numeric parsing 后降至 71，说明精确 token 和 numeric ranges 对触发漏洞非常关键。byte-level、null value 和 network format 各自大约贡献 10 个 alerts；heuristic semantic constraints 贡献 3 个 alerts，但作为可扩展专家知识补充较轻量（来源：Figure 5；正文，Section 4.4.2）。

## 5 Discussion

Bond 需要两类先验知识：target device binaries 和 taint analysis reports。binary 用于静态分析，taint report 用于定位 vulnerable parameters 和 sinks。若 taint report 不完整或噪声很大，Bond 可能探索无关路径；如果没有 source/sink 等报告信息，面对大量 entry points 和 parameters，Bond 几乎不可用，因为 exhaustive fuzzing 成本过高（来源：正文，Section 5）。

应用范围上，Bond 当前聚焦 Linux-based firmware 中 C/C++ 实现的 back-end components，尤其是 HTTP 或 web interfaces。作者指出超过 70% 漏洞出现在这类接口中，但 Bond 目前不能处理 cross-process data flows，因为这需要精确构建 inter-process control-dependency relationships（来源：正文，Section 5）。

协议扩展方面，Bond 可通过 prompt adaptation 和工程实现扩展到 text、semi-text 或 binary protocols，但二进制协议如 MQTT 或 vendor-specific XML-based UPnP 会显著增加 fuzzing template generation 的难度。二进制可分析性方面，Bond 假设 binary 中可恢复 library function symbols；对 stripped statically linked binaries，作者认为可结合 code similarity analysis 恢复标准库函数符号（来源：正文，Section 5）。

## 6 Related Work

IoT firmware vulnerability detection 主要包括 static taint analysis 和 fuzzing。SaTC、EmTaint、Mango、OctopusTaint 等工具能通过 reaching definitions、symbolic execution 或 context-sensitive analysis 找到潜在 source-to-sink paths，但经常产生大量 alerts 和 false positives，需要人工验证。emulation-driven fuzzing 包括 Firmadyne、FirmAE、FIRM-AFL、EQUAFL、GreenHouse、HouseFuzz 等，但通常面临 emulation fidelity、setup cost 和覆盖方向性不足问题。SNIPUZZ 和 Labrador 等 black-box fuzzers 避免 emulation，但指导粒度粗，不能直接验证 taint analysis reports。

PoC generation 方面，directed fuzzing 和 directed symbolic execution 常依赖源码、instrumentation、coverage feedback 或高保真运行环境。Bond 的区别在于不要求源码或 instrumentation，而是用 binary static analysis 提取 entry point、reachable region 和 constraints，在低吞吐黑盒 IoT 环境中直接剪枝不可行输入，并指导 fuzzing 到真实可达路径。

## 7 Conclusion

论文提出 Bond，将 static taint analysis 与 dynamic vulnerability validation 连接起来，用 constraint-directed black-box fuzzing 自动生成 PoCs 并验证 IoT firmware taint reports。核心是从 binary 和 report 中提取 entry points、parameters、reachable region 和多类 constraints，再将这些信息用于 HTTP template generation、mutation prioritization 和 vulnerability-oriented mutation。

实验显示，Bond 在 19 个真实设备上验证 1,349 个 taint alerts，并发现 155 个 previously unknown vulnerabilities；在 60 个 known vulnerabilities 上达到 91.67% recall，明显优于 GreenHouse、FIRM-AFL、SNIPUZZ 和 BooFuzz（来源：Table 3、Table 5、Table 7）。作者认为 Bond 提升了 firmware vulnerability analysis 的可靠性和实用性，尤其缓解了 static taint analysis results 难以自动验证的问题。

## A Case Study

附录案例展示 D-Link DIR619L 中一个由 curTime 参数引入的 buffer overflow。该漏洞中，formSetWAN 中的 sprintf 依赖 PPPoE_Handler 内部的多重约束检查，包括 IP address format、reconnect mode 和 MAC address。checkmacaddr 尤其复杂，包含逐字节比较循环（来源：Appendix A）。

人工分析难点在于：需要逆向 formSetWAN entry point、识别 31 个相关参数，并理解超过 1,000 行的 PPPoE_Handler 代码。Bond 将 inet_aton 抽象为 IPv4 format constraint，将 mode_radio 抽象为 byte-level constraint，并用 heuristic semantic constraints 为 mac keyword 提供 dictionary values。通过这些约束建模和优先级 mutation，Bond 在 2 分钟内验证了该 overflow vulnerability（来源：Appendix A）。