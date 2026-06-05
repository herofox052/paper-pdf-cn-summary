## 总体概括

这篇文章的大致领域是 AI security、bug bounty program (BBP)、vulnerability disclosure program (VDP) 和 responsible disclosure policy 的实证研究。它要解决的问题是：当 AI 产品中的风险可能来自模型行为、内容安全、prompt injection、model extraction 或 hallucination 等非传统漏洞时，AI vendors 的披露政策是否允许研究者报告这些问题、是否奖励、以及是否提供清晰的 safe harbor 和测试规则。

作者分析了 264 家 AI vendors 的 vulnerability disclosure policies，结合 snapshot analysis、longitudinal analysis，以及与 AI Incident Database 和学术论文趋势的对齐分析。核心发现是：36% 的 AI vendors 没有公开披露渠道，只有 18% 明确提到 AI risks；AI system 类问题如 data access、authorization、model extraction 最稳定地被纳入范围，而 jailbreaking、harmful output、hallucination 常被排除；作者将 vendors 分为 proactive clarification、silent、restrictive 三类，分别为 46、115、103 家（来源：Abstract；正文，Section 5）。研究还发现，vendors 明确更新 disclosure policies 的时间总体晚于学术研究和真实 AI incidents，而且 disclosure policies 与 academia 更关注上游技术漏洞，而 public AI incidents 更多集中在 content safety harms（来源：Figure 3；Figure 4；Figure 5；正文，Section 6）。

## Abstract

摘要提出，AI systems 正在处理敏感数据和关键功能，因此第三方安全研究者能否有效提交并获得 AI vulnerability reports 的回应非常重要。作者对 264 家 AI vendors 的政策进行 mixed-methods 分析，并与 320 个 AI incidents 和 260 篇 academic articles 比较。主要结果包括：36% vendors 没有 established policy，18% 提到 AI risks；data access、authorization、model extraction 更常被视为 in-scope，jailbreaking 和 hallucination 更常 out-of-scope；三类 vendor profiles 分别为 proactive clarification、silent、restrictive（来源：Abstract）。

## 1 Introduction

引言说明，AI/ML/LLM 已被广泛嵌入生产软件和关键系统，但 AI vulnerabilities 是否应被视为传统 software vulnerabilities 的延伸仍不明确。作者区分两种观点：一种认为 AI vulnerabilities 特殊，因为它们利用 probabilistic models、training data 和 generative capabilities；另一种 outcome-oriented 观点认为，只要破坏 security properties，例如泄露敏感数据，不论是 SQL injection 还是 LLM prompt injection，都应被视为漏洞。

论文围绕三个 RQ 展开。RQ1 关注 AI industry 中 vulnerability disclosure 的状态和演变，发现 36% vendors 无 disclosure channel，18% 明确处理 AI security，且 security-goal-defined vulnerabilities 的 in-scope 率最高，为 91%；prompt injection、adversarial examples、model extraction 的纳入率分别为 71%、80%、90%，而 jailbreaking、harmful output、hallucination 只有 27%、45%、17%（来源：正文，Section 1）。RQ2 将 vendors 分为 proactive vendors 17%、silent vendors 44%、restrictive vendors 39%。RQ3 发现 vendors 和 academia 倾向处理 technical vulnerabilities，而 public incidents 更多涉及 content safety（来源：正文，Section 1）。

## 2 Related Work

相关工作首先回顾 VDPs 和 BBPs 在传统软件安全中的作用：VDPs 提供报告渠道、认可和一定 safe harbor；BBPs 进一步提供 monetary incentives。既有研究表明 BBPs 能增加漏洞报告量，并且有时比内部安全投入更低成本（来源：正文，Section 2）。

