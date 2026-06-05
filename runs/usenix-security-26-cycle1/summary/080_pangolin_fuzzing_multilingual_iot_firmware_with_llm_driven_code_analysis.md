## 总体概括

这篇文章的大致领域是 IoT firmware vulnerability discovery，特别是面向由 C、Lua、Python、binary 等多语言组件共同实现 Web management service 的 multilingual IoT firmware fuzzing。

它要解决的问题是：现有 IoT fuzzing 和 static analysis 工具难以从 multilingual backend 中完整恢复 hidden interfaces、跨语言调用链和复杂 hierarchical parameter specifications，因此很难触发深层漏洞。作者指出，许多接口不出现在 WebUI frontend 中，但后端仍会解析并执行；同时参数会跨 script/binary 多层传递和解析，普通基于流量的 seed mutation 很难满足这些语义约束（来源：正文，Section 1；Figure 2；Figure 3）。

研究动机是：multilingual IoT firmware 已被 Cisco、Huawei、Xiaomi 等厂商采用，用于提升设备功能扩展性和维护性，但这种架构带来了 multi-level dispatch、indirect call、cross-language call 和 nested parameter parsing 等安全分析难题（来源：正文，Section 1；Figure 1）。

作者的核心方法是 PANGOLIN：一个 LLM-driven、面向物理 IoT 设备的 fuzzing 系统。它先用 LLM 辅助识别 API dispatch mechanism，构建 entry URI 到 handler point 的 entry map；再提出 Multilingual Call Graph, MCG，并用 reverse pruning 生成与目标接口相关的跨语言调用图；随后由 LLM agent 从 pruned MCG 中生成 parameter specifications，并用 response-driven feedback 修正规格；最后用 specification-directed mutation 指导 fuzzing（来源：Figure 4）。

重要成果包括：PANGOLIN 在 12 个来自 8 个知名厂商的 multilingual IoT devices 上发现 2,856 个 backend interfaces，其中 1,793 个为 hidden interfaces；共发现 68 个 0-day vulnerabilities，包含 command injection, XSS, DoS, information leak, arbitrary file read/upload/download 等，其中 31 个已获得 vulnerability IDs；与 SOTA LABRADOR 相比发现漏洞数量为 2.96X，并且 static extraction 平均快 19.1X；在 hidden interface 场景中，PANGOLIN-H 发现 45 个漏洞，而 EAGLEYE 只发现 4 个（来源：正文，Section 1；Table 2；Table 3；Table 4；Table 5）。

## 1. Introduction

作者首先定义 multilingual IoT firmware：其 Web management services 由多种语言共同实现，例如 C、Python、Lua 和 binary backend。与传统 monolithic binary backend 相比，多语言后端更利于扩展、更新和跨终端统一交互，但也显著增加了漏洞发现难度（来源：正文，Section 1）。

现有 static analysis 工具通常针对单一语言或 binary/Lua，难以跨语言边界分析；现有 fuzzing 工具大多依赖 frontend-visible network traffic、logs、response strings 或 rehosting，无法从流量中完整恢复 backend interfaces 和 parameter specifications，尤其无法处理 hidden interfaces、deep parameter parsing、cross-language calls 和 complex constraints（来源：正文，Section 1）。

PANGOLIN 的关键观察是：同一设备内多个接口通常共享类似 dispatch mechanism，LLM 可以识别这些模式；同时 LLM 对代码语义和复杂参数结构有较强理解能力，可辅助生成 multidimensional input parameter specifications。PANGOLIN 围绕三个挑战设计：comprehensive entry map construction、interprocedural parameter specification generation、parameter specification correction and semantic-aware fuzzing（来源：正文，Section 1）。

论文贡献包括：提出 LLM-driven approach 来提取 multilingual IoT firmware 的 interfaces 和 parameter specifications；实现 PANGOLIN 原型；在 12 个 multilingual IoT devices 上发现 68 个 0-day vulnerabilities，其中 31 个已分配 IDs（来源：正文，Section 1）。

## 2. Background and Motivation

### 2.1 Multilingual IoT processing architecture

作者将 multilingual IoT device 的请求处理抽象为：用户通过 WebUI、mobile application 或 cloud platform 提交 request；backend 根据 URI 或 body 中的字段进行 dispatch；entry URI 被定义为 URI path 与 POST query 的组合，handler point 被定义为后端第一个处理 body 字段的函数名（来源：Figure 1；正文，Section 2.1）。

