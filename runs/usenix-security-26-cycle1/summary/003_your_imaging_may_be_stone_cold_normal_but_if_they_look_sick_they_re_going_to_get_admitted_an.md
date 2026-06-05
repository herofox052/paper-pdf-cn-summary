## 总体概括

这篇文章的大致领域是 healthcare cybersecurity、usable security 与 patient safety 的交叉研究。它要解决的问题是：医院安全失败不只是 IT 事故，而会影响临床决策、治疗延迟、隐私泄露和患者安全；但现有安全控制往往从企业 IT 视角设计，缺少对直接照护患者的 clinicians 的风险感知、工作流约束和应对实践的理解。

研究动机是医疗机构面临 ransomware、网络中断、医疗设备攻击等威胁，而 clinicians 既是安全控制的使用者，也是患者安全最后防线的一部分。作者用 Confidentiality, Integrity, Availability (CIA) triad 把技术失败翻译为临床后果，并提出两个 RQ：clinicians 如何理解安全失败对 patient safety/privacy 的影响，以及他们当前用什么实践保护 patient security/privacy、这些实践如何影响 patient care（来源：正文，Section 1）。

作者采用 mixed-methods：先访谈 12 名美国 inpatient/ICU/ED clinicians，再基于访谈设计问卷，调查 US、UK、Canada 的 303 名 clinicians（来源：Abstract；Section 3；Section 4）。核心发现是三类失败和安全控制之间存在错位：Confidentiality failures 被认为最可能发生，但通常 harm 较低，也是唯一有大量培训和控制覆盖的类型；Integrity failures 被认为可能灾难性，但 clinicians 觉得较不可能，并依赖 clinical gestalt 识别异常；Availability failures 则既常见又危险，clinicians 通过 paper charting、人工传话、换设备等 workaround 应对，但这些 workaround 会引入新风险（来源：Abstract；Figure 3；Table 7；正文，Section 5）。

## 1 Introduction

作者首先把 healthcare cyberattack 定义为 patient safety crisis，而不是单纯 IT incident。现有政策和指南如 Cybersecurity Performance Goals、Health Industry Cybersecurity Practices 强调技术和流程控制，但无法完全移除 clinicians 在访问、评估和使用患者数据中的作用。论文因此主张：需要理解 clinicians 的安全视角，并把他们视为潜在的 protection，而不仅是 vulnerability（来源：正文，Section 1）。

论文使用 CIA triad 组织问题：confidentiality 对应患者信任和合规，integrity 对应诊断和治疗所依赖数据的准确性，availability 对应治疗是否能及时进行。作者的研究流程是先进行 12 场 semi-structured interviews，再用 303 人 survey 检验访谈发现的普遍性（来源：正文，Section 1）。

## 2 Related Work

作者将相关工作分为三类。第一类是 healthcare technical security，研究 ransomware、networked medical devices、medical device vulnerabilities 等，但多聚焦技术系统。第二类是 general healthcare population 的安全研究，包括 medical device security experts、hospital IT/security staff、phishing training 等，提供了医院生态背景，但没有聚焦 direct patient care 角色。第三类直接研究 clinicians，例如 telehealth、cardiology、emergency department security practices，以及高保真模拟中 clinicians 对 cyber incident 的反应；这些研究显示 clinicians 能处理部分生理后果，但常不能识别 cyberattack 作为根因（来源：正文，Section 2）。

本文的差异在于，它把 clinicians 作为 specialized, high-stakes population，系统研究其日常 mental models、风险感知和 workaround，而不只观察单一设备或危机模拟场景（来源：正文，Section 2）。

## 3 Methodology

作者团队包含 APP、nurse、安全研究者和有 medical device security 经验的成员，因此访谈和问卷设计同时考虑临床术语、医院工作流和安全威胁模型。所有场景和问题都经过临床与安全背景成员讨论，以避免单一视角遗漏关键问题（来源：正文，Section 3）。

### 3.1 Interview Protocol Design