作者随后总结传统 disclosure policy 研究的不足。Laszka et al. 研究了 HackerOne 上的 BBP policies，Walshe et al. 扩展到 VDPs 并提出 12-element framework，但这些语料大多采集于 AI 技术大规模进入产品之前（来源：正文，Section 2）。在 AI 领域，已有 adversarial examples、backdoors、inference attacks、prompt injection、data poisoning、jailbreaking、model inversion/extraction、content safety and bias 等攻击研究，但尚无系统研究说明 AI vendors 如何在 bug bounty 或 responsible disclosure policies 中处理这些风险（来源：正文，Section 2）。

## 3 Methodology

方法部分说明研究使用多个数据源：264 家 AI vendors 的 vendor list、168 份 vulnerability-related policy documents、snapshot analysis、longitudinal analysis、AI Incident Database，以及 AI security academic paper dataset。整体流程如 Figure 1 所示，包括 vendor list、policy collection、policy element division、codebook、RQ1/RQ2 分析，以及 RQ3 的 incident/research alignment（来源：Figure 1）。

### 3.1 Data Collection

作者将 AI vendors 定义为构建具有 substantial AI capabilities 产品的公司，包括 frontier model providers、GenAI applications、AI/ML training infrastructure，但不包括仅安装 AI chatbot 或销售 AI consulting 的公司。vendor list 来自 Gartner 的九类 AI-related product lists，去重后得到 264 家 unique companies（来源：正文，Section 3.1；Appendix A.1）。

政策收集覆盖 security.txt、HackerOne、Bugcrowd、Huntr、web search 和公司官网交叉检查。最终得到 168 份 vulnerability-related policy documents，并按是否提供 financial rewards、是否描述 scope/rules、是否只是 security contact 分类为 BBP、VDP 或 security contact（来源：正文，Section 3.1）。

### 3.2 Disclosure Policy Analysis (RQ1, RQ2)

作者采用两层分析：第一层分析 disclosure policies 的高层结构，第二层分析 AI-specific 内容。这样既能比较政策文档整体成熟度，也能捕捉具体 AI vulnerability types 如何被纳入或排除（来源：正文，Section 3.2）。

#### 3.2.1 High-Level Structure

作者以 Walshe et al. 的 12-element framework 为基础，并扩展为 15-element schema。新增或拆分的元素包括 Service-Commitments、Contact-Channel，以及将 Legal-Clauses 拆成 Compliance-Requirements 和 Safe-Harbor。所有政策文本被映射到这些元素，产生 1,011 个 policy elements（来源：正文，Section 3.2.1）。

#### 3.2.2 AI-specific Analysis

作者在 168 份文档中识别出 48 家明确提到 AI-related vulnerabilities 的 vendors，并对这些政策做 AI-specific qualitative analysis。snapshot analysis 中，通过权威 glossary 选取 AI keywords，提取相关段落并整理成 422 个 analytical units；两名作者对 100 个样本独立编码，Cohen’s Kappa 为 0.816，说明一致性较强（来源：正文，Section 3.2.2）。

longitudinal analysis 中，作者从 Internet Archive 和 bounty platform changelog 收集 48 家 vendors 的历史政策，识别出 205 个 AI-related policy changes，并用同一 codebook 分析演化趋势（来源：正文，Section 3.2.2）。

### 3.3 Incidents and Research Trends (RQ3)

为回答 RQ3，作者对 AI Incident Database (AIID) 和 AI security academic papers 做 secondary analysis。AIID 中截至 2024 年 12 月共有 1,130 条 incidents；作者去重并映射到 taxonomy labels 后，将其与样本中的 47 家 AI vendors 关联，得到 320 条相关 incidents（来源：正文，Section 3.3）。

学术研究方面，作者先从 146 篇 taxonomy/survey 相关文献构建 AI vulnerability meta-taxonomy，再用 2020-2024 年四大安全会议 IEEE S&P、USENIX Security、NDSS、CCS 的 AI security and safety papers 验证。Appendix A.3 说明人工审查 359 篇后筛出 260 篇用于补充和验证 taxonomy（来源：正文，Section 3.3；Appendix A.3）。

