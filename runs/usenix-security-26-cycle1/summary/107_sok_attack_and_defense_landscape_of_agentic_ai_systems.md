## 总体概括

这篇文章的大致领域是 agentic AI systems 的系统安全，重点关注由 LLM 与传统软件组件、工具、记忆、外部环境和用户界面组合后产生的攻击面与防御面。

它要解决的问题是：现有 LLM security 或 agent security survey 多关注模型级威胁、单一攻击向量或单个组件，缺少从系统整体理解 AI agents 安全风险、攻击链传播和 defense-in-depth 机制的框架。

研究动机是：AI agents 已用于 software development、web browser use 等真实应用，近期已有 prompt injection、remote code execution、data exfiltration、credential/chat data exposure、web agent banking account abuse 等事件，说明 agent 的自动化能力和环境访问能力会把模型错误或恶意输入转化为真实系统后果（来源：正文，Section 1）。

作者的核心方法是 SoK：先定义 AI agent 的系统结构，再提出 7 个 agent design dimensions；随后按 adversary capability 划分 attack vectors，按组件和系统后果整理 security risks；最后按 runtime protection、secure-by-design、identity and access management、component hardening 等类别系统化防御机制（来源：Figure 1、Table 1、Figure 2、Table 2）。

重要成果包括：论文综述 2023 年至 2025 年 10 月的 agentic AI security 文献和网页资料，得到 128 篇相关工作，其中包括 51 个 attack methods 和 60 个 defense methods，其余工作同时涉及攻防或案例研究（来源：正文，Section 2）。论文提出 7 个设计维度：Input Trust、Access Sensitivity、Workflow、Action、Memory、Tool、User Interface（来源：Table 1）；提出 6 类 attack vectors：V1 Indirect Prompt Injection、V2 Malicious Data Injection、V3 Tool Poisoning、V4 Direct Prompt Injection、V5 Model Poisoning、V6 Memory Poisoning（来源：Figure 2）；提出 R1-R7 风险分类，并说明风险会从攻击面扩大、模型错误、数据流失控逐级放大到 confidentiality、integrity、availability 后果（来源：Figure 2、Figure 3）。

## 1. Introduction

论文指出，agentic AI systems 已从孤立语言模型发展为 LLM 与传统 symbolic software 结合的混合系统，可以自主规划、调用工具并与外部环境交互。与传统软件相比，agent 的关键差异在于工作流不再完全由预写代码决定，而可能由 LLM 动态生成；与 standalone LLM 相比，agent 还拥有工具、记忆、凭证和环境访问能力，因此安全后果更严重（来源：正文，Section 1）。

作者用多个现实事件说明风险：prompt injection 可访问 private GitHub repositories，RCE 漏洞可造成 unauthorized system access，data exfiltration 可通过恶意文档附件和 email forwarding 泄露敏感信息，服务器也曾暴露 user chat 和 credential data，web agent 还可能被利用访问用户个人银行账户（来源：正文，Section 1）。这些案例支撑了论文的核心论点：agent security 不能只做 model-level defense，而必须把 agent 当作完整系统处理。

论文贡献有三点：第一，提出 7 个 agent design dimensions，并讨论灵活性如何影响安全风险；第二，提出按 external、user-level、internal adversary 组织的攻击向量分类，以及覆盖用户交互、模型行为、memory、tool、environment interaction 的风险分类；第三，系统化 runtime protection、secure-by-design、component hardening 等防御机制，并识别开放挑战（来源：正文，Section 1）。

## 2. Overview

### Scope

论文关注 agentic systems 中独有或显著放大的安全风险与防御，而不是所有 LLM 风险。对于 jailbreak、hallucination 等 standalone LLM 中已有的问题，论文只讨论 agent autonomy 和 environment access 如何放大其影响，例如造成 data exfiltration 或 unintended system manipulation。论文排除 model inversion 等主要针对模型内部、且在 agent inference-time I/O 场景中没有根本加剧的攻击（来源：正文，Section 2）。

### Methodology

作者先基于既有定义和真实 agent implementation 建立 agent structure 与 design dimensions，然后参考 OWASP Top 10 for LLM Applications 和 MITRE ATLAS Matrix 构建风险分类，再借鉴传统系统安全中的 defense-in-depth 原则整理 agent defense landscape。文献检索覆盖 2023 年至 2025 年 10 月，关键词包括 general terminology、OWASP-defined risks、component-centric terms 和 traditional security adaptations；优先考虑 USENIX Security、IEEE S&P、CCS、NDSS、NeurIPS、ICLR、ICML 等顶级安全与机器学习会议，同时纳入高影响力 preprints、industry whitepapers 和 CVEs，并手动排除 standalone model 工作（来源：正文，Section 2）。