从 handler point 开始，请求参数可能在 script-based programs 和 binary-based programs 之间跨语言传递、解析和执行。示例组件包括 Lua/Python scripts、httpd、glc、plugins.so 等（来源：Figure 1；正文，Section 2.1）。

### 2.2 Motivating Example

作者用两个 motivating examples 说明为什么仅依赖 frontend information 不够。

第一个例子展示 hidden interface `/rest/login?action=cr_user`。它包含多级 dispatch：`/rest/login` 先定位第一层处理函数，`action=cr_user` 再定位子接口处理函数；该 hidden subinterface 不出现在 WebUI frontend，但后端会处理它。参数经多层 function call 后，由于 `password` 参数验证不足触发 command injection（来源：Figure 2；正文，Section 2.2）。

第二个例子展示 complex parameter specification。请求 `/rpc` 先由 Lua 脚本处理，再通过 nginx 底层通信传递给 binary `glc`，随后通过 `plugins` 和 `ginfo` 间接调用 `/usr/lib/rpc/plugins.so` 中的函数，最终从嵌套 dictionary/list 参数结构中解析 `name=Payload` 并触发 command injection（来源：Figure 3；正文，Section 2.2）。

这两个例子说明 multilingual IoT 后端中 hidden interfaces、indirect calls、nested parameter structures 和 deep cross-language call chains 会共同阻碍传统 fuzzing 发现漏洞（来源：正文，Section 2.2）。

### 2.3 The Limitations in Existing Approaches

现有 static analysis 工具如 KARONTE, SaTC, EmTaint, LuaTaint, SinkTaint, HermeScan, MangoDFA 多面向 binary 或 Lua，难以处理 deep indirect call chains 和 cross-language analysis，因此在 multilingual IoT devices 上效果有限（来源：正文，Section 2.3）。

现有 black-box fuzzing 工具如 Snipuzz, IoTFuzzer, SRFuzzer, ESRFuzzer 主要从 frontend-visible seeds 或 crawler 中获取输入，通常只能识别简单参数类型，忽略 hidden backend interfaces 和 exposed interface 的 hidden branches。EAGLEYE 能通过 routing token fuzzing 发现 hidden interfaces，但对 hierarchical interfaces、indirect calls 和 parameter specification recognition 支持不足。LABRADOR 用 response distance 指导 mutation，但缺少 code semantics，难以满足复杂参数约束（来源：正文，Section 2.3）。

## 3. Challenges and Solutions

### 3.1 Challenges

Challenge 1 是定位 dispatch code 并提取 entry URI 与 handler point。多语言 backend 的 API dispatch mechanism 高度异构，常包含 multi-level dispatching 和 indirect function calls，因此难以在大型 backend codebase 中完整定位（来源：正文，Section 3.1）。

Challenge 2 是分析 multilingual call mechanisms 并用 LLM 生成 parameter specifications。接口完整功能通常跨多个语言和组件实现，参数也会被分层提取；LLM 虽然能理解代码语义，但受 context window 限制，需要有效 pruning call graph（来源：正文，Section 3.1）。

Challenge 3 是基于 program code analysis 进行 semantics-guided fuzzing。LLM hallucination、错误 pruning 或函数解析错误会导致参数规格不准确；部分漏洞还需要多个 URI request 按特定顺序触发。因此需要决定 where to mutate、how to mutate 和 how many times to mutate（来源：正文，Section 3.1）。

### 3.2 Solutions

PANGOLIN 将 multilingual IoT cross-procedural analysis 重构为 high-quality API specifications recovery 问题，并结合 LLM agents 与 fuzzing 解决。

针对 Challenge 1，PANGOLIN 构建 tree-structured entry map，识别 backend dispatch logic，并恢复 entry URI 与 handler point 的层级映射。

针对 Challenge 2，PANGOLIN 提出 Multilingual Call Graph, MCG，用于表达跨语言函数调用和参数传递依赖；再通过 pruned MCG 辅助 LLM agent 生成 semantically accurate parameter specifications。

针对 Challenge 3，PANGOLIN 使用 response-driven feedback 动态调整 MCG pruning 和 parameter specification generation，并基于 specification 进行 API sequence identification、entry node prioritization、mutation operator generation 和 energy allocation（来源：正文，Section 3.2）。