## 4 RQ1: Reporting Practices Measurement

本节回答 AI vendors 如何在 disclosure documents 中处理 AI security。作者依次分析披露渠道、政策结构、具体 AI vulnerabilities 的 in/out-of-scope，以及政策随时间的演化。

### 4.1 Current Status

在 264 家 AI vendors 中，64% 有某种 vulnerability disclosure mechanism，低于 Fortune 100 vendors 中 BBP adoption 的 72%；36% 没有公开 vulnerability reporting 或 disclosure channel。进一步看，27% 没有 reporting channel 或公开 security information，16% 运营 VDP，40% 运营 BBP，另有 21 家没有正式流程但提供漏洞提交邮箱或渠道（来源：正文，Section 4.1）。

Figure 2 显示不同 AI company categories 与 disclosure approaches 的关系。只有 18% vendors 明确提到 AI issues；model providers 最关注 AI vulnerabilities，约 48% 明确提到 AI vulnerabilities 或将 AI products 纳入 scope，且只有 8% model providers 没有 disclosure mechanism。Data Science & Machine Learning Platforms 中缺少 disclosure channel 的比例最高，为 68%（来源：Figure 2；正文，Section 4.1）。

### 4.2 Policy Structure

Table 1 比较 traditional policies 和 AI-mentioned policies 的元素覆盖率。AI-mentioned policies 通常更完整：Scope-In 覆盖率为 88%，比 traditional policies 高 39%；Vuln-Ineligible 为 79%，比 traditional policies 高 38%；Engagement 为 73%，比 traditional policies 高 34%；Service-Commitment 为 65%，比 traditional policies 高 34%；Safe-Harbor 为 67%，比 traditional policies 高 48%（来源：Table 1）。

法律和合规元素仍不足。traditional policies 中只有 36% 提到 Compliance-Requirements，其中大部分没有具体法律；只有 9% 提到 GDPR、CFAA、CCPA、DMCA、COPPA 等具体法律。AI-specific policies 中 Compliance-Requirements 覆盖率为 46%，部分提到 EU AI Act（来源：正文，Section 4.2）。

奖励方面，排除 private programs、不接受 AI vulnerabilities 的项目和无 monetary rewards 的项目后，只有 33 个 BBPs 公开提供 AI vulnerability reward information。其中 20 家使用统一定价结构，将 AI vulnerabilities 与传统漏洞按同一 severity tiers 和 reward brackets 处理；13 家为 AI vulnerabilities 设置独立价格，其中 4 家较低、9 家较高，但 AI issues 的最高奖励没有超过传统最高级漏洞的 top-tier bounty（来源：正文，Section 4.2）。

### 4.3 AI-Specific Vulnerabilities

作者从 policies 中提取 140 个 AI-specific vulnerabilities，并分为 AI systems、AI models、AI features 三类。AI system vulnerabilities 占 23%，包括 system integrity、data access、supply chain、authentication/authorization、resource consumption 等；AI model vulnerabilities 占 41%，包括 prompt injection、model extraction、inference attacks、data poisoning、jailbreaking 等；AI feature vulnerabilities 占 36%，包括 harmful/insecure outputs、hallucinations、information disclosure 等（来源：正文，Section 4.3）。

Table 2 显示各 vulnerability type 的 eligibility。AI system 类最稳定地被纳入，eligibility rate 为 91%；data access 和 authorization 的 in-scope 数分别为 9 和 8，out-of-scope 均为 0。model extraction 为 9 in-scope、1 out-of-scope；prompt injection 为 10 in-scope、4 out-of-scope；data poisoning 为 6 in-scope、1 out-of-scope。相反，jailbreaking 为 3 in-scope、8 out-of-scope，hallucination 为 1 in-scope、6 out-of-scope，harmful/insecure output 为 10 in-scope、12 out-of-scope（来源：Table 2）。