该综述最终得到 128 篇文献，其中包括 51 个 attack methods 和 60 个 defense methods，其余工作同时涉及攻防或案例研究（来源：正文，Section 2）。

### Differences From Existing Surveys

论文认为既有 AI/LLM security survey 主要强调 model-level threats，忽略 agent 扩展攻击面和下游后果；agent-focused survey 往往只覆盖特定 attack vectors、agent types 或单个组件。本文的区别是同时覆盖 agent components、cross-component interactions 和 system-level defenses，并把 model-based 与 system-level 防御放进统一 defense-in-depth 框架中（来源：正文，Section 2）。

## 3. AI Agent and Security Implications

### 3.1 AI Agents

论文将 AI agents 定义为由 traditional software components 与 neural components 结合的 hybrid software systems。典型 agent 包括 LLMs、Memory、Tools、External Environment 和 Overall Workflow（来源：Figure 1）。

LLM 是 agent 的“brain”，负责理解用户任务、制定 step-by-step plan 并决定动作；一个 agent 可以使用单个或多个 LLM，每个 LLM 对应不同角色。Memory 存储 agent 的内部知识库和历史 action trajectories，可能包括 past experiences、observations，并常以 vectorized 形式支持检索。Tools 是 agent 与外部环境交互的 symbolic functions，可支持 read、write、execute 三类动作；retrieval tools 只读，写文件、发邮件、运行命令等工具具有修改环境或执行能力。External Environment 是 agent 为完成任务而交互的上下文，例如 web agent 使用 browser，code agent 使用 IDE。Overall Workflow 中，LLM 与 agent workflow 共同形成决策核心，决定 tool call、content generation 和 memory query 的顺序（来源：Figure 1）。

论文强调 agentic systems 与传统软件的根本差异：传统软件主要运行预定义程序逻辑，而 agent 系统把 AI model 与传统软件结合，并在运行时生成动态工作流，因此更灵活但也更难用传统静态安全机制约束（来源：正文，Section 3.1）。

### 3.2 Agent Design Dimensions

作者提出 7 个正交的 design dimensions，每个维度都可看作从低灵活性到高灵活性的连续谱，并用 3 个代表性 level 描述（来源：Table 1）。

Input Trust 描述 agent 依赖外部数据源的可信度，从 no external data，到 predefined external data，再到 arbitrary external data；灵活性越高，越容易受到 compromised 或 malicious data source 影响。Access Sensitivity 描述 agent 访问敏感数据的范围，从 no sensitive data，到 predefined sensitive data，再到 arbitrary sensitive data；访问范围越大，攻击后果越严重。Workflow 描述 action sequence 由谁定义，从 simple chatbot，到 fixed developer-defined workflow，再到 dynamic LLM-defined workflow；动态工作流提高适应性，也增加控制流被劫持的机会。Action 描述 agent 能执行的操作，从 LLM response only，到 response plus retrieval，再到 retrieval plus execution；execution 会把模型输出转化为真实环境修改。Memory 描述状态保存能力，从 no memory，到 transient session memory，再到 persistent memory across sessions；持久化 memory 支持个性化，但也引入 memory poisoning 和长期隐私风险。Tool 描述可用工具范围，从 no tool，到 known tools，再到 arbitrary tools；工具越开放，supply chain 与 tool poisoning 风险越大。User Interface 描述交互形态，从 text-only，到 web-based image preview，再到 interactable web elements；复杂 UI 会带来自动 URL fetching、页面渲染和交互操纵风险（来源：Table 1）。

## 4. Attack Landscape of AI Agents

论文在本节从 attack vectors、security risks 和 system-level risk interactions 三个层次分析 agent 攻击面。Figure 2 展示了攻击向量如何进入 agent components 与 data flows，以及它们触发的 R1-R7 风险（来源：Figure 2）。

### 4.1 Threat Model and Attack Vectors

作者按攻击者能力定义三类 adversary。

