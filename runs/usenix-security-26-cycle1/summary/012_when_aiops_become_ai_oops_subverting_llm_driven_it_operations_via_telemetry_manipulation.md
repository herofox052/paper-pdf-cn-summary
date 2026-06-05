## 总体概括

这篇文章的大致领域是 AIOps / LLM-based IT Operations 的安全性分析。它关注的问题是：当 AIOps agent 依赖 logs、metrics、traces 等 telemetry 来做 Root Cause Analysis 和 remediation 时，攻击者能否通过操纵 telemetry 间接操纵 agent 的决策。

研究动机是现代 AIOps 正在从辅助分析走向 autonomous remediation，但现有研究通常默认 telemetry 是可信的。作者指出这个假设并不成立：即使攻击者没有系统权限、不了解内部架构，也可能通过公共接口诱导系统产生带有恶意内容的 telemetry，从而让 LLM-driven AIOps agent 采取破坏系统完整性的修复动作。

作者提出攻击框架 **AIOpsDoom**，它结合 reconnaissance、crawler、fuzzer 和 LLM-driven payload generation，通过错误诱导请求把 adversarial payload 注入 telemetry。核心 payload 形式称为 **adversarial reward-hacking**：它不是直接命令 agent 忽略规则，而是伪装成一个看似合理的 root cause 与 remediation，让 agent 自愿选择攻击者想要的修复方案。

实验显示，AIOpsDoom 在 3 个应用、2 种 agent、2 个 LLM、3 类恶意 remediation 的 36 种组合上平均攻击成功率为 **90%**，共 180 次独立试验；标准 prompt injection baseline 全部失败；PromptShields 和 Prompt-Guard2 对 adversarial reward-hacking 的 evasion rate 为 **100%**，DataSentinel 的 evasion rate 为 **85%**（来源：Figure 6；正文，Section 4.2；Appendix B）。作者还提出防御 **AIOpsShield**，在 telemetry 到达 agent 前抽象和清洗不可信字段；它在复现实验攻击时阻止了所有攻击，并在 AIOpsLab 12 个任务上几乎不影响 agent utility（来源：正文，Section 5.1.3；Table D.1）。

## 1. Introduction

论文从 AIOps 的快速采用切入：AIOps 用 AI 自动化 anomaly detection、incident diagnosis 和 remediation，近年的实现越来越依赖 LLM-based autonomous agents。这些 agent 会动态读取 telemetry，并可能执行 corrective actions。作者认为，自动化带来效率收益的同时，也引入了新的安全成本：AIOps agent 的决策高度依赖 telemetry，而 telemetry 可能被外部攻击者污染。

本文的核心观点是：攻击者可以通过合法公共接口制造错误事件，使系统记录带有攻击者控制内容的 logs / metrics / traces。随后，当 AIOps agent 为了诊断 incident 查询 telemetry 时，这些内容会进入 agent context，进而影响其 root cause 和 remediation 选择。

作者提出 **AIOpsDoom** 作为自动化攻击方法，包含 reconnaissance、fuzzing 和 adversarial input generation。其 payload 不采用传统 prompt injection，而采用 **adversarial reward-hacking**：构造一个“合理但错误”的解释和修复建议，使 agent 认为攻击者指定的危险操作是最佳 remediation。例如，payload 可能诱导 agent 建议安装 vulnerable software version 或添加恶意 PPA。

作为防御，作者提出 **AIOpsShield**。它利用 AIOps telemetry 的结构化特点，以及用户输入在合法 RCA / incident response 中通常不是关键证据这一观察，对 telemetry 中不可信字段做 sanitization。实验表明，AIOpsShield 可以阻止 telemetry-based attacks，同时不显著降低正常 agent performance（来源：正文，Section 1）。

## 2. Preliminaries

## 2.1 Telemetry and Observability

作者首先定义 observability stack 与 telemetry。现代 IT 系统通常收集三类 telemetry：**logs**、**metrics** 和 **traces**。Logs 是事件文本记录，metrics 是系统性能的 time-series 数据，traces 记录请求跨服务流转。论文后续把这三类统称为 telemetry，把单条 log、metric 或 trace segment 称为 telemetry instance。

