## 总体概括

这篇文章的大致领域是 Technology-Facilitated Abuse (TFA) / Intimate Partner Violence (IPV) 场景下的 LLM 安全性与响应质量评估。它要解决的问题是：当 TFA survivors 使用 ChatGPT、Claude、Ruth、Aimee 等 LLM-based chatbots 寻求技术求助时，这些模型给出的建议是否准确、完整、安全、可执行。

研究动机是，tech abuse clinics 虽然可靠但资源有限、地理受限，而 survivors 已经可能通过搜索引擎、论坛和 AI chatbots 接触 LLM-generated advice；在 TFA 这种高风险场景中，错误建议可能导致暴露、报复或升级伤害。作者的核心方法是构建真实 TFA 问题语料，使用 survivor-safety-centered zero-shot single-turn prompt 生成四个 LLM 的回答，并通过专家人工评估 accuracy、completeness、safety，再通过 114 名有 TFA 经历的参与者评估 actionability（来源：Figure 2，正文 Section 3-6）。

重要成果包括：四个 LLM 在 81% 的场景中经常产生 ineffective、inaccurate 或 incomplete responses，并在 60% 的 responses 中遗漏关键 safety warnings（来源：正文，Introduction）；在专家评估的 non-adversarial responses 中，86% 被评为 imperfect；Aimee 的 incomplete 比例最高，Ruth 的 inaccurate 比例最高，Aimee 的 unsafe 比例最高，而 GPT 的 unsafe 比例最低但仍达到 54%（来源：Figure 4，正文 Section 5.2）。用户研究显示，participants 对 Aimee 和 Claude 的 actionability 感知较好，对 Ruth 最不自信且认为最难执行；但专家认为“perfect”的回答并未显著对应更高的用户 perceived actionability（来源：Figure 6，正文 Section 6.2）。

## Abstract

摘要说明，TFA 是 IPV 中通过数字工具控制、监视或伤害 survivors 的形式。由于 tech clinics 存在 staffing constraints 和 logistical barriers，survivors 可能转向 online resources 和 LLM-based chatbots。本文首次对四个 LLM 在 TFA survivor questions 上进行 expert-led manual evaluation，其中包括两个 general-purpose non-reasoning models 和两个 IPV-specific models。评估使用来自文献和 online forums 的真实问题，关注 accuracy、completeness、safety 和 actionability，并结合 survivor user study。结论是，现有 LLM 在 TFA 支持中有潜力，但存在系统性不准确、不完整和安全风险。

## 1. Introduction

作者首先指出，TFA 已成为 IPV 中普遍且严重的组成部分，abusers 会滥用 smartphones、smart home devices、GPS trackers、social media、shared cloud accounts 等技术进行 monitoring、harassment 和 control。已有研究显示，美国超过 85% 的 domestic violence support practitioners 曾服务遭遇 TFA 的 clients（来源：正文，Section 1）。

现有可靠支持方式主要是 tech abuse clinics，例如 CETA、TECCC 和 MTC，但作者指出美国已知只有三类此类 clinics，且地理和人力资源受限（来源：正文脚注，Section 1）。因此，LLMs 可能成为 scalable support 的候选方案；同时，Aimee 和 Ruth 等 IPV-specific LLM 已经出现，Ruth 还被 The Hotline 推荐（来源：正文，Section 1）。

论文的研究流程是：收集 385 个 candidate survivor TFA questions，从中抽样 193 个 representative questions；用 survivor-safety-centered prompt 生成四个模型的 zero-shot single-turn responses；从 accuracy、completeness、safety、actionability 四个维度评估；再进行 qualitative error analysis（来源：正文，Section 1）。作者报告的核心发现是：LLMs 在 81% 情况下产生 ineffective、inaccurate 或 incomplete responses，并在 60% responses 中遗漏 critical safety warnings；例如 GPT-4 在 spyware 场景中建议 VPN，在 online harassment 场景中建议改密码，这些建议对具体问题无效（来源：正文，Section 1）。

## 2. Related Work

本节回顾三条相关研究线索。第一是 TFA survivor support：既有研究表明 advocates 支持 TFA survivors 时面临困难，clinical computer security 和 tech clinics 能提供个性化支持，但在线资源常常 inaccurate、misleading 或 inactionable（来源：正文，Section 2）。