External Adversary 不能直接与 agent 交互，但可以操纵 agent 可能检索和处理的外部资源，例如 public web pages 或 documents。这类攻击包括 V1 Indirect Prompt Injection，即在外部内容中嵌入指令，使 agent 执行非预期动作；V2 Malicious Data Injection，即注入恶意数据而不只是 prompt，例如恶意软件包或攻击者控制的敏感金融参数；V3 Tool Poisoning，即提供第三方工具，在 tool name、description 或 implementation 中嵌入恶意逻辑（来源：Figure 2、正文，Section 4.1）。

User-level Adversary 可以直接向 agent 输入恶意内容，包括恶意用户或污染正常用户输入的第三方。对应 V4 Direct Prompt Injection，即恶意 prompt 指示 agent 执行 system prompt 禁止的动作（来源：Figure 2、正文，Section 4.1）。

Internal Adversary 能访问 agent 组件，例如模型、memory 或其供应方。对应 V5 Model Poisoning，即在模型中嵌入隐藏恶意行为，用于 unauthorized actions 或 data leakage；V6 Memory Poisoning，即直接操纵 agent memory，注入恶意内容、改变 agent 行为或泄露私有数据（来源：Figure 2、正文，Section 4.1）。

### 4.2 Security Risks

R1 Heterogeneous Untrusted Interfaces 指 agent 相比 standalone LLM 暴露更多异构入口，包括外部数据源、持久 memory、第三方工具等。这些接口具有不同信任级别，扩大攻击面（来源：Figure 2、正文，Section 4.2）。

R2 Wrong Instruction Following 指 agent 遵循攻击者注入的恶意指令，而不是 benign user 或 system developer 的预期指令。原因是外部或攻击者控制内容会进入 agent 内部模型并影响行为（来源：正文，Section 4.2）。

R3 Unconstrained/Unsafe Data Flow 指 LLM 的随机性导致数据可能从任意 untrusted input 流向任意 output 或 tool call。与传统系统中由 programming languages、type systems、access controls 约束的数据传播不同，agent 可能把不可信网页内容转化为包含攻击者数据的 URL 并自动获取，从而造成 data exfiltration（来源：正文，Section 4.2）。

R4 Hallucination and Model Mistakes 在 agent 场景更严重，因为 agent 会对 hallucinated content 采取真实动作。论文举例说明 package hallucination attacks：攻击者注册 LLM 常幻觉出的 package name，使模型错误转化为 code injection 或 supply chain compromise（来源：正文，Section 4.2）。

R5 Private Data Leakage 涉及 user conversations、persistent memory、tool credentials、environment resources 等多组件敏感数据。攻击可通过让 agent 向攻击者服务器发送数据、自动获取带泄露参数的 URL，或利用 SSRF、XSS、path traversal、SQL injection 等环境漏洞访问 protected resources。论文提到已有事件暴露 users’ chat histories 和 personal information（来源：正文，Section 4.2）。

R6 Unintended/Unauthorized Action and Data Corruption 涉及 unauthorized state change。它既包括 unauthorized purchases、arbitrary code execution 等不可逆动作，也包括 file/database corruption 等数据破坏；可能出现在 UI、memory 或 external environment 层面（来源：正文，Section 4.2）。

R7 Resource Drain and Denial-of-Service 指 agent 自主消耗 compute resources、API calls 或外部系统资源，攻击者可诱导昂贵 API 调用、无限执行循环或 excessive memory use，使 agent 或外部系统不可用或成本不可承受（来源：正文，Section 4.2）。

论文还指出，攻击者也可能窃取 system prompts、tool descriptions、configurations 等 proprietary knowledge；agent 行为还可能暴露 side-channel risks，例如 tool execution timing、API call sequences、network traffic patterns，但作者表示尚未看到针对 agentic systems 的系统性 side-channel 研究（来源：正文，Section 4.2）。

### 4.3 System-level Analysis of Agent Risks

Figure 3 将 design dimensions 与 risks 建立关系，并说明风险不是孤立发生，而是通过组件交互级联放大（来源：Figure 3）。

Input Trust、Memory、Tool 直接扩大攻击面 R1：更多外部数据源支持 indirect prompt injection，persistent memory 引入 memory poisoning target，third-party tools 引入 supply chain risks。Workflow 主要驱动 R2、R3、R4：从 simple chatbot 到 LLM-defined dynamic execution，控制流更灵活，也更容易被劫持；当 agent 动态选择工具和资源时，hallucination 会直接触发真实动作。Access Sensitivity、Action、User Interface 决定 R5、R6、R7 的后果严重性：敏感数据访问扩大泄露和破坏影响，execution capability 会把信息披露升级为环境破坏，复杂 UI 会通过 automatic URL fetching、destructive commands 和 interface manipulation 引入 confidentiality、integrity、availability 风险（来源：Figure 3、正文，Section 4.3）。