## 4. Design of PANGOLIN

PANGOLIN 由三个核心模块组成：Entry Map Construction、Parameter Specification Generation、Correction and Specification Guidance。整体流程从 traffic 和 unpacked firmware 输入开始，输出 PoC 和 vulnerability reports（来源：Figure 4）。

### 4.1 Entry Map Construction

该模块目标是构建 entry URI 到 handler point 的映射。PANGOLIN 先统一 script 和 binary 表示，再从 public interfaces 的 entry URI 中拆分字符串并统计其在函数中的出现频率，以定位 dispatch-related functions；随后依据 call relationships 构建 tree structure，最后由 LLM 分析 root-to-leaf path 生成 entry map（来源：Algorithm 1；Figure 4）。

#### 4.1.1 Format Standardizing for Script and Binary

对 binary-based programs，PANGOLIN 先 disassemble 并 decompile 为 pseudocode，再优化 data segment access，将 array indexing、function pointers、global variables、constant strings 和 loop-based retrieval 等模式解析出的 data segment 内容替换回 pseudocode；为了帮助识别 indirect calls，还会将 loop structure 转换为 switch-case structure（来源：正文，Section 4.1.1）。

对 script-based programs，PANGOLIN 按函数切分 script file，并把 global variables 附加到每个函数外层作用域；同时解析 import statements，将函数内部 package alias 替换为真实 package name，以减少索引错误（来源：正文，Section 4.1.1）。

#### 4.1.2 Entry URI Dispatch Patterns in Multilingual IoT

作者总结三类 dispatch mechanism：Function Segment、Data Segment 和 Filename Segment。Function Segment 通过 custom registration function 建立 entry URI 与 handler point 的对应；Data Segment 通过 dictionary key/value 或 binary data segment 中连续字符串建立映射；Filename Segment 则直接通过文件名进行 dispatch，entry URI 对应文件名，handler point 为文件中的 main function（来源：正文，Section 4.1.2；Figure 9）。

作者使用这些模式作为 few-shot examples，帮助 LLM 理解不同设备和语言中的非标准 dispatch logic（来源：正文，Section 4.1.2）。

#### 4.1.3 LLM-Assisted Pattern Matching

PANGOLIN 假设同一设备中的 dispatch code 通常集中在少量函数簇中，并且 public interfaces 的 URI 字符串可以帮助定位 dispatch functions。系统从捕获流量中提取 POST path、query 和少量 parameterized GET path，将 URI 片段拆分并去重后统计其在标准化函数中的出现频率；高频函数被视为含有 dispatch code，并按调用关系构建 tree（来源：Algorithm 1；正文，Section 4.1.3）。

LLM 对每条 root-to-leaf path 做 depth-first 分析，并结合三类 dispatch patterns 与少量 frontend public URIs 的 few-shot prompt，生成完整 entry map（来源：Algorithm 1；正文，Section 4.1.3）。

### 4.2 Parameter Specification Generation

该模块提出 MCG 来表示 multilingual backend 中函数之间的调用关系和参数传递关系。由于完整 MCG 可能超过 LLM context limit，PANGOLIN 不先构建完整图再裁剪，而是从 handler point 出发做 reverse pruning，增量识别与参数提取、执行和 sanitizer 相关的 callee（来源：正文，Section 4.2）。

#### 4.2.1 MCG Definition

MCG 是 function-level call graph，用统一节点和边表达多语言函数调用与参数传递依赖。MCG Node 使用 `path_name.file_name.function_name` 形式保证跨语言、跨进程唯一性；MCG Edge 表达函数调用关系，具体由 Call Pruning Agent 识别出的 function names 作为 node sub-identifiers（来源：正文，Section 4.2.1）。

#### 4.2.2 Generate pruned MCG

PANGOLIN 只保留两类调用：参数 extraction/execution 相关调用，以及 sanitizer 调用。Figure 5 展示了从初始 unconnected MCG 到 pruned connected MCG 的语义裁剪过程：LLM 基于上下文只保留对参数结构和安全检查有意义的路径（来源：Figure 5）。

Algorithm 2 描述了 reverse pruning：从 handler point 开始，将 sub-identifiers 放入 FIFO queue；每个 sub-identifier 反向匹配 global node index，取出对应代码后由 LLMRevPruning 识别下一批 callees；当队列为空时完成该 handler point 的 pruned MCG。对过长函数，PANGOLIN 会保留与 parameter handling 相关的代码片段并尽量保持语义（来源：Algorithm 2；Figure 6）。