作者指出，被排除的原因包括：行为属于 expected model behavior、缺乏 measurable security impact、不可稳定复现、不能直接修复、风险较低等。hallucination 和 harmful output 的低纳入率说明 vendors 往往将其视为 responsible AI 或 safety 问题，而非 application security vulnerability（来源：正文，Section 4.3）。

### 4.4 Policy Evolution

Figure 3 显示 2018-2025 年间 46 家 vendors 的 205 个 AI-related policy changes。Scope 和 vulnerability eligibility 相关变化最多，占比超过 57%；其中 Scope-In/Vuln-Eligible 占 38%，Scope-Out/Vuln-Ineligible 占 19%。最早的 AI-related policy change 出现在 2018 年 12 月，Tripadvisor 将 AI product 排除在 bug bounty scope 外；2020 年 6 月，Asana 将 prompt injection 纳入 eligible vulnerability categories（来源：Figure 3；正文，Section 4.4）。

2023 年开始 AI-focused policy changes 明显增多，有 7 家公司更新政策；2024 年至少 20 家公司做出 AI-related updates，其中 13 家明确添加 AI vulnerabilities 到 accepted scope。到 2025 年 8 月，超过 15 家公司更新 AI vulnerability policies。model providers 更新最频繁，Microsoft 的 AI-specific updates 最多，主要集中在 Reward-Evaluation（来源：Figure 3；正文，Section 4.4）。

## 5 RQ2: Profiles and Positions

作者将 264 家 AI vendors 分成三类：proactive clarification 46 家、silent 115 家、restrictive 103 家。该分类反映 vendors 对 AI vulnerabilities 的制度态度：是否主动明确、是否沉默但可能接受、是否排除或没有渠道（来源：正文，Section 5）。

### 5.1 Proactive Clarification

proactive profile 包括 46 家 vendors，它们不同程度地承认 AI vulnerabilities 并鼓励报告。作者进一步分为 Active Supporters、AI Integrationists、Back Channel 三类（来源：正文，Section 5.1）。

#### 5.1.1 Active Supporters

Active Supporters 共 9 家，包括 Google、Microsoft、Meta、Anthropic、Hugging Face、Priceline、Mozilla、Atlassian、Skyscanner 等。这些 vendors 对 AI vulnerability disclosure、evaluation 和 remediation 提供清晰结构，也通常明确 AI-specific assets、eligible vulnerabilities、exceptions、testing guidance 和 reward/severity rules（来源：正文，Section 5.1.1）。

其典型特征包括：明确鼓励 AI submissions 的有 7 家；将 unknown 或 novel vulnerabilities 扩展纳入 scope 的有 4 家；指定 AI-enabled products/services、LLMs、plugins/API interfaces、source code/model files 等测试目标；5 家提供 dedicated AI vulnerability reporting channel，3 家在现有 VDP/BBP 内设置 separated track；4 家提供 AI-specific severity rating framework（来源：正文，Section 5.1.1）。

#### 5.1.2 AI Integrationists

AI Integrationists 共 29 家，包括 Amazon、Apple、Adobe、GitLab、Nvidia 等。它们将 AI vulnerabilities 折叠进现有 disclosure policy，但通常没有独立鼓励、专门指南或 testing materials。其主要做法是 checklist-style enumeration，例如列出 AI-related products scope 的有 21 家，列出 eligible AI vulnerability types 的有 12 家，但常缺少 attack context、理由和测试说明（来源：正文，Section 5.1.2）。

作者认为，这类 vendors 可能默认 AI vulnerabilities 是传统安全问题的子集，因此不提供单独解释。但这会降低 signal clarity，研究者难以判断报告会如何被评估或奖励（来源：正文，Section 5.1.2）。

#### 5.1.3 Back Channel

Back Channel vendors 共 8 家，包括 OpenAI、Dropbox、Cohere、Canva、GitHub 等。它们在政策中提到 AI issues，但不将其纳入正式 bug bounty 或 security vulnerability reporting mechanism，而是提供 online forms、in-app reporting、dedicated email 或 AI developer team 等替代渠道（来源：正文，Section 5.1.3）。

