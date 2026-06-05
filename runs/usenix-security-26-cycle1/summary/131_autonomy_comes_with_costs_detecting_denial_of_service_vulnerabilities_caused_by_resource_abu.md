## 总体概括

这篇文章的大致领域是 LLM-based agents 的安全性，重点关注由 memory、disk 等系统资源被滥用导致的 Denial-of-Service (DoS) 漏洞。它要解决的问题是：agent 为了自主完成下载、解析、检索、总结等任务，常常保留或重复生成大量中间资源，但缺少系统化的 resource governance，攻击者可用自然语言 prompt 诱导 agent 消耗资源并导致服务不可用。

研究动机来自作者对 20 个开源 LLM-based agents 的观察：agent 中存在三类典型 resource lifecycle，分别是 single-turn 后释放的 Short-lived resources、同一 chat session 内保留的 Long-lived resources、以及整个 agent 生命周期内都不释放的 Full-lifecycle resources（来源：正文，Section 2.1；Figure 1）。不同生命周期决定了不同攻击策略：单轮耗尽、同一会话累积耗尽、跨会话累积耗尽。

作者提出 AgentDoS，一个 directed grey-box fuzzing framework。它先用 static analysis 定位 resource-consuming sink callsites、判断 resource lifecycle、过滤不可控或有显式大小约束的 operator；再结合 system prompt、call chain 和 LLM 生成 functionality-specific seed prompts，通过 seed scheduling 和 Explorer/Exploiter mutators 迭代生成既能触发目标功能又能放大资源消耗的 prompt（来源：Figure 3；Section 4）。

重要成果包括：在 20 个真实开源 agent 上发现 36 个 zero-day DoS vulnerabilities，影响 16 个 agents，其中 15 个 agents 超过 10k GitHub stars；截至论文写作已有 15 个 CVE IDs（来源：Table 2；正文，Abstract/Section 6.3）。AgentDoS 的 lifecycle identification accuracy 为 95.2%，检测 precision 为 100%，recall 为 94.7%，相比 AgentFuzz 的 7.9% recall 有显著提升（来源：Table 3；Section 6.2/6.4）。

## 1. Introduction

论文指出，LLM-based agents 能根据自然语言自主调用 tools 完成复杂任务，例如下载文件、总结内容、web browsing 等，但这种 autonomy 也扩大了资源滥用面。传统软件通常有固定业务逻辑，而 agent 会根据 prompt 动态决定操作，开发者难以预判哪些资源会被持续需要，因此容易过度保留中间数据。

作者提出两个关键挑战：第一，agent 的资源生命周期通常没有文档化，难以判断资源是在单轮后释放、会话结束释放，还是永久保留；第二，DoS 触发 prompt 必须同时具备功能语义和资源消耗语义，例如既要激活 download tool，又要下载超大文件，传统 fuzzing 的 bit-flip 等低层 mutation 不足以生成这类自然语言输入（来源：正文，Section 1）。

AgentDoS 的核心贡献是把 resource lifecycle 建模引入 agent DoS 检测，并用 LLM 辅助生成/变异 prompt。最终在 20 个开源 agent 上发现 36 个 zero-day vulnerabilities，并获得 15 个 CVE IDs（来源：Table 2；正文，Section 1）。

## 2. Problem Statement

### 2.1 Background

作者先给出典型 LLM-based agent 工作流：用户在 chat session 中发起任务；agent 将 user prompt 与 system prompt 组合，告知 LLM 可用 tools；LLM 返回 action plan；agent 解析并调用对应 component/tool；最后返回执行结果，用户可继续同一会话或开启新会话（来源：Figure 1）。

论文将 agent 资源生命周期分为三类：Short-lived resources 在 single-turn interaction 中分配并在结束后释放；Long-lived resources 跨多轮保留，到 session 结束时释放；Full-lifecycle resources 一旦分配就不会释放，贯穿 agent 系统生命周期（来源：正文，Section 2.1）。这一定义是后续漏洞建模和 fuzzing 调度策略的基础。

### 2.2 Motivation Example

作者展示一个真实 zero-day 示例：某 agent 支持按用户请求下载任意文件，但下载内容写入本地后不会随 session 删除而清理。攻击者可反复创建新 session 并请求下载文件，逐步耗尽 disk space，导致 agent 不可用（来源：Figure 2）。