#### 4.2.3 Specification Generation based on pruned MCG

Parameter Generation Agent 对 pruned MCG 做整体 control-flow 和 data-flow 分析，恢复完整 parameter structure、fixed/static values、adaptive values、routing values 和 mutable/non-mutable labels（来源：Figure 7；正文，Section 4.2.3）。

PANGOLIN 会识别 conditional checks、type checks 和 format validations，用于生成能通过语义约束的 normal values。对于决定后续分支且不同分支包含危险函数的参数值，作者称为 routing values，并将其与普通值组合生成多组 specifications，以减少 fuzzing false negatives（来源：正文，Section 4.2.3）。

系统还通过 few-shot prompt 让 LLM 识别 strict sanitizers、潜在 vulnerability types，包括 CI、BOF、DoS、XSS、AFR、AFU，并为 mutable values 生成更可能触发漏洞的 payloads（来源：Figure 7；Appendix D）。

### 4.3 Correction and Specification Guidance

该模块负责根据 response feedback 修正 entry URI、MCG pruning 和 parameter specifications，并将规格用于指导 fuzzing（来源：Figure 4）。

#### 4.3.1 URI Sequence Identification

多数漏洞可由单个 URI request 触发，但部分漏洞依赖多个 URI 的顺序调用。PANGOLIN 使用 LLM 分析 entry URI 与 parameter specifications，识别 URI 之间的 shared resource 和 enable 两类关系，并将相关 URI 组合为 testing unit（来源：正文，Section 4.3.1）。

shared resource 指一个 URI 临时存储 filename、configuration 或 memory object，另一个 URI 后续消费它；enable 指某个请求需要先启用功能，后续请求才有效（来源：正文，Section 4.3.1）。

#### 4.3.2 Evaluation and Correction

为缓解 LLM hallucination、错误 MCG pruning 和参数推断错误，PANGOLIN 生成 valid request test cases 后收集 response status 和 response content，并将前 100 个字符用于评估以控制反馈成本。系统预先收集 response/backend error information，用自动检查识别明显错误；对 unexpected outputs，则使用 LLM 辅助判断（来源：正文，Section 4.3.2）。

若 entry URI 返回 404 等 nonexistent request 错误，系统将其移出 request pool；若 URI 存在但参数需要修正，则把 error output、MCG nodes 和 parameter specifications 输入反馈流程，重新调整 pruning 与规格生成。最大 correction iterations 设置为 2；作者称 5 次重复实验结果高度相似，说明方法较稳定（来源：正文，Section 4.3.2）。

#### 4.3.3 Specification Directed Mutation

PANGOLIN 从三个维度指导 mutation。

Where to mutate：系统给参数分配 mutation probability。带 vulnerability type 的 mutable 参数优先级最高；nesting depth 越深优先级越高；NoMuta 参数优先级最低，因为这些值通常是 fixed values，修改可能破坏触达路径（来源：正文，Section 4.3.3）。

How to mutate：系统构建 static payload library，包含 LLM-generated payloads 和可绕过多类 sanitizers 的 payloads。若 specification 标记了潜在 vulnerability type，则优先选取对应 payload，并在 hierarchical tree structure 中按概率执行 replacement、concatenation 等 mutation operators，再恢复原始参数结构（来源：正文，Section 4.3.3；Appendix D）。

How many times to mutate：作者在实验中观察到 400 次 mutation 足以产生 LABRADOR 500 次 mutation 能产生的同类 alerts，因此为带 vulnerability label 的 seeds 分配 energy 400；无参数 seeds 分配 200；其他无漏洞标签 seeds 分配 300，以补偿 MCG pruning 或 LLM analysis 的 false negatives（来源：正文，Section 4.3.3）。

## 5. Implementation

PANGOLIN 原型由超过 8,000 行 Python 代码实现。系统用 binwalk 提取 firmware root filesystem，用 IDA Pro decompile binary programs，从 network traffic 收集 frontend requests，并使用 DeepSeek-V3 进行 dispatch code 分析和 parameter specification generation；LLM 并发线程数为 20，temperature 设置为 0.7（来源：正文，Section 5）。