这类渠道通常没有 rewards。作者指出，这说明部分 vendors 将 AI misuse、model behavior 或 model safety issues 与传统 security vulnerabilities 区分开来（来源：正文，Section 5.1.3）。

### 5.2 Silent

Silent profile 是最大类，共 115 家。它们没有更新政策来明确 AI vulnerabilities，但研究者仍可能通过泛化的 security terms 或平台 taxonomy 提交 AI-related reports。代表 vendors 包括 Cursor、Huawei、Intel、Zoom、Samsung（来源：正文，Section 5.2）。

#### 5.2.1 Self-Hosted Policies

Self-hosted silent policies 共 66 家，政策中没有 AI-related content，也没有 alternative channels。这在 Gen-AI App 和 Data Science & ML Platform 类别中最常见。作者用 Cursor 举例：政策未提 AI vulnerabilities，但 Cursor 实际修复过与 prompt injection 相关的 arbitrary code execution，因此沉默不等于一定不接受，只是研究者无法从政策中获得明确保证（来源：正文，Section 5.2.1）。

#### 5.2.2 Hosted Policies

Hosted silent policies 共 49 家，托管在 HackerOne 或 Bugcrowd 等平台上。虽然 vendor policy 本身未提 AI security，但平台 taxonomy 已加入 OWASP Top 10 LLM 等类别，使研究者能选择 AI vulnerability category 提交报告。然而，这仍不能保证 vendor 将其视为 in-scope 或 eligible（来源：正文，Section 5.2.2）。

### 5.3 Restrictive

Restrictive vendors 共 103 家，包括无 disclosure channel 的 96 家，以及明确拒绝 AI vulnerability reports 的 7 家。无渠道意味着作者无法找到 BBP、responsible disclosure policy 或 security contact email；这也意味着普通研究者可能同样难以找到报告路径（来源：正文，Section 5.3）。

明确排除的 vendors 会将 AI products 或 AI attacks 标为 out-of-scope。例如一些 vendors 排除 AI-chatbot agent 或 attacks against artificial intelligence systems；Nubank 将 LLM Based Applications 暂时列为 out-of-scope，说明某些 restrictive stance 可能是临时状态（来源：正文，Section 5.3）。

## 6 AI Incident and Research Alignment (RQ3)

本节比较 disclosure policies、real-world incidents 和 academic research 的对齐程度。作者强调，该部分是 secondary analysis，因此不能像前面政策编码那样给出完全确定的因果结论，但可以揭示 industry practices 与 real-world harms、research priorities 的关系（来源：正文，Section 6）。

### 6.1 Timing

vendors 明确在 disclosure policies 中处理 AI vulnerabilities 的时间晚于学术研究和实际 incidents。行业中最早提到 AI 的 disclosure policy 是 Tripadvisor 在 2018 年末，其后是 Asana 2020、Coveo 2021、Sendbird 和 Dropbox 2022；但 AI incidents 早在 2012 年已有公开记录，学术界 2006 年已讨论 “can machine learning be secure?”（来源：Figure 3；Figure 5；正文，Section 6.1）。

model extraction 的滞后更明显：首篇 academic model extraction attack 出现在 2016 年，而 Google 和 Microsoft 到 2023 年才明确将此类 vulnerabilities 纳入 scope。2020-2024 年间，model extraction and inversion 占 AI security articles 的四分之一（来源：Figure 4；正文，Section 6.1）。

对于 LLM-related vulnerabilities，滞后较短。prompt injection 和 jailbreaking 在 ChatGPT 发布后的 2022-2023 年被广泛讨论，而 Asana 早在 2020 年就加入了 prompt injection 说明。作者还指出，2023 和 2024 年的 AI incidents、academic articles 分别占总数据集的 45% 和 46%，而 disclosure policies 中 AI mentions 的对应比例为 70%，说明政策更新增长更陡峭（来源：Figure 3；Figure 4；Figure 5；正文，Section 6.1）。