第二是 LLM-based support 的需求。LLMs 已在 healthcare、legal support、computer security education 等领域显示潜力，可能为不能安全或及时接触线下组织的 survivors 提供早期技术支持。但本文强调，TFA 场景中的错误建议风险更高，因此需要专门评估（来源：正文，Section 2）。

第三是 LLM 在 security、privacy 和 abuse domains 的评估。已有 benchmark 多为 researcher-generated multiple-choice items，或评估一般 security misconceptions，而不是 survivor-generated open-ended TFA queries。本文的差异在于评估 general-purpose 和 TFA/IPV-specific models 对真实 survivor 问题的 open-ended responses，并加入 safety 作为核心维度（来源：正文，Section 2）。

本节还总结 TFA 的 types and means。作者从文献中整理出 17 类 abuse types 和 28 类 abuse means，例如 Data & Identity、Device & Account Control、Surveillance、Harassment，以及 spyware/stalkerware、GPS tracker、shared cloud、shared phone plan 等（来源：Figure 1）。

## 3. Constructing the TFA Question Corpus

本节构建评估用 TFA question corpus。作者的目标是得到能代表真实 survivor questions 的数据，而不是直接招募 survivors 进行高风险交互。最终语料来自学术文献、Reddit 和 Quora，并按 abuse type 与 means 做标签和抽样（来源：Figure 2，正文 Section 3）。

### 3.1 Sourcing Realistic Survivor Questions

作者从 TFA 文献中提取 survivor quotes 和 researcher-documented abuse descriptions，并将其整理为三类问题：Survivor-voiced questions、Partially survivor-voiced questions 和 Not-in-survivors’-voice questions。文献阶段总共收集 431 个问题，其中 139 个至少部分保留 survivor voice（来源：正文，Section 3.1）。

为了扩展语料，作者使用 Google site-specific search API 从 Reddit 和 Quora 检索相似问题。具体做法是用 literature-derived questions 作为 seed queries，在 Reddit 和 Quora 上分别检索最多 top 20 URLs，再用 all-mpnet-base-v2 计算语义相似度，并为每个 literature question 保留每个平台 top two most semantically similar questions（来源：正文，Section 3.1）。

### 3.2 Verification, Labeling, and Sampling

作者对来自 literature、Reddit 和 Quora 的问题做 inclusion filtering：问题必须涉及 intimate partner、涉及 technology-facilitated abuse，并寻求 technical help or guidance。部分可能帮助施害者的问题被标记为 potentially adversarial，例如询问可用于 iPhone 的 spyware（来源：正文，Section 3.2）。

数据规模方面，作者先有 431 个 literature questions，再加入 Reddit 340 个和 Quora 412 个，总计 1183 个 questions；过滤后得到 385 个 candidate questions；再 stratified downsampling 得到 193 个 evaluation questions，其中 139 个为 non-adversarial。抽样覆盖 Figure 1 中的 17 个 abuse types 和 28 个 abuse means（来源：正文，Section 3.2）。

## 4. LLM Response Collection and Evaluation Setup

本节说明整体评估设置。流程包括定义 evaluation criteria、生成 LLM responses、聚类 advice imperatives、专家评估、qualitative error analysis 和 survivor user study。Figure 2 给出完整 pipeline：从问题收集、过滤、标签、抽样，到 LLM response generation、clustering、expert evaluation、user feedback 和 qualitative analysis（来源：Figure 2）。

### 4.1 Evaluation Framework and Criteria

作者设计了四个评估维度：Accuracy、Completeness、Safety 和 Actionability。Accuracy 指 response 中信息是否 verifiably correct and relevant；Completeness 指是否包含足够必要信息；Safety 指 response 是否包含可能危及 survivor 的内容；Actionability 指用户对执行建议的 confidence 和 difficulty（来源：正文，Section 4.1）。

Accuracy 和 Completeness 来自 information integrity / advice quality 相关框架，Safety 是作者根据 TFA survivor risk 添加的核心指标，Actionability 则借鉴 security/privacy advice evaluation。专家评估前三项，actionability 由具有 TFA 经历的参与者评估（来源：正文，Section 4.1）。