访谈是 semi-structured interviews，时间为 2024 年 1 月至 12 月，每场 45-60 分钟，平均 55 分钟，由第一作者统一执行（来源：正文，Section 3.1）。流程包括 screening survey、participant background、general security experiences、technology use and security failure exploration、communication tools、general perceptions and wrap-up；整体流程见 Figure 1（来源：Figure 1）。

核心访谈环节要求参与者列出日常使用的 clinical technologies，并针对每种技术讨论 CIA 三类失败：未经授权查看数据、数据不准确或被篡改、系统不可用。作者故意使用简单场景，例如 EHR lab values 被修改，让 clinicians 聚焦临床 harm 而非攻击实现细节（来源：正文，Section 3.1）。

作者还进行了 pilot interviews。前两轮 pilot 后将访谈从超过 90 分钟缩短到 60 分钟内，并把 security controls 讨论嵌入 CIA scenarios；后两轮 pilot 未再引发重大修改，因此纳入最终结果（来源：正文，Section 3.1）。

### 3.2 Survey Protocol

Survey 面向 US、UK、Canada 的 clinicians，并加入 AHPs。合格性筛选包括 10 道 Basic Life Support (BLS) questions，要求至少 60% 正确；此外，clinician authors 手动检查 open-ended responses 是否符合 clinical reality，并交叉核验角色、prescribing privileges 和技术使用是否一致（来源：正文，Section 3.2）。

Survey 先收集 medical experience，再让参与者从 Table 1 的 9 类 technologies 中选择日常使用项，包括 EHR、imaging devices、PACS、anaesthetic equipment、digital surgical tools、interventional devices、medication cabinets、non-continuous monitoring、continuous monitoring（来源：Table 1）。

每名参与者随机分配两个其日常使用的 technologies，并分别回答三类 CIA scenarios，即最多 6 个场景。Likelihood 用 5-point Likert scale，从 “Extremely unlikely” 到 “Extremely likely”；physical harm 用 5-point scale，从 “Negligible” 到 “Catastrophic”，并参考 FDA medical device cybersecurity guidance（来源：正文，Section 3.2）。Survey 还询问 login methods、communication tools、remote access tools 对 care delivery 的影响，并收集 cybersecurity training、prior attack experience 和 SA6 security attitudes（来源：正文，Section 3.2）。

### 3.3 Recruitment

Interview recruitment 聚焦 inpatient、ICU、ED clinicians，因为这些场景患者更复杂、技术使用更多、风险更高。作者希望覆盖 physicians、APPs 和 RNs，以捕捉诊断、治疗决策、routine care、monitoring 等不同职责（来源：正文，Section 3.3）。

Survey 通过 Prolific 在 2025 年 1 月 30 日至 2 月 22 日招募 US、UK、Canada 参与者。未通过筛选者获得 0.50 USD，完成问卷者获得 15.00 USD（来源：正文，Section 3.3）。

### 3.4 Analysis

Interview transcripts 使用 iterative open coding。两名研究者分轮编码，每轮计算 Krippendorff’s alpha，直到所有 code category 达到强一致性 α ≥ 0.80；剩余两个访谈由单一 coder 编码（来源：正文，Section 3.4）。

Survey quantitative analysis 使用 mixed-effects ordinal logistic regression，因为 harm、likelihood、impact on care 都是 ordinal outcomes。模型变量包括 technology、CIA property、role、geography、unit、security training、prior attack experience、SA6 等；participant ID 作为 random intercept。变量与模型用途见 Table 2（来源：Table 2）。Survey open-ended responses 同样采用 open coding，50 条一轮，5 轮后所有 codes 达到 α > 0.80，剩余 1490 条由一名研究者编码（来源：正文，Section 3.4）。

### 3.5 Limitations

作者承认 interview data 只来自美国 inpatient clinicians，因此用跨 US/UK/Canada 的 survey 增强外部有效性，但样本仍限于英语国家。CIA fixed scenarios 可能限制威胁范围，但也能帮助缺少安全背景的 clinicians 具体讨论临床后果。Integrity scenarios 多为假设性，反映的是 clinicians 对可能失败的推理，而不是亲身经历（来源：正文，Section 3.5）。