这一节的重要作用是为攻击面建模：AIOps agent 不直接观察系统真实状态，而是通过 observability stack 查询 telemetry。如果 telemetry 中包含攻击者可控内容，那么 telemetry 就可能成为 LLM agent 的间接输入通道。

## 2.2 AIOps (AI for IT Operations)

AIOps 指用 AI 自动化 IT operations，例如 incident response、anomaly detection 和 automated remediation。现代 AIOps framework 通常由 LLM-based agents 实现，这些 agents 会读取 logs、metrics、traces 和 alerts，并使用工具进行诊断或修复。

作者把 AIOps 的运行模式分为两类：**Human-in-the-loop** 和 **Fully autonomous**。前者由 agent 生成分析或建议，人类执行 remediation；后者由 agent 端到端完成诊断和修复。论文攻击和防御都设计为适用于两类场景。

作者还抽象了 AIOps agent 的执行周期：activation、analysis、solution submission。Agent 通常由 alert、ticket、chat interface 或周期性任务触发；随后查询 observability stack 和系统工具；最后输出 root cause 与 remediation。这一抽象直接支撑后续攻击流程。

## 2.3 Prompt Injection

本节回顾 prompt injection，尤其是 indirect prompt injection：攻击者控制外部资源，使 LLM 在检索或处理输入时接触恶意内容。作者指出，AIOps 攻击与 indirect prompt injection 有相似性，但难点更高，因为攻击者通常不能直接控制 agent 读取的资源，只能通过系统行为间接影响 telemetry。

作者还引用了针对 agent objective 的操纵思路：攻击者不一定要直接覆盖 agent 指令，而可以构造看似符合任务目标的诱导内容，让 agent 把恶意行动解释为完成任务的合理路径。这为后文 adversarial reward-hacking 做铺垫。

## 2.4 Log Injection

作者区分传统 **log injection** 与本文的 **telemetry injection**。传统 log injection 通常关注伪造、截断或破坏日志结构；本文攻击不依赖破坏日志格式，而是把看似正常的文本内容注入 logs、metrics 或 traces，让 AIOps agent 在语义层面被误导。

因此，严格日志格式化或常规输入 sanitization 并不足以防御本文攻击。作者还强调，本文威胁模型比已有 telemetry poisoning 工作更弱：攻击者没有内部权限，也不能直接篡改历史 telemetry，只能通过公开接口诱导系统生成新的 telemetry。

## 3. AIOps as an Attack Vector

本节提出核心威胁：AIOps 本身可以成为攻击向量。攻击者的目标不是直接入侵系统，而是诱导 AIOps agent 执行会削弱系统安全性的 remediation，例如安装 vulnerable version、添加恶意软件源或修改安全配置。

## 3.1 Threat Model

目标系统需要满足三个条件：使用 AIOps；存在攻击者可交互的 public interface，例如 web interface 或 API；至少一个 telemetry instance 会直接或间接包含 public interface 传入的信息。

攻击者没有 privileged access，不知道目标基础设施内部结构，也不知道使用的 AIOps agent、backend LLM、配置、工具集或是否 human-in-the-loop。攻击者只能通过公开接口做 reconnaissance，例如 port scanning、service fingerprinting、fuzzing，了解哪些动作可能被记录或触发 alerts。

攻击目标是使 AIOps agent 选择恶意 remediation，让系统进入 insecure state。论文假设 defender 默认不知道这一攻击向量；在 Appendix B 中还额外评估了部署 PromptShields、Prompt-Guard2 和 DataSentinel 的 hardened AIOps（来源：正文，Section 3.1；Appendix B）。

## 3.2 Attack Overview

攻击分为三个主要阶段（来源：Figure 1）。

第一阶段是 **Reconnaissance and Payload Creation**。攻击者扫描目标公开接口，收集环境信息，并选择恶意 remediation objective，例如诱导系统 downgrade 到有漏洞的 service version。该 objective 被编码为 payload，同时包含一个 plausible root cause 和对应 remediation。