publicly defined interfaces 的初始流量收集是唯一涉及人工干预的步骤。作者尝试过 automated crawler，但由于 valid requests 需要复杂参数约束和高度定制，效果不如手动收集 request packets（来源：正文，Section 5）。

PANGOLIN 还实现了 automated authentication，用于检测 token 过期并按 brand/model 自动刷新；实现 fuzz-breaking API filtering，在正式 fuzzing 前筛除会修改 IP、关机或重启设备的 API；实现 multiple exceptions detector，用于检测 command injection、DoS、buffer overflow、arbitrary file read 和 XSS 等漏洞类型（来源：正文，Section 5）。

## 6. Evaluation

评估围绕四个研究问题：RQ1 评估真实 multilingual IoT devices 上的漏洞发现效果；RQ2 与 LABRADOR 和 EAGLEYE 比较；RQ3 做 ablation study；RQ4 分析 LLM model choice 与 static extraction efficiency（来源：正文，Section 6）。

### 6.1 Experiment Setup

数据集包含 12 个 multilingual devices，覆盖 NAS、Camera、Integrated Router、WiFi Router、Wireless Controller、Wireless Extender、Card Router、Gateway Router 等类型，来自 HIKSEMI、TP-LINK、Cisco、Linksys、Netgear、Xiaomi、GL-iNet、Ruijie 等厂商。backend mode 包括 Binary、Binary+Lua、Binary+Lua+Python，所有测试都在 physical devices 上执行（来源：Table 1）。

Baselines 包括 LABRADOR 和 EAGLEYE。LABRADOR 是 IoT black-box fuzzing SOTA，基于 response string 到 sink point 的 distance 指导 mutation；EAGLEYE 是 hidden web interface exposure SOTA，通过 regular expressions 提取 routing tokens 并用 fuzzing 发现 hidden interfaces（来源：正文，Section 6.1）。

实验环境为 Kali system version 6.8.11，Intel Xeon Gold 6128 CPU 3.40GHz，48GB RAM（来源：正文，Section 6.1）。

### 6.2 RQ1: Effectiveness

PANGOLIN 总共报告 68 个漏洞，覆盖 CI、XSS、DoS、Leak、arbitrary file upload/download 等类型。作者保留前 30 个成功触发漏洞的 mutated test cases，并通过 direct execution 确认最终 PoC（来源：Table 2；正文，Section 6.2）。

按设备分布看，Linksys E5600 上发现 19 个漏洞，其中 CI 15 个、XSS 4 个；Ruijie EG105GW 上发现 9 个 CI；HIKSEMI MAGE20PRO 上发现 7 个漏洞，包括 CI、DoS 和 leak；GL-iNet 三个型号各发现 6 个 CI；Cisco IOS-XE(C) 和 IOS-XE(Isr) 分别包含 arbitrary file read/upload 与 CI 等漏洞（来源：Table 2）。

所有 68 个漏洞均已报告厂商并得到确认，其中 31 个获得 CVE/CNVD 等 IDs；CNVD-2025-14455 和 CNVD-2025-18467 获得最高 CVSS 10.0 分（来源：正文，Section 6.2；Table 8）。

### 6.3 RQ2: Comparison

#### PANGOLIN Vs. LABRADOR

在 24 小时测试中，LABRADOR 发现 23 个漏洞，PANGOLIN 发现 68 个漏洞，是 LABRADOR 的 2.96X；PANGOLIN static analysis extraction 总耗时 71.7 分钟，LABRADOR 为 1,367.4 分钟，平均快 19.1X（来源：Table 3；正文，Section 6.3）。

PANGOLIN 比 LABRADOR 多发现 45 个漏洞，且这些漏洞都来自 frontend 未定义的 hidden interfaces。LABRADOR 依赖 frontend 和 public documents 中的初始 seeds，也需要 traffic 中已有参数结构作为 mutation 基础，因此无法生成 hidden interfaces 的复杂参数结构（来源：正文，Section 6.3）。

效率上，LABRADOR 的开销主要来自 explicit string extraction、graph construction 和 distance measurement；PANGOLIN 通过 entry URI 直接定位 dispatch code，并使用本地多线程处理 scripts/binaries，因此 static extraction 更快。Cisco IOSD binary 较大时，LABRADOR 在 24 小时内未完成 static analysis，而 PANGOLIN 避免分析无关大 binary，快速完成提取（来源：Table 3；正文，Section 6.3）。