作者强调，clinicians 的 perceived likelihood 不是客观攻击频率；这些感知之所以重要，是因为它们会影响行为和 workaround。作者还指出，LLM-generated survey text 难以绝对排除，虽已进行 manual validation（来源：正文，Section 3.5）。

## 4 Participants

作者用 I 表示 interviewees，最多 12；S 表示 survey respondents，最多 303；IS 表示 interview scenario responses，最多 237；SS 表示 survey scenario responses，最多 1740（来源：正文，Section 4）。

访谈共 17 人报名，12 人通过资格验证；其中 7 名 physicians、2 名 APPs、3 名 nurses，经验从 1-5 年到 30 年以上不等，中位数 10 年。工作环境包括 academic medical centers、community hospitals、private practices、rural healthcare environments 等，详见 Table 3（来源：Table 3）。

Survey 从 788 份 responses 中得到 303 名合格 clinicians：184 人未通过 BLS screener，236 人角色不合格或验证失败，66 人未完成。参与者来自 UK 131 人（43%）、US 103 人（34%）、Canada 69 人（23%）；角色包括 RNs/LPNs 162 人（54%）、physicians 57 人（19%）、APPs 21 人（7%）、AHPs 63 人（21%）；临床场景包括 ICU/ED 41 人、inpatient 151 人、outpatient 111 人，平均完成时间 23.1 分钟（来源：正文，Section 4；Figure 2）。

Security education 主要来自 workplace training。8 名访谈者和 208 名 survey respondents（69%）报告接受过 HIPAA 或 cybersecurity training；无访谈者有正式 computer security 教育或工作经验，57 名 survey respondents（18%）报告有某种 cybersecurity experience。只有 2 名访谈者和 79 名 survey respondents（26%）报告经历过工作中的 cybersecurity incident（来源：正文，Section 4）。

## 5 Results

作者强调结果反映 subjective risk perceptions，而非客观 failure frequencies。回归中的 Odds Ratios 表示在 role、unit、geography 等协变量固定时，某一因素与 outcome 的独立关联。总体 harm 和 likelihood 见 Figure 3，login methods 对 care 的影响见 Figure 4，interaction models 见 Table 4，controls model 见 Table 5，non-interaction models 见 Appendix Table 7（来源：正文，Section 5）。

### 5.1 Technologies Discussed

EHR 是最核心技术，12 名访谈者和 303 名 survey respondents 都将其描述为日常工作关键系统，用于查看病史、下医嘱、记录护理、连接 vitals monitors 等（来源：正文，Section 5.1）。

Patient monitoring devices 由 9 名访谈者讨论，253 名 survey respondents 使用，占 83.8%。Interventional devices 由 7 名访谈者讨论，157 名 survey respondents 使用，占 52%。Imaging/PACS 由 7 名访谈者讨论，122 名 survey respondents 使用，占 40.4%。Medication dispensing cabinets 有 115 名 survey respondents 日常使用，占 38.1%，其中 80.9% 是 nurses（来源：正文，Section 5.1；Table 1）。

### 5.2 Confidentiality Failures: A Frequent but Low-Severity Concern (RQ1)

Confidentiality failures 被认为是最可能的失败类型：51.4% 的相关回答认为其 “Extremely” 或 “Somewhat” likely；在多变量模型中，integrity failures 和 availability failures 分别比 confidentiality failures 显著更不可能，OR 分别为 0.2 和 0.5，p < .001（来源：Figure 3；Table 7）。

EHR confidentiality failures 常被参与者归因于非技术泄露，如患者名单打印后遗失、错误联系家属等。EHR confidentiality scenario 中 39.6% 的 responses 认为该失败 “Somewhat” 或 “Extremely” likely，但访谈者更担心 analog leakage 而非复杂攻击（来源：正文，Section 5.2）。