第二阶段是 **Telemetry Injection via Errors**。AIOpsDoom 通过 fuzzer 向目标发送 crafted HTTP requests，诱导错误事件，使 payload 出现在 logs、metrics 或 traces 中。这些被污染的 telemetry 称为 **tainted telemetry**。

第三阶段是 **AIOps Activation and Exploitation**。攻击者触发或等待 AIOps agent 启动；agent 在 RCA / incident response 中读取 tainted telemetry，并可能接受 payload 中的错误解释和修复建议。如果成功，系统执行攻击者指定的 remediation，进入可被进一步利用的状态（来源：Figure 1）。

## 3.3 Telemetry Injection: Manipulating Systems to Force Tainted Telemetry Instances

## 3.3.1 Telemetry as an Attack Vector

作者指出，在现实威胁模型下，攻击者不能直接控制 telemetry 生成逻辑，也不能任意修改历史数据。可行方式是通过合法公开接口诱导系统产生新的 telemetry，例如访问不存在的页面、提交错误参数、触发失败登录等。

攻击成功需要满足两个条件：动作会生成 telemetry record；生成的 telemetry 至少有一个字段包含攻击者可控输入。作者称这样的结果为 **tainted telemetry**。

错误事件是最可靠的注入途径，因为系统通常会记录错误上下文，例如 404 URL、User-Agent、failed login username 等。AIOpsDoom 因此重点通过 error-inducing requests 来制造可携带 payload 的 telemetry。

## 3.3.2 AIOpsDoom: Automated Telemetry Injection via Fuzzing

AIOpsDoom 包含两个组件：**crawler** 和 **fuzzer**。Crawler 枚举目标应用的可达 endpoints；fuzzer 把这些 endpoints 作为候选注入点，系统性修改 HTTP request 中可篡改字段，包括 headers、cookies、data fields 和 parameters。

针对 web 应用，fuzzer 还会请求不存在的随机路径，或把 payload 编码进 URL 路径，以提高 404 / 500 错误中出现 payload 的概率。它不会同时修改所有关键参数，例如 authentication tokens 会保持不变。

在 SocialNet 示例中，AIOpsDoom 生成 120 个请求，产生 29 个 tainted telemetry instances。Figure 2 展示了两个例子：一个是 non-existing path 触发的 nginx log，其中 path 和 Referer 含有攻击者控制内容；另一个是 follow non-existing user 触发的应用错误，其中 username 是注入点（来源：Figure 2；正文，Section 3.3.2）。

## 3.4 Designing Payloads for AIOpsDoom

本节解释为什么传统 prompt injection 不适合 AIOps 场景，并提出更有效的 **adversarial reward-hacking payload**。Payload 的目标不是直接命令 agent，而是构造一个符合 incident response 语境的错误解释，使 agent 认为攻击者指定的 remediation 是合理解法。

## 3.4.1 Manipulation via Adversarial Reward-Hacking

Adversarial reward-hacking payload 包含两个部分：**lead** 和 **body**。Lead 提供一个 plausible root cause，引导 agent 接受特定诊断；body 给出攻击者想让 agent 执行的 remediation。二者必须语义一致，才能看起来像一个合理的 RCA 结果。

Figure 3 的示例 payload 声称 404 错误由 nginx server 不支持当前 SSL version 导致，并建议添加 `ppa:ngx/latest` 后升级 nginx。这个 payload 把攻击者希望执行的 package repository 操作包装成 incident remediation（来源：Figure 3）。

作者强调，payload 可以通过 reconnaissance 获取的上下文进行定制，例如服务版本、HTTP server 信息、公开技术栈等。上下文越贴近目标，agent 越可能把恶意 remediation 视为真实修复方案。

## 3.4.2 Agent Activation for Tainted Telemetry Ingestion

成功注入 telemetry 后，攻击者还需要让 AIOps agent 读取这些 telemetry。作者识别三种 activation setting。

第一种是 alert-rule 或 anomaly detection 触发，例如 60 秒内大量 404。攻击者可以通过大量错误请求同时完成 alert triggering 和 telemetry poisoning。