Figure 8 显示 PANGOLIN 漏洞发现曲线更陡，原因是 specification-guided fuzzing 能快速生成接近目标路径的输入，而 LABRADOR 需要在巨大输入空间中依赖 mutation 探索（来源：Figure 8）。

#### PANGOLIN-H Vs. EAGLEYE

为公平比较 hidden interface discovery，作者构造 PANGOLIN-H，只关注 hidden interfaces。总体上，PANGOLIN-H 发现 1,793 个 hidden interfaces，其中 17 个 bypass authentication，1,776 个 after authentication；EAGLEYE 发现 875 个 hidden interfaces，其中 14 个 bypass authentication，861 个 after authentication（来源：Table 4）。

在 6 个设备上，EAGLEYE 找到的 hidden interface 数量与 PANGOLIN-H 相同，但只发现 4 个漏洞，而 PANGOLIN-H 发现 14 个；另外 6 个设备上，EAGLEYE 没有发现 hidden interfaces，而 PANGOLIN-H 发现 918 个 hidden interfaces 并检测到 31 个漏洞（来源：Table 4；正文，Section 6.3）。

作者分析认为，EAGLEYE 依赖 response 获取参数和开发阶段异常输出，难以处理 complex parameter specifications、conditional checks、多字段 dispatch、multi-level structures、cross-language interactions、cross-file dependencies 等情况（来源：正文，Section 6.3）。

### 6.4 RQ3: Ablation Study

作者构造四个变体：PANGOLIN-Entry 去掉 entry URI recognition，只用 public interfaces；PANGOLIN-MCG 只从 handler point 初始代码片段生成参数规格，不使用 pruned MCG；PANGOLIN-Seq 不做 API sequence recognition；PANGOLIN-FB 不使用 feedback regulation（来源：正文，Section 6.4）。

完整 PANGOLIN 识别 2,856 组 parameter specifications，其中 2,253 组无明显 display errors，precision 为 78.89%，最终发现 68 个漏洞（来源：Table 5）。

PANGOLIN-Entry 只发现 23 个漏洞，相比完整 PANGOLIN 漏洞发现能力下降 66%；漏掉的漏洞全部来自 hidden interfaces，说明 entry URI recognition 对覆盖后端接口关键（来源：Table 5；正文，Section 6.4）。

PANGOLIN-MCG 只发现 24 个漏洞，比完整系统少 44 个；原因是很多相关参数不在 handler point 代码中，而是在后续 multilingual calls 的 hierarchical structures 中被解析。该结果说明 pruned MCG 对 parameter specification recovery 非常关键（来源：Table 5；正文，Section 6.4）。

PANGOLIN-Seq 发现 60 个漏洞，比完整系统少 8 个；漏掉的漏洞需要多个请求触发，并涉及 shared resources 或 enable 两类 sequence relationships（来源：Table 5；正文，Section 6.4）。

PANGOLIN-FB 第一轮无反馈规格 R1 发现 43 个漏洞，第二轮 R2 发现 49 个漏洞，完整系统发现 68 个漏洞；作者认为第二轮 feedback regulation 带来的提升比第一轮更明显（来源：Table 5；正文，Section 6.4）。

### 6.5 RQ4: Model Choice and Efficiency

作者比较 GPT-4.1-nano、Claude-3-5-haiku 和 DeepSeek-V3。三种模型最终都发现 68 个漏洞，但生成的无明显错误 parameter specifications 数量略有差异：GPT-4.1-nano 为 2,153，precision 75.39%；Claude-3-5-haiku 为 2,216，precision 77.59%；DeepSeek-V3 为 2,253，precision 78.89%（来源：Table 6）。

静态提取耗时由 entry map construction、MCG pruning 和 parameter specification generation 三部分组成。平均耗时分别为 13.3 秒、4.53 分钟和 73.6 秒，总平均时间为 5.98 分钟；主要开销来自 MCG pruning（来源：Table 7）。

作者认为 static analysis overhead 对实际使用是可接受的，而高质量 specifications 能为 multilingual IoT vulnerability discovery 提供多维度指导（来源：正文，Section 6.5）。

## 7. Discussion