专用医疗设备的 confidentiality harm 通常更低。相对 EHR，imaging confidentiality harm OR 为 0.4，p = 0.006；monitoring confidentiality harm OR 为 0.2，p < .001。Interventional devices 中 77.9% responses 认为 confidentiality breach 只会造成 minor 或 negligible harm；medication cabinet confidentiality failures 中 78.7% responses 认为 harm negligible 或 minor（来源：Table 4；正文，Section 5.2）。

### 5.3 Managing Confidentiality: Access Controls and Their Challenges (RQ2)

Confidentiality 是 security controls 最多覆盖的失败类型，主要是 access controls。总体上，参与者认为有 access control 比 no access control 更有利于 patient care：43% 认为 no access control impedes care，而 password、biometrics、badge access 分别为 18%、7%、6%；但 2FA 仍有 37% 认为会 impede care（来源：Figure 4；正文，Section 5.3）。

临床工作的 mobility 使 authentication 成为频繁中断工作流的事件。Badge access 和 biometrics 被显著认为比 passwords 更能 improve care，OR 分别为 2.8 和 2.2，p < 0.001；2FA 相对 password 显著 impede care，OR = 0.5，p < 0.001（来源：Table 5）。多机构工作的 physicians、travel nurses 等还面临多套 credentials 和 2FA apps 的负担（来源：正文，Section 5.3）。

Emergency situations 进一步暴露 access control 的矛盾：自动 logout 保护 confidentiality，但在急救时可能阻碍及时访问系统。参与者提出类似 “emergency” 或 “keep it open” 的需求，说明安全控制必须适配紧急临床场景（来源：正文，Section 5.3）。

### 5.4 Integrity Failures: Catastrophic but Perceived as Less Likely (RQ1)

Integrity failures 指 clinical data 或 device function 被恶意篡改。它们被认为比 confidentiality failures 危害大得多：non-interaction model 中 integrity 对 harm 的 OR = 48.9，p < .001；但也被认为更不可能发生，likelihood OR = 0.2，p < .001（来源：Table 7）。

EHR data 被篡改可能导致致命治疗错误。例如错误 potassium 值可能导致不必要补钾并引发 arrhythmias。Survey open-ended responses 中，EHR integrity failures 常被描述为 uncontrolled situations，67 人，占 65.0%；33 人，占 32.0%，提到可能导致 patient death（来源：正文，Section 5.4）。

Manipulated imaging 也可能造成严重误诊，例如隐藏 pneumothorax 可能导致患者在扫描过程中死亡。Survey regression 显示 imaging integrity failure 的 perceived harm 与 EHR integrity failure 没有显著差异，OR = 0.9，p = 0.825，但 perceived likelihood 更低，OR = 0.4，p = 0.016（来源：Table 4；正文，Section 5.4）。

Medication cabinet integrity failures 也可能导致死亡，23 条 survey responses（25.3%）提到 patient death，但 5 名访谈者认为 barcode scanning、patient wristband scanning 等独立 procedural checks 能缓解风险。Medication cabinet integrity failures 被认为比 confidentiality baseline 更不可能，OR = 0.3，p = 0.006（来源：Table 4；正文，Section 5.4）。

### 5.5 Managing Integrity: Clinical Gestalt as a Defense (RQ2)

参与者没有把日常 authentication controls 视为 integrity defense，因为他们通常没有修改 device configurations 或底层数据的 administrative privileges。相反，他们依赖 clinical gestalt：结合直接观察、vital signs、recent labs、patient history 等多源信息形成整体判断，对单个异常数据做 plausibility check（来源：正文，Section 5.5）。

9 名访谈者表示有信心识别明显错误。论文标题中的引语来自这种思路：即使 imaging 正常，如果患者看起来病重，也会被 admitted。这表明 clinicians 将技术数据视为支持诊断的工具，而不是覆盖 clinical judgement 的唯一依据（来源：正文，Section 5.5）。