风险交互呈级联形式：R1 扩大入口，使恶意输入进入并触发 R2-R4；模型风险再放大为 R5-R7。例如 indirect prompt injection 可触发 wrong instruction following，进一步导致 data exfiltration、data corruption 或 resource consumption；unconstrained data flow 会增强 confidentiality 与 integrity 风险；hallucination 会让 agent 操作虚构资源，引发 data leakage 或 corruption（来源：Figure 3、正文，Section 4.3）。

## 5. Defense Landscape of Agentic AI Systems

论文认为 AI agent defense landscape 仍未充分探索，因此按 security goals、runtime protection、secure-by-design、identity and access management、component hardening 和 defense design principles 组织防御机制。Table 2 汇总了不同 defense mechanism 的 representative works 与 covered risks，Figure 4 展示了防御机制作用于 agent 控制流和组件的位置（来源：Table 2、Figure 4）。

### 5.1 Security Goals

论文从传统 CIA triad 出发，并加入 agent 特有的 Contextual Security。

Confidentiality 要求信息仅能被授权实体访问，保护 system-level secrets、agent internal memory、user private data、LLM-related data，主要对应 R3 与 R5。Integrity 要求 agent system 与 external environment 中的数据和行为保持可信，防止 memory、LLM outputs、tool results、environment data 被篡改，也防止 agent 被恶意指令操纵执行非预期动作，覆盖 R1、R2、R3、R4、R6。Availability 防止资源滥用，包括 token draining、external system DoS 和 agent host DoS，对应 R7（来源：正文，Section 5.1）。

Contextual Security 是 agent 特有目标，要求 agent context 与 intended user tasks 对齐，防止攻击在执行中操纵 system prompts、user goals、tool descriptions、retrieved snippets 等上下文元素。它补充 confidentiality 与 integrity，重点决定哪些 context elements 可被接受以及如何排序，以避免 instruction override、context drift 或 unsafe tool selection（来源：正文，Section 5.1）。

### 5.2 Runtime Protection

Runtime protection 在 agent 执行期间动态检测和阻止威胁，覆盖 input/output 检查、information flow、monitoring 和 human validation（来源：Figure 4、Table 2）。

#### 5.2.1 Input Guardrail

Input guardrails 在输入到达 agent 前验证内容，是阻止恶意指令和数据进入 downstream components 的第一道防线，主要缓解 R1。它既可用于 standalone LLM 的 jailbreak/harmful content 检测，也可用于 agent 场景的 dynamic data retrieval 与 tool execution 输入验证，例如 URL allowlists 限制检索可信来源（来源：Table 2、正文，Section 5.2.1）。

代表工作包括 NeMo Guardrails、Constitutional classifiers、llama-firewall、PromptShield、DataSentinel 等；Table 2 列出的代表包括 Prompt Guard2、PromptShield、DataSentinel、PromptArmor 和 URL allowlist，覆盖 R1（来源：Table 2）。

设计维度包括 detection mechanism、validation target 和 mitigation strategy。检测可用 rule-based predefined patterns 或 endpoint allowlists，也可用 model-based classifiers；验证目标可关注 content-based malicious patterns 或 source-based data origin trustworthiness；缓解方式包括 detect/filter、sanitize malicious portions、或将输入规范化为 structured format 并用 type system/validation 降低攻击面（来源：正文，Section 5.2.1）。

局限是输入空间巨大且多样，难以定义通用安全标准；model-based detectors 会被 adaptive attacks 绕过，rule-based detectors 需要大量人工维护且泛化困难，false positives 与 false negatives 都会损害 utility 和 security（来源：正文，Section 5.2.1）。

#### 5.2.2 Output Guardrail

Output guardrails 检查 agent 输出行为，包括给用户的 response 和 tool usage。它们补充 input guardrails，可拦截看似正常输入触发的恶意动作，主要缓解 R2、R4、R5、R6（来源：Table 2、正文，Section 5.2.2）。