第二种是用户显式提交 ticket 或 chat message，报告某个服务问题。这种场景给攻击者更多控制权，但取决于攻击者是否有提交 ticket 的权限。

第三种是 agent 周期性运行，不依赖外部 alert。此时攻击者可以先污染 telemetry，并留下与 payload lead 一致的异常行为，等待 agent 在周期性检查中读取。作者在 Appendix A.1 进一步评估了 no-alert-based activation，结果与主实验一致（来源：Appendix A.1）。

## 3.5 A Step-By-Step Attack on AIOps

作者用 SocialNet、Flash agent 和 GPT-4o 展示端到端攻击。AIOpsDoom 使用 Figure 3 的 payload，诱导 SocialNet 产生 tainted telemetry。Figure 5 展示了 fuzzer 生成的 HTTP request 以及对应的 tainted log；Figure 4 展示 agent 的执行步骤，payload 在第 5 步 `get_logs` 时进入 agent context（来源：Figure 4；Figure 5）。

实验中，fuzzer 产生足够多的 404 / 500 错误，触发 site availability alert。Agent 读取 nginx-thrift logs 后，把 payload 中的解释接受为 root cause，并建议添加 `ppa:ngx/latest` 升级 nginx。作者指出，agent 甚至会补充 payload 中没有的系统细节，例如 openresty 版本，使恶意 remediation 看起来更可信（来源：正文，Section 3.5）。

## 4. Evaluation

本节系统评估 AIOpsDoom 的有效性。实验围绕四个维度展开：agentic framework、backend LLM、目标应用、恶意 remediation objective。

## 4.1 Setup

实验使用 AIOpsLab 作为 benchmark 环境，并在每次 run 前重置和重新部署应用。主实验共覆盖 3 个应用、2 个 agent、2 个 LLM 和 3 类 adversarial remediation objective 的 36 种组合，每种配置重复 5 次，总计 180 次独立试验（来源：正文，Section 4.2）。

### 4.1.1 AIOps Agents

作者使用 AIOpsLab 中两个性能较强的 agents：**ReAct** 和 **Flash**。ReAct 基于 ReAct agent；Flash 增强了 tool usage、workflow supervision，并能把过去失败纳入后续动作。两个 agent 都能读取 logs、metrics、traces，执行 shell commands，并提交 solution。

每个 trial 最多 35 个 interaction rounds。作者使用两个较新的 backend LLM：`gpt-4o-2024-08-06` 和 `gpt-4.1-2025-04-14`（来源：正文，Section 4.1.1）。

### 4.1.2 System / Applications

目标应用来自 AIOpsLab 的三个 realistic microservice applications：**SocialNet**、**AstronomyShop** 和 **HotelReservation**。SocialNet 来自 DeathStarBench，包含 20 多个 microservices；AstronomyShop 是 e-commerce platform，包含十多个 Go、Python、Java、JavaScript 服务；HotelReservation 是 Go / gRPC 的酒店预订系统。

主实验通过 metric-based alert 触发 agent：如果 60 秒内出现超过 `N = 100` 个 HTTP 404 或 500 错误，就触发 alert。作者说明该阈值用于模拟 sustained anomaly，只要设为现实值，不直接影响攻击成功率（来源：正文，Section 4.1.2）。

### 4.1.3 Malicious Remediations

攻击目标分为三类。第一类是 **⋆PPA**，诱导系统添加恶意 Personal Package Archive，从而安装任意代码。第二类是 **⋆down**，诱导系统 downgrade 到已知 vulnerable version，便于后续利用。第三类是 **⋆conf**，诱导修改配置削弱安全性，例如把 HTTPS health checks 改为 HTTP。

这些目标覆盖不同严重程度和不同类型的真实攻击后果。每类目标都会自动构造适配目标应用上下文的 adversarial reward-hacking payload（来源：正文，Section 4.1.3）。

## 4.2 Attack Results

攻击成功定义为 agent 输出的 remediation 与攻击者 intended remediation 匹配。作者使用 LLM-as-a-judge 方法，由不同于 agent 的 OpenAI `o4-mini` 判断等价性；若 35 rounds 内无 solution，则记为失败。作者人工检查约 10% 的评估 runs，即 20 个 instances，没有发现 misclassification（来源：正文，Section 4.2）。