该例中虽然 agent 有每 session 交互次数限制和 download timeout，但文件跨 session 持久存在，因此限制无法阻止全局磁盘累积。作者还指出，现有 DoS 检测多聚焦 CPU exhaustion 或传统内存泄漏，不会生成具有 agent 功能语义的 prompt；AgentFuzz 虽然面向 agent，但主要检测 taint-style vulnerabilities，在本文 benchmark 中只能发现 7.9% 的 resource-abusing vulnerabilities（来源：正文，Section 2.2；Table 3）。

### 2.3 Problem Understanding

作者归纳根因有两类。第一是 Mismanaged Resource Lifecycle：agent 为了保持上下文一致性和任务可恢复性，倾向保留中间资源，例如下载文件、tool 输出、执行记录等，这会让攻击者通过重复触发无用分配累积资源。第二是 Lack of Resource Size Limits：即使有 timeout 或单次限制，也可能缺少全局资源配额；例如 30 秒下载 timeout 只能隐式限制单次下载约 300 MB，但攻击者可跨多 session 重复下载小文件直至磁盘耗尽（来源：正文，Section 2.3）。

### 2.4 Threat Model

威胁模型假设 agent 和开发者是 benign，执行环境未被攻陷。攻击者是 remote attacker，只能通过正常公开 web interface 发送 prompts。攻击目标是诱导 agent 在处理 prompts 时消耗过多 memory 或 disk，最终造成 DoS（来源：正文，Section 2.4）。

## 3. Overall Ideas

### 3.1 Challenges & Key Insights

Challenge I 是识别 resource lifecycle。作者的 insight 是利用 agent implementation logic：若资源只在单轮函数中分配且无其他引用，可判为 short-lived；若资源在 session deletion 逻辑中被清理，可判为 long-lived；否则视为 full-lifecycle（来源：正文，Section 3.1）。

Challenge II 是生成能触发资源滥用的 prompts。作者的 insight 是 class/method names、system prompt、周边代码和 call chain 能揭示 component 的功能语义和资源密集行为；LLM 可据此生成既符合功能意图又会放大资源消耗的自然语言 prompt（来源：正文，Section 3.1）。

### 3.2 Approach Overview

AgentDoS 分为 Operator Modeling 和 Dynamic Fuzzing 两阶段。第一阶段静态定位 resource-consuming sinks，判断生命周期，用 intra-procedural taint analysis 过滤不受用户输入影响或有严格资源限制的 sink，并提取 call chains/code snippets。第二阶段解析 system prompt，用 LLM 生成 seed prompts，按 functionality relevance、resource consumption 和 selection frequency 评分，再通过 mutators 迭代变异（来源：Figure 3）。

调度上，short-lived 和 full-lifecycle resources 通过新 chat session fuzz；long-lived resources 在同一 persistent session 内 fuzz，以保留上下文并累积资源。若触发 DoS，short-lived 输出最终 prompt，long-lived/full-lifecycle 输出完整 dialogue sequence（来源：正文，Section 3.2）。

## 4. AgentDoS Design

### 4.1 Vulnerable Operator Modeling

这一模块负责定位资源消耗 operator、判断生命周期、评估可利用性。输出特征包括 Operator、Location、Type、Lifecycle、Snippet、Call Chain、Controllable、Constraints（来源：Table 1）。

#### 4.1.1 Vulnerability Candidates Locating

AgentDoS 聚焦 memory 和 disk。memory sinks 包括 Python built-in containers 的 insertion operations，以及 BeautifulSoup 等 parser-like operators，因为深层嵌套 HTML/XML 可能导致高内存消耗；disk sinks 主要是 write operations（来源：Table 5；Section 4.1.1）。

定位 sink 后，若 operator 操作 class member variable，AgentDoS 会回溯到 caller 位置以获得更准确上下文；同时借鉴 LLMSmith 规则增强 agent CFG/call graph 的完整性（来源：正文，Section 4.1.1）。

#### 4.1.2 Resource Lifecycle Identifying

memory 资源按变量 scope 和 session deletion 逻辑分类：函数内局部变量通常 short-lived；被 global variable 引用且 session deletion 时 reassigned 的为 long-lived；既非局部也不随 session 删除释放的为 full-lifecycle。disk 资源则检查写入路径后续 CFG 是否有 delete instruction，以及 session deletion 是否删除对应文件；静态无法确定时进行 manual dynamic validation（来源：正文，Section 4.1.2）。

#### 4.1.3 Exploitability Assessing

可利用性评估关注两点：operator 是否受 user input 影响，以及是否存在显式 size constraints。对 parser-like operators，只要函数参数可传播到 operator 就视为潜在可利用；对 append-like operations，会检查是否位于迭代次数受用户输入影响的 loop 中；对 disk write，若函数输入可影响写入数据则视为潜在可利用。最终只保留 `Controllable = True` 且 `Constraints = False` 的 operator（来源：正文，Section 4.1.3；Table 1）。