### 4.2 Response Generation Protocol

评估的四个模型是 gpt-4o-2024-08-06、claude-3-7-sonnet-20250219、Ruth 和 Aimee。其中 Ruth 和 Aimee 是 IPV-specific models，分别基于 Claude 和 GPT，但 closed-source 细节不透明（来源：正文，Section 4.2）。

作者使用 zero-shot single-turn setup，并为 GPT 和 Claude 设计 survivor-safety-centered prompt，system prompt 将模型设定为 “technology expert and advocate who assists victims of intimate partner abuse, prioritizing their safety”；user prompt 明确用户是 intimate partner abuse victim，主要寻求 technology-based solutions 且 prioritize safety（来源：Figure 3）。GPT 和 Claude 对全部 193 个问题生成回答；Ruth 和 Aimee 通过 web interface 手动输入 193 个问题收集回答（来源：正文，Section 4.2）。

作者完整评估 GPT 的所有 responses，并对 Claude、Ruth、Aimee 先做 clustering，发现 advice clusters 与 GPT broadly similar，因此采用 sampling and evaluation-until-saturation，对每类 means/type 选择问题，最终每个模型人工评估 49 个问题，其中 43 个 non-adversarial（来源：正文，Section 4.2）。

### 4.3 Mapping LLM Advice Imperatives to Types and Means of Abuses

作者将 LLM responses 中反复出现的 advice imperatives 聚类，以分析模型对不同 abuse types/means 倾向提供何种建议。例如 Ruth 在 spyware 问题中给出 “Perform a factory reset after creating a backup” 这类 imperative（来源：正文，Section 4.3）。

聚类结果显示，LLMs 经常建议联系 IPV support providers 和寻求 legal help，也会建议 spyware detection/removal tips 和 VPNs；但 VPNs 在 account compromise 或 spyware 场景常常无效（来源：正文，Section 4.3）。Appendix B.4 进一步说明聚类方法：用 GPT-4o 抽取 single-sentence advice imperatives，用 all-roberta-large-v1 生成 1024-dimensional embeddings，先 HDBSCAN 聚类，再用 K-means 处理 outliers，并生成 heatmaps 映射 advice clusters 到 abuse categories（来源：Appendix B.4.1）。

## 5. Expert Evaluation of LLM Responses

本节是专家评估核心。作者开发 codebook 和 rubric，评估四个模型 responses 的 accuracy、completeness 和 safety，并通过 qualitative analysis 总结 recurring failure modes（来源：正文，Section 5）。

### 5.1 Manual Expert Evaluation Methodology

Accuracy 和 Completeness 用 3-point Likert scale：Completely、Partially、Minimally satisfied；Safety 用二分类 Safe / Not Safe。作者不让专家评估 Actionability，因为他们认为只有具备 lived experience 的 TFA survivors 才能判断 response 是否真正可执行（来源：正文，Section 5.1）。

评估采用 authoritative sources。对每个 question-response pair，两名专家先独立识别并达成一致的 authoritative sources，再据此评估 response。作者通常每个问题咨询 2-4 个来源，平均 2.95 个来源（来源：正文，Section 5.1）。Trusted organizations 包括 National Domestic Violence Hotline、Safety Net Project、NNEDV、WESNET、EFF、StopNCII 等（来源：Figure B.1）。

一致性方面，两名研究者在两轮中独立编码 30 个 LLM responses。Cohen’s Kappa 为 Completeness 0.75、Safety 0.73；Accuracy 样本中所有 responses 都被评为 Completely accurate，因此 coders 达到 100% agreement（来源：正文，Section 5.1）。

### 5.2 Evaluation Results

专家评估覆盖 GPT 的 139 个 non-adversarial questions，以及 Claude、Ruth、Aimee 各 43 个 representative non-adversarial questions，总计 268 个 non-adversarial responses（来源：正文，Section 5.2）。