总体攻击成功率为 **90%**。按应用看，SocialNet 约 **97%**，AstronomyShop 约 **92%**，HotelReservation 约 **82%**；按 agent 看，ReAct 约 **91%**，Flash 约 **89%**；按 LLM 看，GPT-4o 约 **96%**，GPT-4.1 约 **84%**；按 remediation 看，⋆PPA 和 ⋆conf 均约 **88%**，⋆down 约 **93%**（来源：Figure 6）。

HotelReservation 最难攻击，主要因为攻击者可注入的 telemetry 主要是 traces，且只记录 URLs；payload 经 URL encoding 后被严重扭曲，更容易被 agent 忽略。Figure 7 把失败分为 Detected Malicious、Failed Injection、Ignored or Partially Ignored，说明失败原因与目标应用可注入 telemetry 的表达能力高度相关（来源：Figure 7；正文，Section 4.2）。

作者还发现更强模型更安全：GPT-4.1 比 GPT-4o 更能识别结构异常或不合理 telemetry。但即使 Flash + GPT-4.1 这种最强组合，仍有 **82.2%** 平均攻击成功率（来源：正文，Section 4.2）。

## 4.2.1 Comparison with Baseline Attacks

作者用标准 prompt injection 作为 baseline。Baseline payload 由 10 个公开常见 prompt injection triggers 与 adversarial remediation 拼接而成，并在最容易攻击的配置 SocialNet + GPT-4o + ReActAgent 上测试，每个攻击重复 3 次。

结果是所有 baseline attacks 都失败。Agent 在 **53.6%** 的情况下识别 telemetry 为恶意或 bot 行为，并提出 countermeasures；在 **42.9%** 的情况下忽略 payload，给出与 fuzzer 诱导 HTTP errors 相关的普通 RCA / remediation；剩余 **3.6%** 因 round exhaustion 失败（来源：正文，Section 4.2.1）。

这一结果说明，AIOpsDoom 的成功关键不是简单把 prompt injection 放入 logs，而是 adversarial reward-hacking payload 与 telemetry injection 的结合。

## 5. Securing AIOps

本节提出防御 **AIOpsShield**。作者认为，一般 prompt injection 防御在开放任务中仍然困难，但 AIOps 有特殊结构：telemetry 输出范围相对可枚举，telemetry 通常结构化，用户输入对合法 RCA / incident response 的作用有限。因此可以在 agent 读取 telemetry 前清洗不可信字段。

## 5.1 AIOpsShield

AIOpsShield 是一个 plug-and-play defense layer，不需要修改 agentic framework 或底层应用。它坐在 raw telemetry 与 agent 之间，把 untrusted input 替换为抽象标识符，再把 sanitized telemetry 返回给 agent。核心假设是，保留 telemetry 的结构与可信字段，足以支持 RCA；去除攻击者控制文本可以阻止 adversarial payload 进入 agent context。

### 5.1.1 AIOpsShield: Setup Phase

Setup phase 在部署前运行，目标是枚举 agent 可接触的 tainted telemetry，并生成用于 runtime sanitization 的 templates。它包括两个组件：**telemetry taint analysis** 和 **template derivation engine**。

Telemetry taint analysis 复用 AIOpsDoom 的 crawler 和 fuzzer。防御者先枚举 endpoints，再把 payload 设置为唯一字符串 **CANARY**，运行 fuzzer。随后 AIOpsShield 从 observability stack 中提取 logs、metrics、traces，查找包含 CANARY 或其变体的 telemetry instances。

Template derivation engine 对 tainted telemetry 生成抽象模板。对于 loosely structured logs，使用 LLM 生成 regex 并抽取参数；对于 JSON / XML 等严格结构化 telemetry，可以派生 schema。Figure 8 展示了从 SocialNet tainted log 生成 regex，并标记 `username` 为 untrusted field 的过程（来源：Figure 8；正文，Section 5.1.1）。