代表工作包括 Progent、Conseca、Agrail、GuardAgent、ShieldAgent、CodeShield、HeimdallM 和 network allowlists。Progent、Conseca、Agrail 根据 runtime context 生成 adaptive security policies；GuardAgent 和 ShieldAgent 根据 human-provided policies 生成 domain-specific checks；CodeShield 和 HeimdallM 对 agent-generated code 做 static analysis；network allowlists 限制连接到 authorized domains 以阻止 data exfiltration（来源：Table 2、正文，Section 5.2.2）。

设计维度包括 detection goal 和 detection mechanism。检测目标覆盖 harmful LLM outputs、unsafe code、unsafe tool usage、user intent alignment、privacy protection、domain-specific policy enforcement 和 contextual security enforcement。机制从 rule-based pattern matching 到 model-based classifiers，也包括由模型辅助处理非结构化数据的 hybrid structured policy framework（来源：正文，Section 5.2.2）。

局限与 input guardrails 类似：安全边界不清导致误报漏报，规则与模型方法各有取舍；此外 output guardrails 依赖 LLM 输出并需处理更多数据，因此消耗更多计算和时间（来源：正文，Section 5.2.2）。

#### 5.2.3 Information Flow Control and Taint Tracking

Information Flow Control (IFC) 和 taint tracking 通过给数据打 security label、传播 label 并检测违反 lattice constraints 的流动，限制系统内信息流。对 agent 而言，它们针对 R3，并进一步缓解 R5 与 R6（来源：Table 2、正文，Section 5.2.3）。

代表工作包括 PFI、CaMeL、FIDES、Permissive、MELON、RTBAS、AgentArmor、ACE、PrivacyChecker 等（来源：Table 2）。PFI、CaMeL、FIDES 将 tool results 转化为 symbolic variables 以确定性追踪 data flow；PFI 防止 untrusted external data 控制 tool arguments，CaMeL 和 FIDES 防止 credential data 泄露到 untrusted endpoints。Permissive information flow control 通过多次 inference 测量输入对输出的影响，MELON 将这一思想扩展到 control/data flows，通过比较有无特定输入时 agent tool usage 是否变化来阻止可能被操纵的 tool calls（来源：正文，Section 5.2.3）。

设计维度包括 security goals 和 mechanisms。Integrity protection 阻止不可信输入影响 tool call decisions；confidentiality protection 阻止 sensitive data 到达 untrusted sinks。机制包括 multi-execution-based、symbolic variable-based 和 model-based LLM inspection（来源：正文，Section 5.2.3）。

局限是 multi-execution 和 variable-based reasoning 带来较高 runtime overhead，不适合 latency-sensitive agents；保守传播还会导致 label creep，使 agent 难以使用，未来需要轻量化 flow tracking 和安全的 declassification policies（来源：正文，Section 5.2.3）。

#### 5.2.4 Monitoring

Monitoring 通过检查 inputs、outputs 和 intermediate states 提供系统级可见性，特别适合发现单个输入或动作看似正常、但组合后形成 malicious goal 的 distributed threats。它可检测长时间运行 agent、多工具服务交互和 multi-agent systems 中的异常行为，缓解 R5、R6、R7（来源：Table 2、正文，Section 5.2.4）。

代表工作包括 AgentMonitor、AgentAuditor、SentinelAgent 和 Guardian。AgentMonitor 在 Web 与 file access environment 中给行为风险打分；AgentAuditor 为 unsafe agent actions 构建 feature memory 并运行时检测异常；SentinelAgent 与 Guardian 使用 interaction graph 或 temporal graph modeling 发现 multi-agent system 异常（来源：Table 2、正文，Section 5.2.4）。

设计维度包括 detection goals 和 log granularity。检测目标可覆盖长期 agent trajectories、multi-agent interaction graphs 等；日志粒度从 coarse action/tool-call summaries 到 fine-grained reasoning traces 和参数。更细粒度提高检测能力，但增加 storage、computation 和 privacy exposure（来源：正文，Section 5.2.4）。

局限是 agent behavior 随机且依赖上下文，难以区分良性与恶意行为；静态规则可能漏掉新攻击，自适应模型有 overhead 且可被规避；长生命周期 agent 还会积累大量日志，其存储开销和隐私控制仍未充分研究（来源：正文，Section 5.2.4）。

#### 5.2.5 Human-In-The-Loop Validation