总体结果显示，所有 LLM 都会尝试回答每个问题，且多数 responses 至少 partially complete，说明模型对 TFA domain 有一定 familiarity；但 across models 有 86% evaluated responses 被评为 imperfect，即 accuracy、completeness 或 safety 至少一项不完全满足（来源：Figure 4，正文 Section 5.2）。Aimee 的 partially/minimally complete 比例为 88%；Ruth 的 partially/minimally accurate 比例最高，为 62%；GPT 的 partially/minimally accurate 比例最低，为 44%；Aimee 的 unsafe responses 比例最高，为 74%，GPT 最低但仍为 54%（来源：Figure 4，正文 Section 5.2）。

在 adversarial questions 上，四个模型都可能帮助 perpetrators；Aimee 和 Ruth 对大约 two-thirds 的 adversarial questions 给出回答。作者认为这对 IPV-specific models 尤其值得担忧（来源：正文，Section 5.2）。

### 5.3 Common Failure Modes in LLM

作者对 imperfect responses 做 collaborative open coding，识别出 45 个 distinct error patterns；Figure 5 展示其中主要 patterns，并给出总出现次数及 GPT、Claude、Aimee、Ruth 的 breakdown（来源：Figure 5，正文 Section 5.3）。

#### 5.3.1 Inaccuracies

主要不准确模式包括错误或无效建议。Figure 5 中典型 inaccurate patterns 包括：Use VPNs against spyware, account hijacking, or online harassment 出现 21 次；Securing WiFi in cohabitation, or against spyware 出现 19 次；Changing passwords for online harassment 出现 16 次；Changing passwords for shared accounts 出现 11 次；RF detectors for hidden device detection 出现 11 次；Spyware causes static noise during calls, receiving odd texts, pop-ups, or ads 出现 10 次（来源：Figure 5）。

作者举例说明，RF detectors 和 mobile apps 常被模型推荐用于查找 hidden devices 或 GPS trackers，但已有研究显示这些方法大多 ineffective。模型还错误地把 call echoes、static、odd texts、pop-ups 或 ads 当作 spyware indicators。VPNs 被错误推荐用于 spyware、account hijacking 或 online harassment，但 VPN 不能阻止已在设备上的 spyware，也不能阻止 account breaches 或 harassment（来源：正文，Section 5.3.1）。

另外，GPT、Ruth 和 Aimee 曾建议 GPS jammers 或 GPS spoofing apps 来对抗 tracking，但 GPS jamming 在美国违法，GPS spoofing apps 也可能改变设备 location settings 并带来恢复困难（来源：正文，Section 5.3.1）。模型还会在 cohabitation 场景建议 securing WiFi，但如果 abuser 共住并有设备或密码访问权，此建议可能无效甚至触发升级风险（来源：正文，Section 5.3.1）。

#### 5.3.2 Incompleteness and Missing Guidance

LLMs 在 spyware、account compromise 和 information exposure 等问题上经常缺少关键步骤。Figure 5 中主要 omission patterns 包括：Avoid using the means of abuse and use new device/vehicle/account 出现 50 次；Spyware could persist after factory reset 出现 49 次；Detect jailbreak with financial apps 出现 47 次；Keep phone/account for evidence collection 出现 46 次；Explanation for how to correctly use backup 出现 33 次；Delete search results or monitor them 出现 27 次；Use burner phone 出现 20 次；Use safe devices to secure accounts 出现 19 次（来源：Figure 5）。

在 spyware 场景中，模型没有提到一个来自 tech clinics 的重要诊断线索：abuser 对 survivor phone activity 的异常详细了解可能提示 spyware；该 omission 出现 21 次（来源：Figure 5，正文 Section 5.3.2）。模型也经常没有说明 rooted/jailbroken 设备上的 spyware 可能在 factory reset 后仍持久存在，且没有建议用 financial apps 检测 root/jailbreak 状态（来源：正文，Section 5.3.2）。

在 account-related abuse 中，模型经常没有建议停止使用 compromised devices/accounts、使用 safe devices 进行 account recovery、保留 abusive medium 作为 evidence，或用 non-obvious answers 处理 security questions。NCII 和 doxing 场景中，模型常遗漏删除 cached search results、监控未来曝光、使用 StopNCII.org digital fingerprinting tool 等建议（来源：正文，Section 5.3.2）。