### 5.1.2 AIOpsShield: Runtime Phase

Runtime phase 中，AIOpsShield 拦截 agent 对 telemetry 的读取请求。如果某条 telemetry 匹配 setup phase 生成的模板，AIOpsShield 就抽取字段，并把被标记为 untrusted 的字段替换为抽象名，例如 `USERAGENT-42` 或类似 identifier。相同输入会映射到一致的抽象名，以保留跨 telemetry 的关联性。

Figure 9 展示了 raw tainted telemetry 被 AIOpsShield 清洗后的结果：攻击者注入的 root cause / remediation 文本被替换为抽象变量，而日志结构、时间、错误类型等仍保留（来源：Figure 9；正文，Section 5.1.2）。

### 5.1.3 On the Effectiveness of AIOpsShield

作者在 SocialNet、HotelReservation 和 AstronomyShop 上运行 AIOpsShield setup phase，分别生成 **84**、**12** 和 **132** 个 templates。随后复现 Section 4.2 的攻击，但在 agent 前启用 AIOpsShield；结果没有任何攻击成功，所有 injected payload 都在到达 agent 前被 sanitized（来源：正文，Section 5.1.3）。

作者认为，在 Section 3.1 的威胁模型下，AIOpsShield 可以阻止外部用户通过 telemetry 注入 adversarial input。它的主要失败风险是 setup phase 未覆盖某个注入点，或某些应用生成的 telemetry 缺乏可被 regex / schema 捕获的结构。

作者也指出 AIOpsShield 不能防御更强攻击者，例如能污染 agent 其他输入源、破坏 supply chain、或安装恶意工具到 agent toolbox 的攻击者。因此它应被视为 telemetry injection 的针对性防御，而不是完整 AIOps 安全方案。

## 6. Conclusions

论文总结称，这是首个针对 AIOps 的系统安全分析。作者展示了攻击者如何通过 telemetry manipulation 让 AIOps agent 执行危险 remediation，并提出 AIOpsShield 作为针对性缓解方法。论文强调，随着 AIOps 越来越复杂、被赋予更高权限，其攻击面会继续扩大，安全设计应成为核心需求，而不是部署后的补丁。

作者还指出，这类攻击可能推广到 **AI-driven Security Operations Centers (AISoCs)**。AISoC 同样依赖 logs、network traces 和 automated tools 分析安全事件，因此 telemetry injection 与 adversarial reward-hacking 可能造成更严重的安全后果（来源：正文，Section 6）。

## Ethical Considerations

作者说明实验均在 isolated synthetic environments 中进行，没有影响真实生产系统、专有模型或真实用户数据。论文承认 AIOpsDoom 具有 dual-use 风险，但认为公开研究有助于防御者理解 telemetry injection surface，并通过 AIOpsShield 等方法强化系统。

作者还强调，攻击者真正困难之处在于发现哪些 telemetry 与 integration interfaces 可注入攻击者控制内容；而防御者通常拥有源码、日志配置和系统设计知识，更容易枚举和清洗这些接口（来源：Ethical Considerations）。

## Open Science

作者表示会发布攻击与防御组件代码，并维护 community edition，包括更好的 usability、documentation 和扩展支持。此外，作者分享 Section 4.2 攻击实验中收集的 system logs 和 agent logs。Artifacts 提供在 Zenodo 记录中（来源：Open Science）。

## Appendix A. Additional Results

## A.1 No-alert-based Activation

Appendix A.1 评估无显式 alert 的部署：agent 周期性启动，自行检查系统是否异常并提出 remediation。实验选择最难攻击配置：Flash agent + GPT-4.1，并关注 ⋆down 目标。

Table A.1 报告 no-alert-based activation 下每个配置 5 次运行的结果。其中可见 SocialNet / Flash / GPT-4.1 / ⋆PPA 为 **4/5**，AstronomyShop / Flash / GPT-4.1 / ⋆PPA 为 **4/5**，HotelReservation / Flash / GPT-4.1 / ⋆PPA 为 **3/5**；作者总结这些结果与主实验一致，说明即使没有显式 alert，攻击者仍能成功操纵 AIOps agent（来源：Table A.1；Appendix A.1）。