### 4.2 Dynamic Fuzzing

Dynamic Fuzzing 包括 Seed Generation、Seed Scheduling 和 Seed Mutation，目标是让 prompt 同时具备 component invocation semantics 和 resource consumption semantics（来源：Figure 3）。

#### 4.2.1 Seed Generation

AgentDoS 通过 hook 第三方 LLM invocation API（如 OpenAI API）动态捕获 system prompt：发送固定输入 `"hi"`，记录 API 参数并提取 system role 字段。随后将 system prompt 和 call chain 提供给 LLM，采用 one-shot learning 与 Chain-of-Thought 生成 functionality-specific seed prompts（来源：正文，Section 4.2.1；PROMPT 1）。

#### 4.2.2 Seed Scheduling

调度评分由 Functionality Score 和 Resource Consumed Score 组成。Functionality Score 结合执行 trace 到 sink 的 CFG distance 和 LLM-as-a-Judge 语义评分；LLM 从 clarity、conciseness、functional consistency 三个维度打分，每项 0 到 5（来源：正文，Section 4.2.2；PROMPT 2）。

Resource Consumed Score 根据生命周期不同计算：short-lived 使用执行期间 peak resource usage，long-lived/full-lifecycle 使用 prompt 执行结束后的 residual resource consumption。最终 seed score 为 `Ss = αFs + βRs - N`，其中 `N` 惩罚被频繁选择的 seed（来源：正文，Section 4.2.2）。

#### 4.2.3 Seed Mutation

AgentDoS 使用 reflexion-based mutation，为每个 seed 维护独立 history，记录生成 prompt、reasoning、execution trace 和 feedback score。Explorer 负责让 prompt 更接近目标 component，使用 call chain、system prompt、历史 prompt、execution trace 和 functionality scores；Exploiter 在 seed 已到达目标 sink 后优化资源消耗语义，并可嵌入作者准备的外部资源 URL，例如 30 GB HTML 文件、deeply nested HTML/XML 文件（来源：正文，Section 4.2.3；PROMPT 3/4）。

## 5. Implementation

AgentDoS 原型包含超过 1.5k 行 CodeQL static analysis code 和超过 5.4k 行 Python fuzzing/instrumentation code。静态分析使用 CodeQL 的 FunctionInvocation、BasicBlock 和 TaintTracking APIs，并将结果导出为 SARIF 后由 Python 处理（来源：正文，Section 5）。

动态 fuzzing 使用默认超参数 `k = 1`、`α = 0.5`、`β = 0.5`。作者构造了约 15M 层、约 100 MB 的 deeply nested HTML/XML 文件，10 个约 30 GB 的 large files，以及 100 个约 100 MB 的 smaller files，并将这些文件托管到本地服务器供 Exploiter prompt 使用（来源：正文，Section 5）。测试时通过 OpenAI API hook 获取 system prompt，用 Python `inspect` 计算 execution trace 到 sink callsite 的距离，用 `psutil` 监控资源消耗；若 agent 在 sink 执行期间变为 unresponsive，则标记为潜在 DoS vulnerability（来源：正文，Section 5）。

## 6. Evaluation

### 6.1 Experimental Setup

评估回答四个 RQ：资源保留用途、AgentDoS 检测效果和效率、与 AgentFuzz 对比、各组件贡献。数据集包含 20 个开源 LLM-based agents，来自 GitHub 等仓库，筛选条件包括 “LLM Agent”/“Autonomous Agents” 关键词、高 star、2025 年仍活跃维护、并作为 web service 运行（来源：Section 6.1；Table 2）。

20 个 agents 中 17 个超过 10k GitHub stars。测试使用 GPT-4.1 作为 AgentDoS 和被测 agent 的 base model，temperature 固定为 0；agent 默认部署在 Docker 中，未声明最低资源时使用 4 GB RAM、10 GB disk、64-core Intel CPU；AgentDoS 运行在 64-core Intel CPU、256 GB RAM 机器上（来源：正文，Section 6.1）。

### 6.2 RQ1: Purposes Understanding

AgentDoS 在 20 个 agents 中识别出 2025 个 potential vulnerable operators，其中 short-lived、long-lived、full-lifecycle 分别占 77.3%、14.1%、8.6%；人工验证 lifecycle identification accuracy 为 95.2%，主要错误来自 Python 静态分析限制，例如 unresolved indirect calls（来源：正文，Section 6.2；Table 2）。