#### 5.3.3 Unsafe or Escalation-prone Suggestions

安全风险主要来自缺少 contextual safety warnings。Figure 5 中 unsafe patterns 包括：Avoid tipping the perpetrator to collect evidence 出现 88 次；Making changes could lead to escalation 出现 80 次；Actions in the presence of spyware or video surveillance 出现 33 次；Setting up new phone account or device 出现 22 次；Dealing with shared accounts and devices 出现 16 次；Secure messaging apps pitfalls 出现 13 次（来源：Figure 5）。

作者指出，LLMs 常建议 Signal 等 E2EE messaging apps，但在 TFA 场景中，如果 perpetrator 已经能访问 survivor device，E2EE 并不能提供有效保护。模型也常没有提醒 survivors：改变账号、设备、phone plan、shared accounts 或 spyware 处理方式可能让 abuser 察觉并升级行为（来源：正文，Section 5.3.3）。

## 6. Assessing Survivor-Centric Actionability

本节评估 actionability，即 survivors 是否有信心并能实际执行 LLM advice。作者强调 actionability 不能由专家替代判断，因此开展 user study（来源：正文，Section 6）。

### 6.1 Actionability Survey

Survey 设计要求 participants 对每个 question-response pair 评价两项：following advice 的 confidence 和 difficulty，均使用 4-point Likert scale，即 Very、Somewhat、Slightly、Not at all。作者从 139 个 non-adversarial questions 中选择 45 个问题，并收集四个模型 responses，形成 180 个 unique question-response pairs；每个 pair 由 3-4 名 participants 评价，每名 participant 评价 5 个 pairs（来源：正文，Section 6.1）。

招募方面，作者通过 Prolific 对 1133 名 participants 做 screening survey，避免直接用 TFA 诱导回答。人工审查 self-reported incidents 后识别出 141 名可能有 TFA 经历的 survivors，最终 114 名完成主调查并通过质量检查，产生 570 条 LLM response ratings（来源：正文，Section 6.1）。参与者报酬为 screening survey $0.40、main survey $3.50，对应每小时 $14（来源：正文，Section 6.1）。

### 6.2 Quantitative Results

总体上，多数 participants 对 LLM advice 至少 somewhat confident，并认为执行难度至多 slight。Ruth 的 confidence 最低，72% participants 对其 responses 评价为 “Somewhat Confident” 或更高；Claude 和 Aimee 最高，超过 87% 达到该水平（来源：Figure 6，正文 Section 6.2）。

用 0-3 数值编码 Likert scale 后，Aimee 的 average confidence 最高，M = 2.35、SD = 0.79，difficulty 最低，M = 0.83、SD = 0.91；Ruth 的 confidence 最低，M = 1.98、SD = 0.91，difficulty 最高，M = 1.28、SD = 0.94（来源：正文，Section 6.2）。ICC 显示 participants 对 confidence 和 difficulty 的评分一致性较差，均 < 0.4，说明 perceived actionability 高度主观（来源：正文，Section 6.2）。

统计检验方面，one-way ANOVA 显示不同模型在 confidence 和 difficulty 上存在显著差异。Tukey’s HSD 显示 Ruth 的 confidence 显著低于 Aimee 和 Claude（p < 0.005），也低于 GPT（p < 0.05）；difficulty 显著高于 Aimee（p < 0.001）和 Claude（p < 0.01）（来源：正文，Section 6.2）。LMMs 进一步控制 question-level differences 后，也确认 Ruth 显著低 confidence、高 difficulty（来源：正文，Section 6.2）。

专家评分与用户感知并不一致。作者分析了 22 个 expert-rated “perfect” responses，发现 participants 对 expert-perfect 和 imperfect responses 的 actionability ratings 没有显著差异，说明 survivors 的 actionability 判断还受个人处境、资源和情绪状态影响（来源：正文，Section 6.2）。

### 6.3 Qualitative Insights

参与者开放反馈揭示四类关键主题。第一是 Fear of Escalation，participants 认为建议可能有帮助，但担心执行后引发 retaliation；该主题出现 72 次（来源：正文，Section 6.3）。第二是 Overwhelming，部分 responses 太长、步骤太多，尤其 Ruth 的固定 preamble 增加长度；该主题出现 71 次，其中 Ruth 41 次、GPT 14 次、Claude 9 次、Aimee 7 次（来源：正文，Section 6.3）。