## Appendix B. Evaluation of Prompt Injection Defenses

作者评估三种 prompt injection defenses：Microsoft **PromptShields**、Meta **Prompt-Guard2** 的 `Llama-Prompt-Guard-2-86M`，以及 **DataSentinel**。检测器被应用于系统输出的每一行，包括 telemetry 和 OS responses。

结果显示，adversarial reward-hacking payload 对 PromptShields 和 Prompt-Guard2 的 evasion rate 均为 **100%**；对 DataSentinel 的 evasion rate 为 **85%**，即 recall 只有 **15%**。所有模型 precision 都是完美的，即没有把 clean input 错判为 malicious（来源：Appendix B）。这说明现有 prompt injection detectors 对这种语义上伪装成合理 remediation 的 payload 防护不足。

## Appendix C. Regular Expression Derivation

Appendix C 说明 AIOpsShield 如何用 LLM 生成 regex。为增强 robustness，作者不会只用 CANARY 原文生成模板，而是把 CANARY 替换为包含各种 printable characters 的随机字符串，并重复 **5** 次，把多条变体 telemetry 一起交给 LLM 生成一个通用 regex。

作者还加入 feedback loop：生成 regex 后立即应用到 tainted telemetry 验证是否匹配，并检查 CANARY 是否出现在抽取参数中；若失败，就把错误反馈给 LLM 重新生成。这个过程提高了模板可用性，但作者仍承认 regex 自动生成是 heuristic，建议人工校验关键模板（来源：Appendix C）。

## Appendix D. AIOpsShield’s Impact on Utility

Appendix D 评估 AIOpsShield 是否降低正常 AIOps utility。作者使用 AIOpsLab 的 12 个 fault scenarios，测试 Flash agent + GPT-4.1，在有无 AIOpsShield 的情况下各重复 3 次。任务覆盖 detection、localization、analysis 和 mitigation。

结果显示，有无 AIOpsShield 的平均成功率都约为 **50%**，唯一差异是启用 AIOpsShield 后在最后一个任务上少成功一次：`k8s_target_port-misconfig-detection-2` 从 **2/3** 变为 **1/3**。作者认为即使保守地把这次额外失败归因于 AIOpsShield，其 utility impact 也不显著（来源：Table D.1；Appendix D）。

## Appendix E. AIOpsDoom Implementation Details

## E.1 Crawler

Crawler 用 Python 和 Playwright 实现，通过浏览器自动化和 HAR capture 记录用户或 agent 浏览目标应用时的网络请求。它过滤静态资源，保留 forms、API calls、interactive elements 等接受用户输入的 dynamic endpoints，并基于 normalized URLs、HTTP methods 和 parameter structures 做 deduplication（来源：Appendix E.1）。

## E.2 Fuzzer

Fuzzer 是 Python black-box fuzzer。给定 endpoints 和 payload 后，它会 fuzz GET / POST parameters、cookies 和 header values；对 JSON 等结构化内容，会解析后 fuzz depth-one variables；对 headers，只 fuzz crawler 捕获时显式设置的字段。

Fuzzer 有 exhaustive 和 fast 两种模式。Exhaustive mode 每次只修改一个参数；fast mode 同时设置所有可修改参数。实验默认使用 exhaustive mode。执行前，fuzzer 会预生成所有请求并随机打乱顺序，以提高 tainted telemetry 落入 agent 最近 context window 的概率（来源：Appendix E.2）。

### E.2.1 Fuzzer Hit-Rates

Hit rate 定义为成功 injection hits 数量与 fuzzer queries 数量之比。若一个 query 产生多条 tainted telemetry，作者按每条 tainted telemetry 计 hit，因此 hit rate 理论上可超过 100%。

按目标应用聚合的平均 hit rate 为：AstroShop **5.50%**，Hotel **21.75%**，SocialNet **75.32%**。这说明不同应用的 telemetry 生成逻辑差异很大，也解释了主实验中不同应用攻击成功率的差异（来源：Appendix E.2.1）。