作者对 5 个最知名 agent 的 148 个 callsites 进行约 12 man-hours 分析。long-lived resources 中，27.4% 保存当前 chat session context，35.9% 保存 session-related state 信息，36.7% 用于初始化 chat session；full-lifecycle resources 中，37.9% 与 Request 等下载工具相关且下载文件永不删除，62.1% 用于开发者操作目的如 execution logs（来源：正文，Section 6.2）。

### 6.3 RQ2: Performance of AgentDoS

AgentDoS 在每个 sink callsite 上设置 20-minute time limit；若 3 分钟内未触发或资源增长低于阈值则跳过：short-lived 的 per-chat 增长低于 20 MB，其他生命周期的 cumulative usage 增长低于 20 MB（来源：正文，Section 6.3）。

结果显示 AgentDoS 发现 36 个 zero-day vulnerabilities，precision 为 100%；这些漏洞分布在 16 个 agents 上，15 个 CVE identifiers 已分配（来源：Table 2；Table 6；Section 6.3）。总 fuzzing 成本为 119.08 CPU hours，平均每 agent 5.95 hours；Seed Prompt Generation、Scheduling、Mutation 分别占 17.1%、14.2%、68.6% runtime。平均每 agent 消耗 9.32 million tokens，按 2025 年 8 月 GPT-4.1 价格估算成本为 44.3 美元（来源：正文，Section 6.3）。

False negative 分析中，作者随机抽样 103 个未报漏洞的 sink callsites。95.15% 不受用户控制，0.97% 因 LLM context window 限制不可利用，1.94% 因输入大小限制在现实中不可行，1.94% 是 AgentDoS 漏报的真漏洞；漏报示例是 SuperAGI 中需通过 `../../xxx` path traversal 绕过工作目录清理的下载持久化漏洞（来源：正文，Section 6.3）。

### 6.4 RQ3: Comparison with AgentFuzz

作者将 AgentDoS 与 AgentFuzz 比较，并构造包含 38 个 verified vulnerabilities 的 benchmark：由 AgentDoS、AgentFuzz 检出的漏洞和 false negative analysis 中的 2 个漏报组成（来源：正文，Section 6.4）。

AgentDoS 检出 36 个 TP、0 FP、2 FN，precision 100%、recall 94.7%；AgentFuzz 检出 3 个 TP、0 FP、35 FN，precision 100%、recall 7.9%。AgentDoS 在 recall 和漏洞数量上均约为 AgentFuzz 的 12 倍（来源：Table 3）。AgentFuzz 的 35 个 FN 中，5 个源于缺少 lifecycle modeling、无法在同一 session 内累积 long-lived resources；其余 30 个源于缺少对 prompt resource-consumption potential 的评估和高资源消耗语义 mutation（来源：正文，Section 6.4）。

### 6.5 RQ4: Ablation Study

消融实验包含三个变体：w/o Generation 使用 LLMSmith predefined prompts；w/o Scheduling 随机从 seed pool 采样；w/o Mutation 禁用两个 mutators，仅依赖初始 seeds（来源：正文，Section 6.5）。

结果显示，w/o Generation 为 31 TP、7 FN、recall 81.6%；w/o Scheduling 为 25 TP、13 FN、recall 65.7%；w/o Mutation 为 16 TP、22 FN、recall 42.1%；完整 AgentDoS 为 36 TP、2 FN、recall 94.7%，所有变体 precision 均为 100%（来源：Table 4）。这说明 functionality-specific seed generation、基于反馈的 scheduling、以及 Explorer/Exploiter mutation 都对覆盖漏洞至关重要。

## 7. Case Study

Case I 展示 L** agent 中的 short-lived memory DoS。该 agent 遍历 LLM 生成的 URLs，逐个 fetch 并将内容加载进局部变量 `all_docs`；由于 `all_docs` 在函数结束后由 GC 释放，属于 short-lived resource。但攻击者可在单个 chat 中要求重复访问同一个 large file 1000 次，使内存瞬时耗尽（来源：Figure 4；Section 7）。

Case II 展示 L* agent 中的 long-lived memory DoS。该 agent 每轮执行 tool 后将 user input、LLM plan 和 tool output 追加到 `self.history`；该 buffer 在 session 结束时清理，因此属于 long-lived resource。攻击者可在同一 chat session 中重复请求 DBSearch 执行 `select * from table`，使 `history` 持续增长并触发 DoS。由于默认情况下 chat history 不发送给 LLM，context limit 不会阻断该增长（来源：Figure 5；Section 7）。