### 6.2 Types of Vulnerabilities

在影响样本 vendors 的 319 条 incidents 中，discrimination and toxicity 占 26%，AI system safety/failures/limitations 占 25%，两者合计超过一半；misinformation 占 15%，其中 94% 涉及 false or misleading information（来源：Figure 5；正文，Section 6.2）。

相比之下，disclosure policies 主要关注 system integrity、authentication/authorization、model extraction、data leakage、prompt injection 等 technical categories。它们对应 incident taxonomy 中的 AI system security vulnerabilities and attacks、lack of capability or robustness、compromise of privacy 等类别，其中前两类合计占 29%，privacy compromise 占 11%（来源：Table 2；Figure 5；正文，Section 6.2）。

作者认为存在潜在 misalignment：Amazon、Meta、Microsoft 等 vendors 对 model theft 和 adversarial examples 投入较多关注，但这些子域在公开 incidents 中占比低于 10%；而 public incidents 中 toxic content exposure 和 false or misleading information 合计占 47%，但只有少数公司明确将 content safety 或 harmful output 纳入 reportable vulnerabilities（来源：Figure 5；正文，Section 6.2）。

## 7 Discussion

讨论部分解释这些结果对 AI vulnerability 本质、industry policy design 和未来研究的意义。

### 7.1 The Nature of AI Vulnerabilities

作者提出两种解释。第一种是 AI vulnerabilities 可以纳入 existing disclosure policies：如果一个问题破坏 data confidentiality、integrity 或 authorization，那么不论机制是否是 AI-specific，都应按传统漏洞处理。Table 2 支持这一点，因为以 security goals 定义的 AI system vulnerabilities 最稳定地被纳入 scope（来源：Table 2；正文，Section 7.1）。

第二种是 AI vulnerabilities 需要 updated policies。证据来自一些 vendors 将 AI safety/model behavior reports 导向 alternative submission channels，而不放入 BBP。作者指出，OpenAI 和 Google 都认为某些 model security 或 abuse risks 不是可直接修复的 standalone vulnerabilities。这反映 AI vendors 可能正在销售他们承认无法完全“修补”的产品，或者至少修复方式不同于传统漏洞补丁（来源：正文，Section 7.1）。

### 7.2 Recommendations

作者给出三项建议。第一，36% 没有 disclosure channel 的 AI vendors 至少应发布 bug report email；16% 只有 VDP 而无 rewards 的 vendors 应考虑补偿研究者时间。第二，AI application vendors 应明确 supply chain reporting channels，因为许多应用依赖 foundation models，研究者可能不知道应向应用商还是 model provider 报告漏洞。第三，vendors 应监测 safety risks，因为 discrimination、toxicity、misinformation 等 content safety issues 占公开 incidents 的 41%，但只有 5% vendors 将这类问题视为 in-scope（来源：Figure 5；正文，Section 7.2）。

### 7.3 Limitations

作者承认四类限制。第一，研究重点是 affirmative discussion，即明确提到 AI vulnerabilities 的政策；未提 AI 的 vendors 仍可能在 generic terms 下接受 AI reports。第二，vendor sampling 基于 Gartner 产品分类，覆盖主流 AI products 和大型 vendors，但可能不能推广到 niche 或 AI-lite products。第三，AI Incident Database 依赖媒体报道和公开提交，可能高估 misinformation 等更容易被报道的事件，低估安静修复或未发现的 technical vulnerabilities。第四，academic literature sampling 来自四大安全会议，偏向 technical security issues，可能遗漏 AI venues 中关于 fairness、psychological harm、human-centered safety 的研究。最后，公开政策不能反映 private bug bounty、internal testing、guardrails、red teaming 等私有安全措施（来源：正文，Section 7.3）。

## 8 Conclusion