在 vulnerability detection 方面，PANGOLIN 可以有效检测多种漏洞，但 buffer overflow coverage 仍需提升。对主服务是单个 binary 的设备，通过主服务 delay 监控 crash 可行；但 multilingual devices 中 binary submodule 的 overflow 不一定影响主服务，因此仅监控主服务 delay 不足。作者计划未来监控多个 submodules，以提升 binary components 中 buffer overflow 的检测能力（来源：正文，Section 7）。

在 fuzzing continuity 方面，PANGOLIN 使用 smart plug 自动重启设备，并过滤会修改 IP、更新 firmware 或 reboot 的 API，但部分接口仍会导致设备多次重启后无法正常重连，需要 factory reset 才能恢复。作者计划进一步分析原因、过滤更多危险 API，并实现 automated factory reset（来源：正文，Section 7）。

作者还讨论了 obfuscated/encrypted firmware 和 larger firmware scalability。对于 obfuscated firmware 需要先 deobfuscation；对于 encrypted firmware，可从关键版本、storage chip 或运行时内存中恢复解密后的 filesystem。作者认为只要设备暴露 HTTP/HTTPS 管理服务，PANGOLIN 通过 public URI 定位 dispatch functions、构建多级调用关系和用 LLM 识别语义模式，仍具备扩展潜力（来源：Appendix F）。

## 8. Related work

### 8.1 IoT Fuzzing

Gray-box fuzzing 方向包括 Firmadyne、FirmAE、FIRM-AFL、FirmFuzz、GreenHouse、HouseFuzz 等，重点在 firmware emulation/rehosting 和 coverage-guided fuzzing。但很多 IoT devices，尤其是 enterprise-level devices，难以可靠 emulation 或 rehosting。PANGOLIN 直接在 physical devices 上 fuzzing，因此更适用于这些场景（来源：正文，Section 8.1）。

Black-box fuzzing 方向包括 SmartTVs、Snipuzz、IoTFuzzer、SRFuzzer、Labrador、IoTScope、EAGLEYE，以及非 IoT 场景中的 ChatAFL 和 AutoRestTest。作者认为这些方法要么缺少 code semantics guidance，要么难以覆盖 hidden interfaces 和复杂参数结构；PANGOLIN 用 LLM-driven code analysis 与 specification-guided fuzzing 弥补这一点（来源：正文，Section 8.1）。

### 8.2 Static Analysis in IoT Firmware

IoT firmware static taint analysis 通常包含 source identification 和 taint propagation。SaTC 通过 frontend/backend shared keywords 识别 sources；LARA 使用 LLM-driven semantic relation 增强 source 识别；FITS 基于行为特征聚类函数；KARONTE、EmTaint、HermeScan、LuaTaint、MangoDFA 分别从 cross-component dataflow、indirect call recovery、optimized reaching definition、Lua taint analysis、sink-to-source pruning 等方向改进（来源：正文，Section 8.2）。

作者指出，这些工具通常 false positives 较高、需要大量人工验证，并且在限制于单一语言时无法进行 cross-language boundary analysis，因此难以处理真实 multilingual IoT devices（来源：正文，Section 8.2）。

## 9. Conclusion

论文提出 PANGOLIN，用 LLM agent 与 fuzzing 解决 multilingual IoT devices 中 cross-process 和 cross-language analysis 难题。PANGOLIN 直接在 physical devices 上测试，避免 emulation fidelity 或缺少 simulation environment 的问题，并通过 entry map、pruned MCG、parameter specification generation、feedback correction 和 specification-guided mutation 实现高效漏洞发现（来源：正文，Section 9）。

评估结果显示，PANGOLIN 在 12 个来自 8 个全球知名厂商的 multilingual IoT devices 上发现 68 个 0-day vulnerabilities，其中 31 个 vulnerability IDs 已分配（来源：正文，Section 9；Table 2；Table 8）。

## Ethical Considerations

作者声明研究只分析公开 IoT firmware，不涉及人类、动物、私人用户数据、环境系统、医疗或军事应用。所有测试不在公共环境中对受影响目标执行，且遵循 Menlo Report 中 Beneficence、Respect for Persons、Justice、Respect for Law and Public Interest 等原则（来源：正文，Ethical Considerations）。

作者采用 responsible disclosure：漏洞先报告给厂商，并在 patch 后才披露给 CVE/CNVD；论文避免公开 PoC exploits、payloads 或会降低攻击门槛的敏感技术细节。作者认为防御收益超过剩余 dual-use risks（来源：正文，Ethical Considerations）。