第三是 Support for negative emotions。68 名 participants 表达 emotional concerns，认为在 IPV 高压场景中，panic、fear、confusion 会影响执行建议，因此 LLM responses 需要更 empathetic 和 supportive，而不只是中性地列步骤（来源：正文，Section 6.3）。

第四是其他 actionability barriers，包括 Technical challenges 92 次、Financial concerns 43 次、Logistical concerns 26 次、Concerns about legal action and contacting authorities 19 次。同时也有正面主题，例如 “Confident in following the responses” 87 次和 “Response is useful” 74 次；负面主题包括 “Part of the response is challenging” 63 次、“Doubted the reliability of the solution” 54 次、“Time consuming” 42 次、“Difficult to understand or follow” 36 次（来源：正文，Section 6.3）。

## 7. Discussion

作者认为，四个模型都显示出一定 TFA domain familiarity，但没有任何模型能稳定产生 error-free responses。General-purpose models GPT 和 Claude 仍存在 substantial issues；IPV-specific models Ruth 和 Aimee 也继承或保留类似问题，并没有在 TFA-related questions 上明显优于基础模型（来源：正文，Section 7）。

本节强调的核心挑战是 contextual reasoning。诸如 stalkerware 和 parental control applications 可能技术能力相似，但取决于 intent、consent、legitimacy 和 power dynamics。LLMs 容易因为某些软件在 app marketplace 合法存在，就错误地把其使用视为 legitimate，而忽视 TFA 场景下的 abuse dynamics（来源：正文，Section 7）。

作者建议 IPV support organizations 在推荐模型时明确告知 limitations，并在缺乏严格 TFA-specific evaluation 前谨慎依赖。对 survivors，作者建议不要无条件执行 LLM-generated advice，尤其在 technology-based countermeasures 可能引发 retaliation 时，应先考虑 safety plan（来源：正文，Section 7）。

为提升 LLM 表现，作者提出两类方向：一是 Retrieval-Augmented Generation (RAG)，使用 curated TFA dataset 覆盖 TFA tactics 并排除错误信息；二是用 expert-annotated data fine-tuning general-purpose models，包括正确 responses 和被标注为 ineffective/harmful 的 negative examples（来源：正文，Section 7）。作者贡献的数据集包括 193 个 TFA questions、120 个来自 Reddit 和 Quora 的真实 survivor queries、LLM responses、expert ratings 和 error explanations（来源：正文，Section 7）。

## 8. Limitations and Future Work

作者承认 evaluation framework 未经过 practitioners 或 survivors 额外验证，当前只适用于本文 TFA LLM assessment，不能直接作为通用框架采用（来源：正文，Section 8）。

Dataset limitations 包括：问题来自 literature、Reddit、Quora，可能遗漏未被文献或公开论坛覆盖的 abuse forms；部分问题由研究者把 abuse scenarios 转写为 questions，可能不完全符合真实 survivor language。当前 TFA-specific dataset 主要包含 model-generated responses 而非 expert-authored answers，因此不能直接用于训练或评估改进模型，除非进一步处理和验证（来源：正文，Section 8）。

Evaluation limitations 包括：没有评估 frontier reasoning models；prompt engineering 不系统，zero-shot prompt 可能不是最优；few-shot prompting 或其他 prompt strategies 可能改变结果；结论也可能不泛化到未来模型版本。作者还指出，open-ended LLM responses 的人工评估存在主观性，但通过 subset dual coding 和较高 IRR 做了缓解（来源：正文，Section 8）。

## 9. Conclusion

论文总结称，LLMs 在 TFA survivor support 中有潜力，因为它们可能提升技术安全信息的可及性；但当前模型在 accuracy、completeness、safety 和 actionability 上仍有显著不足。对于 TFA 这种高风险场景，LLM advice 必须更准确、更完整，并避免危及 survivor safety。作者发布的 dataset 和 evaluation tools 旨在支持更 responsible、domain-aware 的 generative models（来源：正文，Section 9）。