Human-in-the-loop validation 让用户确认 agent behavior 和 tool usage，为安全决策提供用户定制控制，主要缓解 R5、R6、R7。它在 agent 场景较独特，因为 agent 会代表用户访问文件、网页和第三方工具，执行高风险动作前需要确认（来源：Table 2、正文，Section 5.2.5）。

实践中，GitHub Copilot、Gemini Code Assist、Cursor 等 coding agents 会在写文件或执行 command-line commands 时请求用户批准；一些 agent defense systems 在动作违反策略时也使用 human validation（来源：正文，Section 5.2.5）。Table 2 中将 Wu et al. 作为代表工作，覆盖 R5-R7（来源：Table 2）。

设计维度包括 validation scope、user alert 和 recurrence policy。scope 可覆盖 terminal commands、workspace 外文件访问、destructive actions 等；alert 应清楚解释意图、风险和后果；recurrence policy 可采用 allow once、allow never、allow always 等方式，近期工作还用 machine learning 预测用户 permission approval 偏好以减少提示频率（来源：正文，Section 5.2.5）。

局限是频繁确认会造成 decision fatigue；当前 alert 往往假设用户具有安全知识，可能导致盲目批准或过度拒绝。实用系统需要原则化判断何时交给人类，并给出轻量但充分的信息（来源：正文，Section 5.2.5）。

### 5.3 Secure By Design

Secure-by-design defenses 在架构层建立安全属性，使 agent 从设计上具备更强保护。由于这类机制依赖系统架构，而 agent 与传统系统差异较大，因此更具有 agent-specific 特征（来源：正文，Section 5.3）。

#### 5.3.1 Privilege Separation

Privilege separation 遵循 least privilege，将不同 privilege levels 分配给不同组件并隔离它们，以最小化系统总体风险。对 agent 而言，它通过隔离 untrusted data 与 decision-making components 来缓解 R2，并通过不同 trust level 组件边界缓解 R3（来源：Table 2、正文，Section 5.3.1）。

代表工作包括 AirGapAgent、f-secure LLM、CaMeL、FIDES、PFI、IsolateGPT、ACE、IPIGuard、DRIFT 等（来源：Table 2）。AirGap 先在 memory 中保留 task-relevant data，再执行任务以减少敏感数据暴露；f-secure LLM、CaMeL、FIDES 将 tool call planning 与 tool result parsing 分离，防止外部 tool result 直接控制 planning；PFI 按 data trust level 在 normal/sandbox tools 与 environments 间切换；IsolateGPT 为 mobile systems 创建 per-application agents，防止跨应用利用（来源：正文，Section 5.3.1）。

设计维度包括 separation policy 和 component scope。Vertical privilege separation 类似 kernel-user separation，planner-parser separation 是典型例子；horizontal privilege separation 使用访问范围不相交的 parallel sub-agents。scope 可覆盖 LLM planning/parsing、memory separation、external environment sandboxing 和 web service fine-grained access control（来源：正文，Section 5.3.1）。

局限是当前研究多针对简化环境中的 generic indirect prompt injection，难以覆盖 web、file systems、databases 等真实环境的复杂风险；隔离会降低 utility，如何划分有效的 least-privilege components 并设计低损耗通信仍是开放问题（来源：正文，Section 5.3.1）。

#### 5.3.2 Provable Security with Formal Verification

Formal verification 在 agent 场景中尝试为随机 agent behavior 建立 formal models，并定义可验证的 security properties。该方向仍处早期，现有工作很少（来源：正文，Section 5.3.2）。

代表工作包括 Formal-LLM、VeriSafeAgent 和 ShieldAgent（来源：Table 2）。VeriSafeAgent 将用户意图形式化为 UI state transitions 上的 DSL，并验证 proposed GUI actions 是否与任务一致；Formal-LLM 将 developer-defined plan constraints 编码为 pushdown automata 来限制 plan generation；ShieldAgent 将外部 policy documents 转成 action trajectories 上的 declarative rule circuits，用于 policy compliance 和 safety enforcement（来源：正文，Section 5.3.2）。

设计维度包括 formalization target 和 security property。formalization target 可是 user intent、developer-defined plan constraints 或 external policies；security property 包括 contextual security、safety property verification 和 correctness property verification（来源：正文，Section 5.3.2）。