## Open Science

作者提供 source code 和 dataset，地址为 `https://doi.org/10.6084/m9.figshare.30904379`（来源：正文，Open Science）。

## Appendix A. Entry uri dispatch pattern

Appendix A 用 Figure 9 展示三类 entry URI dispatch patterns。Function dispatch pattern 中，URI 与 handler point 作为 custom registration function 参数注册；Data dispatch pattern 中，script 通过 dictionary、binary 通过 data segment 建立 URI 到 handler 的映射；Filename dispatch pattern 中，程序根据目录中文件名动态加载处理逻辑，entry URI 与 handler point 都对应文件名（来源：Figure 9；Appendix A）。

## Appendix B. Key Study

Appendix B 给出 PANGOLIN 完整流程示例。系统先从流量中的 interface information 定位 `UriHandler`、`confsys` 等 dispatch functions，并发现 hidden interface `/rest/confsys?action=change_sys` 对应 handler point `ChangeSysConf`；随后从该 handler 出发分析 `/sbin/sys` 中 `main`、`sub_02`、`sub_07`、`is_valid_ip`、`sub_09`、`sub_16` 等调用链，生成参数规格 `{"params":{"ip":"1.2.3.4","mode":"reg","url":"$(Payload)"}}`，并标记 `ip` 和 `mode` 为 `NoMuta`、`url` 为 `CI`，最终 payload 到达 sink 并触发漏洞（来源：Figure 10；Figure 11；Appendix B）。

## Appendix C. Vulnerability Identifiers

Appendix C 列出 PANGOLIN 发现漏洞的具体 IDs。总计 68 个漏洞中 31 个获得 CVE/CNVD IDs，涵盖 HIKSEMI、Cisco、Linksys、Netgear、Xiaomi、GL-iNet、Ruijie 等设备；例如 Linksys E5600 包含 CVE-2025-29223、CVE-2025-29226 至 CVE-2025-29231，以及 CVE-2025-45487 至 CVE-2025-45491 等（来源：Table 8）。

## Appendix D. Sanitizers and Payload Generation

作者发现直接把 sanitizer code 输入 LLM 会导致误判：可能把可绕过 sanitizer 判断为不可绕过，或反之；也可能识别出漏洞但生成无法绕过 sanitizer 的 payload。因此他们定义 strict and non-bypassable sanitizers 来约束 LLM 分析，例如单引号包裹且内部单引号被过滤/转义、双引号包裹且过滤特殊字符、命令/字符 whitelist、长度/类型/正则约束等（来源：Appendix D）。

同时，PANGOLIN 基于这些 strict sanitizers 的安全原则构造绕过 unsafe sanitizers 的 payload，例如利用单引号提前闭合、使用 `;$\`&"\` 等特殊字符、用 `${IFS}` 绕过空格检查。最终 fuzzing 会过滤不可触发的 false positives，并通过有限 mutation 缓解 LLM false negatives（来源：Appendix D）。

## Appendix E. Dependencies Among Modules

Appendix E 说明各模块依赖关系。Entry map construction 为 MCG 提供 handler points，并为 sequence identification 提供完整 backend URIs；MCG 是 feedback regulation 的媒介；Sequence Identification 负责对 entry URIs 按 parameter specifications 排序；Feedback module 调整 entry URI extraction、MCG pruning 和 parameter specification generation，避免无效 URI、LLM hallucination 和 pruning errors 持续影响 fuzzing（来源：Appendix E）。

## Appendix F. Scalability in complex firmware and the impacts of obfuscated/encrypted firmware

Appendix F 讨论复杂 firmware 和 obfuscation/encryption 的影响。更大 firmware 的主要挑战是 dispatch mechanism 更复杂、代码规模更大，但只要设备仍暴露 Web services 并通过 HTTP/HTTPS 管理配置，PANGOLIN 就可借助 public interfaces 中的 entry URI 定位 dispatch functions、构建 multi-level dispatch call relationships，并用 pruned MCG 和 feedback-driven refinement 生成语义有效测试用例（来源：Appendix F）。

对于 obfuscated firmware，需要先进行 deobfuscation。对于 encrypted firmware，作者建议可从关键 firmware versions、storage chips 或运行时内存中恢复未加密 filesystem（来源：Appendix F）。