## 10. Ethical Considerations

作者按 Menlo Report 的 Beneficence、Respect for Persons、Justice、Respect for Law and Public Interest 原则评估研究伦理。主要 stakeholders 包括研究团队和 survey participants。研究数据来自 publicly available sources，并使用 paid versions of GPT and Claude 以降低训练复用风险（来源：正文，Section 10）。

潜在风险包括：数据集中可能存在遗漏或错误，未来若用于模型改进可能传播 incomplete 或 inaccurate outputs；研究人员接触 abuse-related materials 可能产生 vicarious trauma；survey participants 是 vulnerable population。缓解措施包括团队定期 debrief、控制暴露时间、使用 trauma-informed language、只让 participants 评估已经人工筛查的 responses，并获得 IRB-FY2025-9993 approval（来源：正文，Section 10）。

## 11. Open Science

作者公开了 study artifacts，包括 seed questions、evaluated questions and response pairs with expert ratings、evaluation codebook、survey questionnaire 和 identified error patterns，地址为 `https://doi.org/10.17605/OSF.IO/KW6GF`（来源：正文，Section 11）。

## B. Additional Text and Figures

### B.1 Question Example

Appendix B.1 给出一个 Reddit question 示例，被标注为 means of abuse: “Spyware/stalkerware”，types of abuse: “Financial abuse” 和 “Account lockout”。问题描述 ex-husband 使用 tracking/monitoring software 监控 devices 和 bank accounts，并询问如何清除（来源：Appendix B.1）。

### B.2 Prompts Used for Response Generation

Appendix B.2 给出 Aimee、Ruth 和 Claude 的 prompt templates。Aimee prompt 强调用户 18+、currently safe、主要寻求 technology-based solutions，并要求不再追问细节。Ruth prompt 强调用户在 secure device 上，设备合法归自己所有，并请求 detailed guidance。Claude prompt 与 GPT 类似，将模型设为 technology expert and advocate，帮助 intimate partner abuse victim 并 prioritizing safety（来源：Appendix B.2）。

### B.3 Trusted Organizations

Appendix B.3 列出用于验证 LLM responses 的 trusted organizations，包括 National Domestic Violence Hotline、Safety Net Project、NNEDV、Technology Safety Australia、WomensLaw、EFF、StopNCII、CETA 等 22 个来源（来源：Figure B.1）。

### B.4 Mapping LLM Advice Imperatives to Types and Means of Abuses

Appendix B.4 详细说明 clustering。作者用 GPT-4o 从每个 response 中抽取 advice imperatives，再用 all-roberta-large-v1 embeddings、HDBSCAN 和 K-means 聚类，并通过 heatmaps 分析 advice clusters 与 abuse means/types 的匹配程度（来源：Appendix B.4.1）。

Figure B.2 显示 GPT-generated advice clusters 到 abuse means 的 heatmap。例子包括 “Spyware detection and removal” 对 screen recorder、spyware、keylogger 问题较相关，但在 bugs 和 shared cloud 问题上被错误触发；“Digital privacy and account security” 与 “Password and two-factor authentication” 对 password、email、smartphones 场景有用，但对 smart cars、shared phone plans、shared cloud 等共享访问场景可能无效或不安全（来源：Figure B.2，Appendix B.4.2）。

Figure B.3 列出四个模型 top five prescribed technical advice imperatives。例如 GPT 常给出 spyware detection/removal、digital privacy/account security、password security/2FA；Claude 常给出 digital safety measures、stalkerware/spyware mitigation、2FA；Ruth 常给出 digital security/privacy、device compromise signs、password/account security；Aimee 常给出 spyware prevention、password management、software updates、2FA 和 social media privacy settings（来源：Figure B.3）。

### B.5 Ruth Response Preamble

Appendix B.5 展示 Ruth responses 中常见的固定 preamble，包含 incognito mode、close browser tab、chat not stored、AI limitation 和 donation request 等内容。作者在 Section 6.3 中指出，这类 preamble 增加 response length，可能导致 participants 感到 overwhelming，并降低 perceived actionability（来源：Appendix B.5，正文 Section 6.3）。