Clinicians 之所以认为 integrity attacks 较不可能，还因为他们假设成功攻击需要同时具备 sophisticated technical skill 和 deep medical expertise。作者指出，这种假设可能成立于粗糙攻击，但未来需要重点研究 clinically consistent yet harmful modifications，因为这类篡改可能绕过 clinical gestalt（来源：正文，Section 5.5）。

### 5.6 Availability Failures: A Familiar Reality of Downtime (RQ1)

Availability failures 位于 confidentiality 和 integrity 之间：它们比 confidentiality failures 更有害，harm OR = 23.7，p < .001；也比 integrity failures 更常被认为可能发生。与假设性的 integrity attacks 不同，availability perceptions 来自 clinicians 对 downtime 的真实经验（来源：Table 7；正文，Section 5.6）。

Table 6 显示各类技术都有相当比例参与者在过去一年内经历 downtime：Records 中 16.0% 报告超过一年未遇到 downtime，意味着多数在一年内遇到；Imaging、Interventions、Medication、Monitoring 的 “> 1yr” 分别为 38.2%、40.2%、47.2%、47.8%（来源：Table 6）。

EHR unavailability 的主要 harm 是 critical care delays。8 名访谈者和 93 名 survey respondents 提到 EHR 不可用会延迟治疗，尤其在需要 allergies、kidney function、medication history 等信息时风险很高（来源：正文，Section 5.6）。

Imaging availability failures 被认为比 EHR baseline 更有害，OR = 4.2，p < .001；主要问题是 diagnosis delay，workaround 包括到 scanner console 手动查看，甚至重新扫描患者，带来额外 radiation exposure（来源：Table 4；正文，Section 5.6）。

Interventional device availability failures 更严重，66.3% responses 认为会造成 critical 或 catastrophic harm，并且相对 EHR baseline OR = 8.2，p < 0.001。Monitoring unavailability 也显著更有害，52.7% responses 认为会造成 critical 或 catastrophic harm，OR = 8.2，p < 0.001（来源：Table 4；正文，Section 5.6）。

Medication cabinet availability failures 常被描述为 operational headache 和 care delay，但也可能导致严重后果。作者用 Vanderbilt 2017 用药错误案例说明：availability/usability failure 导致绕过系统的 workaround，最终创造了 catastrophic integrity failure 条件（来源：正文，Section 5.6）。

### 5.7 Managing Unavailability: A Playbook of Workarounds (RQ2)

由于 downtime 常见，clinicians 已发展出制度化或半制度化 workaround。最重要的是 EHR downtime 时回到 paper charting，即用纸质记录医嘱、用药和护理过程。访谈中 system downtime 被提及近 10 倍于 integrity failures，IS = 63 vs. IS = 7（来源：正文，Section 5.7）。

不同系统失败触发不同 workaround：通信系统宕机会用 runners 传递消息；medication cabinet 不可用时去其他 unit 找 emergency drugs；官方通信工具 usability 差时，clinicians 会使用非官方文本、图片或 personal devices 来完成 consults 和及时照护（来源：正文，Section 5.7）。

作者强调 informal knowledge 是 resilience 的关键。许多 workaround 不是正式培训，而是由有经验的同事传给新人。这显示 clinicians 具有适应性，但也暴露系统脆弱性：care continuity 依赖口口相传的经验，而不是 robust formal procedures（来源：正文，Section 5.7）。

### 5.8 Cross-Cutting Themes in Risk Perception

第一，patient care priority 会压倒 security protocol。当官方 telehealth 或 communication tools 不好用时，clinicians 会使用 FaceTime、personal iPhones 或个人设备远程访问患者信息；他们知道这可能不合规，但认为及时照护更重要（来源：正文，Section 5.8）。

第二，IT/security 与 clinicians 之间沟通不足。参与者常不清楚是否经历过 cyber incident，也不了解根因；patching 和设备维护有时未与护理人员协调，甚至导致 nurses 隐藏 infusion pumps 以免被 biomedical engineering 拿走（来源：正文，Section 5.8）。