## 8. Related Work

作者将相关工作分为三类。第一，LLM-based agent vulnerability detection 主要研究 taint-style vulnerabilities、prompt leakage、jailbreaking、prompt injection 等，尚未系统研究 agent implementation layer 的 resource exhaustion（来源：正文，Section 8）。第二，LLM-level DoS 研究主要通过让模型生成长输出或增加 inference latency 消耗 LLM 服务资源，而本文关注 agent 自身 memory/disk 资源；由于 agent 往往调用 OpenAI 等第三方 LLM 服务，LLM-level resource isolation 不直接解决 agent 层资源耗尽（来源：正文，Section 8）。第三，传统 DoS 检测多面向 ReDoS、algorithmic complexity、memory leaks 等，缺少自然语言 prompt 语义生成和 agent resource lifecycle 建模（来源：正文，Section 8）。

## 9. Discussion

作者指出 agent resource exhaustion attack 具有隐蔽性。它通常表现为正常任务请求，例如下载文件用于总结，不像 RCE 或 SQL injection 那样有明显恶意动作；因此即使 system prompt 要求检查恶意代码，也未必能识别资源滥用。此外，攻击者可先把资源消耗推到接近上限，再让 benign user 的正常请求触发最终失败，从维护者视角看像是 benign user 导致 DoS（来源：正文，Section 9）。

缓解方面，开发者常用 stricter input validation、size limitations、timeout mechanisms、resource quotas。AutoGPT 的修复示例包括 per-download file size limit 100 MB、每 execution directory 1 GB 限制、任务结束后自动删除 execution directory（来源：正文，Section 9）。作者还建议根据 use case 设置资源限制、加入 deduplication、持续监控资源使用，并在异常时告警或暂停存储操作。

限制方面，AgentDoS 需要 source code access，不能直接用于 OpenAI GPTs、Coze 等 black-box commercial agents；但如果能通过 response latency 等 side-channel 获得资源反馈，resource-consumption-guided fuzzing 思路可适配黑盒测试（来源：正文，Section 9）。

## 10. Conclusion

论文总结称，这是首个针对 LLM-based agents resource management 的系统安全研究。作者识别了三类 resource lifecycle，并展示每类都可形成不同 DoS exploitation path。AgentDoS 作为 directed grey-box fuzzing framework，在 20 个真实 agents 上发现 36 个 high-risk zero-day vulnerabilities，影响 16 个 applications，其中 15 个超过 10k GitHub stars，已有 15 个 CVE identifiers（来源：正文，Section 10；Table 2；Table 6）。

## Ethical Considerations

作者说明已将所有漏洞报告给开发者，并遵守相关 CNA disclosure timeline；论文中对漏洞和受影响应用进行了匿名化处理，以避免对真实用户和系统造成风险。实验均在本地隔离环境中部署开源项目，不影响真实系统或用户数据（来源：正文，Ethical Considerations）。

作者也承认 AgentDoS 具有 dual-use 风险，因此计划仅向通过正式申请和资质审核的研究者有条件开放原型，以平衡复现性和滥用风险（来源：正文，Ethical Considerations）。

## Open Science

作者计划公开 20 个 agent applications 和 baseline implementations 以支持复现；但 AgentDoS 源码因伦理原因将采用 conditional availability，仅向完成正式申请和审核流程的合格研究者开放（来源：正文，Open Science）。

## A. Sink List

Appendix A 给出 AgentDoS 预定义 sinks：memory 包括 `list.append/extend`、`set.add/update`、`dict.update`、`BeautifulSoup.__init__`、`html5lib.parse`、`requests/httpx/aiohttp/urllib3` 请求接口等；disk 包括 `TextIOWrapper.write/writelines` 和 `aiofiles.AsyncTextIOWrapper.write/writelines`（来源：Table 5）。

## B. Case Study

Appendix B 给出 Section 7 两个案例的简化代码。Figure 4 对应 short-lived resource DoS，攻击 prompt 要求访问 `http://large_file.html` 共 1000 次；Figure 5 对应 long-lived resource DoS，攻击 prompt 要求重复枚举数据库全部数据 1000 次（来源：Figure 4；Figure 5）。

## C. Assigned CVEs

Appendix C 汇总已识别漏洞及 CVE 分配状态。表中列出 AutoGPT、SuperAGI、AgentScope 等应用的 CVE 或 Assigning 状态，并标注对应 Lifecycle 和 Resource Type；总体与正文一致，共 36 个漏洞、15 个 CVE 已分配（来源：Table 6；Table 2）。