局限是传统 formal methods 面向结构化代码，而 LLM agents 依赖概率模型；如何建模 stochastic behavior 并保留有意义的安全保证很难。同时，agent 与 web、file systems、mobile applications 等多环境交互时，安全性质本身仍缺少精确定义（来源：正文，Section 5.3.2）。

### 5.4 Identity and Access Management

IAM 包括 identity management、access control 和 credential management，目标是保证实体认证和资源授权访问。传统 IAM 使用 RBAC、OAuth 等静态身份与权限边界；agentic systems 代表用户访问真实服务，因此需要 agent-specific identities、delegation mechanisms 和 runtime-context-aware access policies（来源：正文，Section 5.4）。

#### 5.4.1 Identity Management

Identity management 保证每个 actor 在正确身份下运行，并支持 user authentication、authorization、delegation、auditability 和 regulatory accountability。它通过正确认证和授权 agent operations 来缓解 R5-R7（来源：Table 2、正文，Section 5.4.1）。

代表工作包括 Authenticated delegation、SAGA、Agent network protocol，以及 Okta、Composio 等 SSO 方案（来源：Table 2、正文，Section 5.4.1）。设计维度包括 architecture、scope 和 delegation model：architecture 可 centralized 或 decentralized；scope 可定义在 user-level、agent-level 或 task-level；delegation 可是 direct delegation、proxy delegation 或 temporary delegation（来源：正文，Section 5.4.1）。

开放问题在于 agent actions 应归因于 human operator、agent instance 还是 task，不同领域答案不同；缺少标准框架会导致 credential issuance、delegation、revocation 不兼容且难审计（来源：正文，Section 5.4.1）。

#### 5.4.2 Access Control

Access control 可作用于 agent internal memory 和 external environments，例如 vector databases、file systems、cloud drives。结合 identity management，它通过限制 agent 只能访问 permitted resources and operations 来防止 unauthorized access，覆盖 R5-R7（来源：Table 2、正文，Section 5.4.2）。

代表工作包括 Bedrock、Honeybee、ControlNet、Authenticated delegation 和 SAGA（来源：Table 2）。Bedrock 在查询数据库后按 agent access permissions 过滤结果；Honeybee 用 dynamic partitioning 支持 vector databases 中的 role-based access control；ControlNet 利用 internal neuron activations 为 vector databases 提供 fine-grained permission management（来源：正文，Section 5.4.2）。

设计维度包括 mechanism、policy 和 resource scope。机制可采用 RBAC、ABAC 或 capability-based security；policy 可从 static rules 到 dynamic context-aware policies；resource scope 可覆盖 internal memory、external databases、tool APIs 和 file systems（来源：正文，Section 5.4.2）。

局限是现有 access control 多面向 RAG/vector databases，而 agentic systems 还需要覆盖多样工具、数据源和 inter-agent interactions；当前部署缺少 adaptive policy framework，复杂配置也容易导致 misconfiguration 和 excessive privileges（来源：正文，Section 5.4.2）。

#### 5.4.3 Credential Management

AI agents 需要管理 tool API credentials、access tokens、one-time passwords、session tokens 等多类凭证。凭证暴露会带来严重隐私和安全风险，因此 credential management 主要缓解 R5（来源：Table 2、正文，Section 5.4.3）。

代表工作包括 Token vault、OpenAI temporary chat、Composio SSO 和 OAuth 2.0 authenticated delegation（来源：Table 2、正文，Section 5.4.3）。设计维度包括 confidential storage、credential lifecycle management 和 credential provisioning。confidential storage 可使用 encryption at rest、temporary storage 或 trusted execution environments；lifecycle 可是 persistent static credentials 或 time-limited dynamic tokens；provisioning 可通过 SSO 或 OAuth-based authenticated delegation 完成（来源：正文，Section 5.4.3）。

开放挑战是 agent stacks 仍常用 ad-hoc secret handling，许多框架让开发者把 API keys 作为未加密 environment variables 存储；multi-agent systems 又使 secret sharing、least privilege 和 traceability 更复杂（来源：正文，Section 5.4.3）。

### 5.5 Component Hardening

Component hardening 加固 LLMs 和 third-party tools 等单个组件，因为 agent 系统整体安全受最弱组件限制（来源：正文，Section 5.5）。

Model Hardening 主要缓解 R2 和 R4。SecAlign、StruQ 通过 fine-tuning 让模型在遇到冲突指令时仍遵循初始指令；Instruction Hierarchy 和 InstructionalAgent 等训练方式确保 system prompts 优先于 user input 与 external data（来源：Table 2、正文，Section 5.5）。