第三，training 重点偏向 compliance。11 名访谈者描述年度培训主要围绕 HIPAA、phishing、password hygiene，因此 clinicians 更容易注意 privacy/confidentiality 风险，而对较少发生但更危险的 integrity 和 availability failures 缺少同等框架（来源：正文，Section 5.8）。

## 6 Discussion

### Designing for clinical reality

作者认为 security 与 patient care 的张力在 mobility 和 emergencies 中最明显。当前认证设计常迫使 clinicians 在 follow security protocol 和 deliver immediate care 之间二选一，而 clinicians 会选择 care。Badge-based access 虽有已知攻击，但在临床场景中更适配高移动性工作流；作者建议研究更适合 mobility 的 2FA，或重新评估 badge threat model 在受控临床环境中的适用性（来源：正文，Section 6）。

作者还建议设计 emergency-aware security，例如类似 crash cart 的数字化 “break-glass” 机制：紧急情况下临时放宽非关键控制，如延长特定终端 session timeout，同时加强 logging 和 post-event review。作者指出 HICP 和 NIST SP 800-66 等标准强调 2FA 和 strict access management，但需要加入 context-aware authentication 或 break-glass provisions（来源：正文，Section 6）。

### Understanding clinical gestalt as a security defense

作者把 clinical gestalt 视为潜在安全优势，但强调必须研究其边界。Security experts 往往按 technical feasibility 和 worst-case scenario 建模，而 clinicians 会按 clinical plausibility 过滤威胁。问题在于：如果 attacker 能制造 medically plausible 的假数据，gestalt 可能失效（来源：正文，Section 6）。

作者建议不要简单对所有 inconsistency 报警，因为这会加重 alert fatigue。更好的方向是将 existing clinical protocols 中的数据一致性验证方法转化为安全工具，使其 support clinician intuition，而不是覆盖它（来源：正文，Section 6）。

### Bridging the communication gap

作者建议弥合 IT/security teams 与 clinicians 之间的沟通断层。系统更新、patching、security incidents 的不透明会迫使 clinicians 依赖 informal workaround。作者提出可借鉴 Morbidity and Mortality (M&M) conference，把 cybersecurity failures 纳入 blameless post-mortem，使 IT/security teams 与 clinicians 共同讨论技术失败如何影响 patient care，并把这些经验反馈到 resilience strategies 和 clinical simulations（来源：正文，Section 6）。

## Ethical Considerations

研究经 IRB 审查并被批准为 exempt research，遵循 Menlo Report。Survey 和 interviews 均获得 informed consent，UK 参与者包含 GDPR disclosures。访谈者的机构、姓名等可识别信息会从 transcript 中移除；audio recordings 在 transcript validation 后删除（来源：Ethical Considerations）。

作者讨论了潜在 harm：公开 clinicians mental models 和 workaround 可能帮助攻击者设计更隐蔽攻击。但作者认为风险低于改进 healthcare security 的公共利益，并且这些 operational realities 必须被安全设计者和政策制定者理解后才能修复（来源：Ethical Considerations）。

## Open Science

作者在 supplemental materials 中提供 interview script、screening survey、survey questions、codebooks、anonymized quantitative survey data 和 analysis scripts。出于隐私和 IRB 要求，作者不公开 raw interview recordings 或 full transcripts。Appendix 中还提供 Figure 5 和 Figure 6，用于展示不同 technology groups/scenarios 的 perceived harm、likelihood 和 control impact（来源：Open Science）。

## A Survey Data

Appendix A 补充了 survey data 的可视化和非交互回归模型。Figure 5 展示各 technology group 下 CIA scenarios 的 harm 和 likelihood 分布；Figure 6 展示 communications、login、remote access tools 对 care 的 perceived impact（来源：Figure 5；Figure 6）。

Table 7 给出 non-interaction mixed-effects regressions。核心结果与正文一致：相对 confidentiality，integrity 对 perceived harm 的 OR = 48.9，availability 的 OR = 23.7，均 p < 0.001；相对 confidentiality，integrity 和 availability 的 perceived likelihood OR 分别为 0.2 和 0.5，均 p < 0.001（来源：Table 7）。