结论重申，264 家 AI vendors 中只有 64% 维持 disclosure channel，只有 18% 明确承认 AI vulnerabilities。model providers 最可能将 AI vulnerabilities 纳入政策，而许多 AI application providers 仍使用 generic documents。AI system vulnerabilities 最稳定地被声明为 in-scope，比例为 91%；AI feature issues 最常被声明为 out-of-scope，比例为 50%（来源：正文，Section 8）。

作者总结三类 vendor profiles：proactive clarification、silent、restrictive。总体上，vendors 更新 disclosure documents 以处理 AI risk 的时间晚于 academic papers 和 real-world incidents；disclosure policies 与 academia 更关注 upstream technical issues，而 AI incidents 更集中在 content safety issues（来源：正文，Section 8）。

## Ethical Considerations

作者认为研究风险较低，因为未涉及 human subjects 或个人数据。主要 stakeholders 包括 AI vendors、security researchers、bug hunters、end users、policymakers 和 broader public。数据全部来自公开公司政策和公开 incident databases，采集时控制访问频率并遵守网站限制；研究没有发现新漏洞或攻击 live systems（来源：正文，Ethical Considerations）。

作者公开公司名称以提升 transparency and accountability，但也承认可能影响 vendors 声誉，因此在涉及具体 vendors 时依赖直接政策文本作为依据。作者判断，增加 AI industry 透明度和改善 disclosure practices 的收益高于剩余风险（来源：正文，Ethical Considerations）。

## Open Science

作者公开了研究 artifacts，包括 AI vendor list、Appendix A.2 的 complete codebook、disclosure policy dataset、coding results、longitudinal data collection script，以及 Appendix A.1、A.3、A.4 的 supplemental files。数据和材料发布在 Zenodo，以支持复现和验证（来源：正文，Open Science）。

## A Appendix

### A.1 Methodological Supplement

Appendix A.1 说明 Gartner 的九类 AI-related categories：Generative AI Apps、AI Code Assistants、Generative AI Engineering、Generative AI Model Providers、Conversational AI Platforms、AI Applications in IT Service、AI-Augmented Software Testing Tools、Data Science & ML Platforms、AI & Data Analytics Service Providers。作者排除 Generative AI Consulting 等对 product security 影响较小的类别（来源：Appendix A.1）。

附录还说明 disclosure policy structure 继承并扩展 Walshe et al. 的 12 elements，并说明 AI keyword selection 来自 NIST Adversarial ML Taxonomy、OWASP GenAI Security Project Glossary、SIA Glossary of AI Terms 等权威 glossary（来源：Appendix A.1）。

### A.3 Meta-Taxonomy

Appendix A.3 说明 meta-taxonomy 的构建：作者在 IEEE Xplore、ACM Digital Library、ScienceDirect 中检索 2020 年后的 peer-reviewed papers，关键词覆盖 taxonomy/survey、AI/ML/LLM/generative AI、security/safety/attack/vulnerability/privacy 等。初筛得到 146 篇 candidate papers，最终通过阅读和团队讨论形成 taxonomy；随后用 2020-2024 年四大安全会议的 359 篇 AI security papers 验证，排除 detection、AI-driven vulnerability discovery、usability 等不相关研究后得到 260 篇，并形成六类 AI vulnerability meta-taxonomy（来源：Appendix A.3）。

### A.4 MIT AI Risk Repository

Appendix A.4 说明如何将 vendor policy 中的 AI vulnerability themes 映射到 MIT AI Risk Repository categories。大多数 policy vulnerabilities 被映射到 2. Privacy & Security，尤其是 2.2 AI system security vulnerabilities；data leakage 和 inference 被映射到 2.1 Compromise of privacy；policy violations、harmful output、hallucination、content safety 根据是否属于 toxic 或 misleading outputs，被映射到 1.2 Exposure to Toxic Content 或 3.1 False or misleading content（来源：Appendix A.4）。