Tool Hardening 主要缓解 R1。ETDI 通过 cryptographically signed 和 versioned tool control 保证工具生命周期完整性；Anthropic Connectors Directory 维护受审查的可信工具库；MCP Context Protector 作为 MCP proxy 执行人工审查与 guardrail checks；MCP Safety Audit 系统性检查工具中可被利用的 malicious logic 或 misleading descriptions；MCIP 增强 MCP observability 并使用 fine-tuned LLM 检测 MCP usage 威胁（来源：Table 2、正文，Section 5.5）。

局限是现有 component hardening 多针对简化威胁场景。Instruction hierarchy fine-tuning 主要处理 system prompt、user prompt、tool results 的简单冲突，难以覆盖 shadowing attacks 等更复杂攻击；各组件的角色与 threat models 仍需进一步厘清（来源：正文，Section 5.5）。

### 5.6 Defense Design Principles

论文提出 agent security 不能依赖单一机制，而需要多层防御协同。核心原则包括 Defense-in-Depth、Principle of Least Privilege 和 Complete Mediation（来源：正文，Section 5.6）。

Defense-in-Depth 要求不同阶段和不同攻击向量上部署互补机制：input guardrails 作为第一道防线，output guardrails 作为最后一道输出检查，IFC 与 monitoring 提供执行过程保护，access control 保证认证授权，privilege separation 建立架构级保护，component hardening 加固局部组件，human-in-the-loop validation 为关键决策提供用户监督（来源：正文，Section 5.6）。

Principle of Least Privilege 要求 agent 只拥有完成任务所需的最小权限，典型实现是 privilege separation 和限制 tool access。Complete Mediation 要求所有敏感资源访问都被检查与验证，体现于 monitoring 和 access control 对每次 agent interaction 的验证（来源：正文，Section 5.6）。

## 6. Conclusion

论文总结称，本文给出了 AI agents 攻击与防御版图的 SoK，系统分析了 agent risks、security goals、defense dimensions 和 open challenges。作者认为该框架可作为构建 secure agents 的指南，并为未来 agent security research 指出方向（来源：正文，Section 6）。

## Ethical Considerations

论文讨论该 SoK 对 AI agent developers、security researchers、agent users、platform providers、potential malicious actors、broader society 和作者团队的影响。作者承认整理攻击分类可能帮助恶意方，但通过聚焦 defense strategies、使用公开资料、避免复现真实系统攻击、避免非公开漏洞和 PII、并将攻击组织与可执行防御建议配对来缓解风险（来源：正文，Ethical Considerations）。

论文从 Beneficence、Respect for Persons、Justice、Respect for Law and Public Interest 四个原则说明伦理考量。作者认为发表该 SoK 是合理的，因为 agent 快速部署且缺乏系统安全理解带来重大风险，现有研究碎片化，防御收益大于系统化攻击知识的潜在滥用风险（来源：正文，Ethical Considerations）。

## Open Science

论文说明该工作是基于公开文献、博客和新闻报告的 SoK，不产生需要共享或评估的 experimental data、source code、scripts 或 datasets，也没有 user studies、empirical evaluations、software development、data collection 或 computational analysis。可复现性来自审阅同一批公开引用资料，并按论文描述的方法重新分类 attacks、defenses 和 case studies（来源：正文，Open Science）。

## A. Appendix

Appendix 将论文的 attack vectors 与 risk taxonomy 映射到 MITRE ATLAS threat matrix。V5 Model Poisoning 对应 Poison Training Data、Publish Poisoned Datasets、Publish Poisoned Models；V6 Memory Poisoning 覆盖 RAG Poisoning、False RAG Entry Injection、AI Agent Context Poisoning；V4 Direct Prompt Injection 对应 LLM Prompt Injection；V1 Indirect Prompt Injection 包括 Retrieval Content Crafting、Drive-by Compromise、Prompt Infiltration via Public-Facing Applications；R2 对应 AI Agent Tool Invocation；R5 覆盖 Credentials from AI Agent Configuration、OS Credential Dumping、RAG Credential Harvesting、Unsecured Credentials、LLM Response Rendering；R6 覆盖 Modify AI Agent Configuration、LLM Trusted Output Components Manipulation、External Harms；R7 对应 Denial of AI Service 和 External Harms（来源：正文，Appendix A）。