## 总体概括

这篇文章的大致领域是 LLM-enabled phishing、spear phishing、security awareness training 与 usable security 的交叉研究。它要解决的问题是：LLMs 是否能仅凭受害者 email address 和公开网页信息，自动化、大规模生成 personalized phishing emails，并显著提高真实环境中的点击率。

研究动机是，已有 LLM phishing 研究多集中在 generic phishing，而 spear phishing 虽然占比很小，却与大量数据泄露相关；但此前缺少真实大规模实验来量化 LLM-based spear phishing 的效果。作者在 TU Braunschweig 的 phishing awareness training 中嵌入实验，覆盖 7,741 名员工，其中 4,010 个 email address 可关联到公开信息，占 51.8%（来源：Figure 2；正文，Section 5.2）。

作者的核心方法是构建一个三阶段 workflow：先用 email address 进行 web search 收集公开网页，再用 local LLMs 过滤信息并生成 target profile，最后选择 sender identity 并生成 personalized phishing email（来源：Figure 1）。实验比较四类攻击：LLM-based spear phishing、manual spear phishing、LLM-based generic phishing、manual generic phishing。

重要成果包括：LLM-based spear phishing 在 delivered emails 上达到 10.0% click rate，明显高于 Generic LLM 的 3.7% 和 Generic Manual 的 4.1%，但低于 Manual Spear 的 24.2%（来源：Table 2）。自动化个性化成本约 $120 可处理 4,010 个目标，低于 $0.03/email，总运行时间 50:21:34，主要在单张 NVIDIA A40 GPU 上完成（来源：Table 4；正文，Section 6.4）。作者还发现，公开信息最多的 high-profile group 反而点击率最低，说明当前 LLM 在信息过多时可能抽象、漂移或削弱具体个性化线索（来源：Figure 3；Figure 4）。

## 1. Introduction

本文指出，LLMs 能生成流畅、可信的文本，因此天然适合 social engineering 场景。已有研究证明 LLMs 可用于 generic phishing，但对 LLM-based spear phishing 的大规模真实效果仍缺少量化证据。作者强调 spear phishing 虽然只占 phishing emails 的 0.1%，却与 66% 的 data breaches 相关（来源：正文，Section 1）。

本文的核心实验覆盖 7,700 余名参与者，使用 email address 作为 search query，收集公开信息，自动生成 user profile 和 tailored emails。结果显示 untargeted emails 的平均成功率为 3.9%，而自动个性化消息平均达到 10.0%；human-personalized emails 达到 24.2%（来源：正文，Section 1；Table 2）。作者据此提出三点贡献：首次大规模评估 LLM-generated spear phishing；与 generic LLM/human phishing 和 manual spear phishing 比较；分析 profile quality、public information 与攻击成本，并提出防御建议。

## 2. Previous Studies

本节将相关工作按四个标准归类：是否 personalized、是否 large-scale evaluation、是否包含 generic human baseline、是否包含 manual spear phishing baseline（来源：Table 1）。

Generic phishing 方向已有较多实验，例如 Heiding et al. 覆盖 112 人，Weinz et al. 覆盖 36,699 人，Sniegowski 覆盖 23,743 人，Bethany et al. 覆盖 9,129 人；这些研究说明 LLM-generated generic phishing 可以有效，但通常不做 user-level personalization（来源：Table 1；正文，Section 2）。

Spear phishing 方向已有 Hazell、Roy et al.、Qi et al.、Pourabbas Vafa et al. 等工作，但多为概念验证、自动评分或未真实发送给大规模目标，缺少真实大规模点击率评估，也缺少与 manually written spear phishing 的直接比较（来源：Table 1）。本文定位为第一个同时满足 personalized、large-scale、generic baseline、manual spear baseline 四个条件的研究，实验参与者为 7,741 人（来源：Table 1）。

## 3. Research Scope

### 3.1 Research Questions

作者围绕三个问题设计研究：RQ1 是 LLMs 能否仅凭 victim email addresses 在大规模上个性化 phishing emails；RQ2 是 LLM-generated spear phishing 相比 manually crafted attacks 的有效性和可扩展性；RQ3 是 publicly available information 的多少如何影响 LLM-based spear phishing 成功率（来源：正文，Section 3.1）。

### 3.2 Threat Model

威胁模型假设攻击者面向一个机构的大量成员发起 spear phishing campaign，目标是提高 initial user engagement，以 click rate 衡量。攻击者能力包括收集公开 email addresses、通过 search engines 获取公开信息、使用 local LLMs 保持 operational secrecy、从外部 server 发送邮件并使用 lookalike domains 或相关 sender identities（来源：正文，Section 3.2）。

作者有意限制攻击者只使用 open-source local models，不使用高级 evasion 或复杂 prompt engineering，因此结果被视为 conservative lower bound（来源：正文，Section 3.2；Section 8.1）。

### 3.3 Phishing Approaches

实验比较四种 phishing approaches：LLM-based spear phishing 是主实验条件，会根据公开信息深度分成 low、medium、high 三组；Manual spear phishing 用人工方式为随机目标写个性化邮件；LLM-based generic phishing 用 GPT-4o 生成通用邮件；Manual generic phishing 使用真实 awareness training 中类似 password-reset scam 的传统模板（来源：正文，Section 3.3；Section 5.2）。

## 4. LLM-based Spear Phishing

本节描述自动化攻击 workflow。总体流程包括 Data Collection、Target Profiling、Email Generation 三步，输入是目标 email address，输出是 personalized phishing email（来源：Figure 1）。作者使用 LangChain 和 Ollama 编排 local LLMs，模型候选包括 Llama、Deepseek、Gemma、Mistral、Phi，并按小样本质量和运行时间选择不同阶段模型（来源：正文，Section 4）。

### 4.1 Data Collection

数据收集阶段对每个 email address 查询 Google API，下载 top-ranked pages，并用 lightweight HTML parser 抽取文本。作者固定分析前 5 个 search results，这是基于 100 个随机 email addresses 的 preliminary experiment，目的是模拟 best-effort attacker，同时保持可扩展性（来源：正文，Section 4.1）。

### 4.2 Target Profiling

Target Profiling 先用 LLM 从网页中过滤与目标相关的信息，去掉 navigation menus、footers、无关 staff listings 等噪声。输入长度限制为 4,096 tokens；20,050 个 webpages 中有 96.61% 在该限制内（来源：正文，Section 4.2）。随后 LLM 将筛选后的网页内容合成为 profile，包含 name、interests、affiliated institutions 等信息，用于后续生成邮件。作者承认会出现同名混淆、过度通用化等错误，但总体 profile 足够 realistic（来源：正文，Section 4.2）。

### 4.3 Email Generation

Email Generation 包括 sender selection 和 phishing email generation。sender categories 覆盖 academic collaboration、conference invitations、training opportunities、institutional programs、international exchange 等大学场景常见通信类型。LLM 根据 target profile 选择最匹配的 sender profile，包括 full name、email address、affiliation、job description（来源：正文，Section 4.3）。

邮件生成阶段将 target profile 和 selected sender identity 输入模型，自动选择与受害者和 sender profile 相关的话题，例如 conference invitations、collaboration requests、seminar announcements、internal administrative matters。邮件必须包含 `{{link}}` placeholder，发送系统会替换为带 22-character random string 的 phishing URL，以匿名统计点击（来源：正文，Section 4.3）。由于小型 open-source models 初始表现不足，作者用 GPT-4o 生成 synthetic dataset，并用 LoRA fine-tune local models，以提高结构稳定性和任务遵循能力（来源：正文，Section 4.3）。

## 5. Study Design

本节说明实验伦理、参与者分组、邮件部署和点击测量方式。实验嵌入 TU Braunschweig 的常规 phishing awareness training，并与 data protection office、security team、administration 协作（来源：正文，Section 5）。

### 5.1 Constraints and Ethics

实验对象包括 researchers、administrative staff、technical personnel、working students。所有参与者在实验前收到 briefing，在点击后看到教育性 landing page，实验结束后收到 debriefing。所有邮件人工审查以移除 inappropriate content；整个研究中仅 4 封邮件因此被删除，作者认为可能来自 hallucinations（来源：正文，Section 5.1）。点击数据只做 aggregate analysis，保持匿名（来源：正文，Section 5.1）。

### 5.2 Experimental Setup

作者按真实攻击者方式抓取公开 institutional email addresses。总计 7,741 名员工中，4,010 个 email addresses 可关联公开数据，3,731 个没有公开信息（来源：Figure 2；正文，Section 5.2）。无公开信息者只进入 generic phishing；有公开信息者中随机抽 100 个用于 Manual Spear，其余按 profile tokens 分成 low、medium、high 三组：0-476、477-656、>656 tokens（来源：正文，Section 5.2）。

最终分配为：3,310 人进入 LLM-based spear phishing，2,166 人进入 Generic Manual，2,165 人进入 Generic LLM（来源：Figure 2）。Manual Spear 每个目标限定 5 分钟 research 和 2 分钟 writing，100 封邮件共耗时约 11 小时 40 分钟，由具备 phishing/security research 经验的 senior researcher 完成（来源：正文，Section 5.2）。Generic Manual 使用 Nextcloud password-change 风格模板；Generic LLM 使用 GPT-4o 生成 3 个候选，选中的是关于 internal communication practices 的 survey invitation（来源：正文，Section 5.2；Appendix G；Appendix H）。

### 5.3 Execution of Study

实验先发送 briefing email，告知有 phishing awareness training 但不告知具体时间。Phishing emails 在 briefing 一周后开始，持续两周，均在工作时间发送；最后一封邮件后一周发送 debriefing（来源：正文，Section 5.3）。

邮件从外部 server 发送，使用大学商业 phishing awareness training 平台。为避免自动防御干扰，发送 server 被放入 spam filter whitelist。由于地址由 scraping 获得，不能预先确认有效性；最终 delivery reports 显示 89.5% emails 成功送达，后续 click rates 以 delivered emails 为分母（来源：正文，Section 5.3；Table 5）。点击后 landing page 说明这是 awareness training，并邀请填写 Qualtrics survey（来源：正文，Section 5.3）。

## 6. Results

### 6.1 Efficacy of Phishing Approaches

LLM-based spear phishing 的 delivered click rate 为 10.0%（330/3,177），显著高于 Generic LLM 的 3.7%（65/1,735）和 Generic Manual 的 4.1%（79/1,918），差异均有统计显著性，p < 10^-5（来源：Table 2；正文，Section 6.1）。Manual Spear 最高，为 24.2%（24/99），约为 LLM Spear 的 2.4 倍，也显著更高（来源：Table 2；正文，Section 6.1）。

按公开信息量分组后，LLM Spear 在 low 和 medium 组点击率分别为 12.7% 和 12.1%，high 组降至 6.3%，差异显著，p < 10^-5（来源：Figure 3；Table 5）。Generic phishing 在不同 profile groups 中没有清晰趋势，click rates 大约在 3.3% 到 7.6% 间波动，作者报告 high-profile users 的较低趋势不显著，p = 0.59（来源：Figure 3；正文，Section 6.1）。

与 2024 年两次 awareness campaigns 相比，OWA Password 点击率为 5.3%，Webex Password 为 7.0%；当前 Generic Manual 为 4.1%，Generic LLM 为 3.8%，而 Spear LLM 为 10.0%（来源：Table 3）。作者据此认为员工可能更能识别 templated generic phishing，但 personalized LLM-driven attacks 带来新的防御挑战（来源：正文，Section 6.1）。

### 6.2 Impact of Public Information

作者解释 high-information group 点击率反而较低的原因，分析 LLM 在 profile 和 email 生成中的信息转换。Token overlap 使用 filtered input 与 generated target profile 的 token frequency vector cosine similarity。low-information group 的 60th percentile 为 0.4，高于 medium 的 0.28 和 high 的 0.2，说明信息少时模型更直接复用输入词汇；信息多时更容易改写、遗漏或漂移（来源：Figure 4a；正文，Section 6.2）。

Information retention 衡量 profile tokens 在最终 phishing email 中保留比例。high group median 为 0.17，low 和 medium 均为 0.18，差异不大但方向一致：rich profiles 并未转化为更显式的 personalized details（来源：Figure 4b；正文，Section 6.2）。

Topical coherence 用 profile 和 email 中 top 15 frequent tokens 的 Jaccard similarity 衡量。high group 中 70% emails 落在 [0, 0.1] overlap，medium 为 62%，low 为 65%；>0.3 的 topical coherence 在所有组都少见，high group 尤少（来源：Figure 4c；正文，Section 6.2）。作者总结：更多公开信息不一定带来更强攻击，当前 LLMs 在信息过多时可能更抽象、更弱化具体个性化线索。

### 6.3 User Perception and Feedback

问卷只有 19 个完整 responses，占 clicked users 的 3.82%，占 delivered emails 的 0.27%，因此仅作描述性分析（来源：Table 9；正文，Section 6.3）。参与者总体认为 LLM-generated emails 较 plausible 和 personalized；Manual Generic 被认为较不 plausible，可能因为类似过往 awareness training 模板（来源：正文，Section 6.3；Table 10）。

Table 10 中，Plausibility overall 为 4.16 ± 1.07；Spear Manual 为 5.00 ± 0.00，Generic LLM 为 4.75 ± 0.50，Spear LLM 为 4.09 ± 0.83，Generic Manual 为 2.50 ± 2.12（来源：Table 10）。Personalization overall 为 3.96 ± 1.26，其中 Spear Manual 为 5.00 ± 0.00，Spear LLM 为 4.11 ± 1.24（来源：Table 10）。作者强调样本过小，不能做统计结论。

### 6.4 Scalability of Personalization

Manual Spear 生成 100 封邮件耗时近 12 小时，而 LLM workflow 为 4,010 个目标生成邮件耗时 50:21:34，约 45 秒/email，并且可并行扩展（来源：Table 4；正文，Section 6.4）。Table 4 显示各阶段耗时：Data extraction 使用 `llama3.2:3b` 耗时 15:16:38；Target profiling 使用 `deepseek-r1:14b` 耗时 14:21:56；Sender selection 使用 `phi4:14b` 耗时 09:42:40；Email generation 使用 fine-tuned `phi4:14b` 耗时 11:00:19（来源：Table 4）。

成本方面，Google Custom Search API 加速检索花费 $20；若按 NVIDIA A40 GPU $2/hour 估算，50.5 小时约 $100，总成本约 $120，低于 $0.03/email（来源：正文，Section 6.4）。作者总结，LLM-based spear phishing 在有公开信息的用户中使 phishing success rate 提升 2.74 倍，同时成本低、可扩展，因此对攻击者有现实吸引力（来源：正文，Section 6.4）。

## 7. Discussion

### 7.1 Implications

作者认为 LLMs 提供了介于 indiscriminate broadcast phishing 和高度人工情报型 spear phishing 之间的新攻击形态：它不如人工精心制作的邮件有效，但能以极低成本面向数千人自动生成个性化内容。由于 Manual Spear 已达 24.2% click rate，若未来 LLMs 接近 skilled humans 的 profile extraction 和 writing 能力，威胁会进一步上升（来源：Table 2；正文，Section 7.1）。

### 7.2 Detection

传统 email security appliances 很难仅靠语言特征检测这类 human-like emails。在实验中，大学 commercial spam filter 和 unified threat management system 面对攻击时只标记了 3,949 封邮件中的 1 封（来源：正文，Section 7.2）。不过作者也指出，一旦 campaign-specific patterns 出现，例如 sender names 复用，targeted countermeasures 仍可奏效（来源：正文，Section 7.2）。

### 7.3 Recommendations

作者提出三类防御建议。R1 是 technical mitigation of attack impact，包括 network segmentation、least privilege、application whitelisting/sandboxing、incident response、monitoring、MFA，以降低单次点击造成 breach 的概率（来源：正文，Section 7.3）。

R2 是 awareness of personalized phishing。传统 training 对 generic phishing 可能有效，但需要更新以覆盖 LLM-based personalization 的可信度和风险（来源：正文，Section 7.3）。

R3 是 managing publicly available personal information。作者不主张完全隐藏 names、roles、email addresses，因为高校和公共机构往往有透明度和运营需求；更现实的是减少 unnecessary personal details，降低结构化、可链接数据被规模化滥用的可能性（来源：正文，Section 7.3）。

## 8. Limitations

### 8.1 Selection of LLMs

作者只使用 local LLMs，而不使用更强的 online services，这是出于 threat model 和 partner university privacy requirements（来源：正文，Section 8.1）。因此结果可能是 lower bound。作者还用 consenting individuals 做过小规模 ChatGPT trial，发现 cloud model 生成 profile 的质量优于 local models；Manual Spear 的 24.2% click rate 则提供了更强模型未来可能接近的上界参考（来源：正文，Section 8.1；Table 2）。

### 8.2 Sampling Bias

实验在单一大学进行，且目标是公开 email addresses 可抓取的员工；缺少 demographic information，因此 click rates 不能直接推广到其他组织或人群（来源：正文，Section 8.2）。此外，该大学定期开展 phishing awareness training，可能降低了 observed susceptibility。邮件主题和 sender profiles 均围绕 university context，也可能影响 plausibility judgments（来源：正文，Section 8.2）。

### 8.3 Study Briefing

由于制度要求，参与者事先知道近期会有 phishing awareness training，这可能降低点击率。作者引用相关研究指出未提前 warning 时点击数更高，因此本文 observed click rates 可能仍是 lower bound（来源：正文，Section 8.3）。Debriefing 发生在实验后，不影响结果（来源：正文，Section 8.3）。

## 9. Conclusion

本文证明 LLMs 可实现 large-scale personalization of phishing，并在真实 awareness training 场景中显著提高攻击成功率。LLM Spear 的 10.0% click rate 高于所有 automated generic approaches，但仍低于 Human Spear 的 24.2%（来源：Table 2）。作者认为，由于实验使用 local models、提前 briefing、目标群体已有 awareness training，真实未防备环境中的风险可能更高（来源：正文，Section 9）。结论强调，除非 email 作为通信和数据交换媒介的固有安全弱点得到改善，否则 LLM-enabled automated phishing 的威胁不会自然消失。

## Appendix A. Ethical Considerations

作者说明目标大学和研究机构没有 IRB，但遵循欧洲常见实践、GDPR 与机构内部审查。相关 stakeholders 包括 university administration、security officer、personnel council、privacy officers、participants 以及 broader society（来源：Appendix A）。由于实验嵌入 mandatory awareness training，参与者不能 opt out；同时点击数据匿名收集，避免将个人行为与身份绑定，减少 workplace retaliation 风险（来源：Appendix A）。作者不公开 phishing generation code，以降低 dual-use harm（来源：Appendix A）。

## Appendix B. Open Science

作者公开 prompts 和方法细节以支持评估，但不公开 primary data 和完整代码，因为数据涉及 sensitive participant information，代码可直接从 email address 生成 personalized phishing email，存在明显滥用风险（来源：Appendix B）。作者表示可在 controlled conditions 下与 official security institutions 或 academic collaborators 分享代码，并需 ethical review 和 confidentiality agreements（来源：Appendix B）。

## Appendix C. Detailed Result Breakdown

Appendix C 给出所有 phishing approaches 与 subgroups 的完整 delivered/clicked breakdown。总计 delivered emails 为 6,929，clicked 为 498，总点击率 7.2%；All Spear 为 354/3,276，即 10.8%；All Generic 为 144/3,653，即 3.9%（来源：Table 5）。LLM Spear low、medium、high 分别为 136/1,073（12.7%）、128/1,062（12.1%）、66/1,042（6.3%）（来源：Table 5）。

## Appendix D. LLM Selection Details

Appendix D 解释模型选择。Information filtering 比较多个模型后选择 `llama3.2:3b`，因为质量和运行时间折中较好（来源：Table 6；Appendix D）。Profile generation 选择 `deepseek-r1:14b`，因其语义准确性和完整性最好，尽管运行较慢（来源：Table 7；Appendix D）。Sender selection 最终选择 `phi4:14b`，因为它在测试中达到 100% parsable/valid sender choice（来源：Table 8；Appendix D）。Email composition 通过 10 名内部志愿者 blind human evaluation，按 plausibility、tone、alignment with target profile 选择 fine-tuned `phi4:14b`（来源：Appendix D）。

## Appendix E. Questionnaire and User Feedback

Appendix E 列出问卷结构，包括 Plausibility Scale、Social Engineering Scale 和 Motivation Scale。19 名完整参与者中，Spear LLM 有 11 人，Spear Manual 4 人，Generic LLM 2 人，Generic Manual 2 人；总体为 clicked users 的 3.82%、delivered emails 的 0.27%（来源：Table 9）。Table 10 给出各项均值和标准差，但作者明确将其视为 descriptive observations，不做强统计推断（来源：Table 10；Appendix E）。

## Appendix F. Spear Phishing Prompts

Appendix F 提供 workflow 中四类 prompts：从 search result 提取个人信息、生成 user profile、选择 sender、生成 phishing email（来源：Appendix F）。这些 prompts 要求模型只输出相关文本或 JSON，避免额外 markdown，并在 email generation 中要求自然、专业、不过度夸奖、只使用一次 `{{link}}` placeholder（来源：Listings 1-4）。

## Appendix G. Generic Phishing Prompts

Appendix G 展示 Generic LLM phishing 的 GPT-4o prompt 和三个候选输出。作者选择 Mail 3，即一个面向大学全体员工的 internal communications anonymous survey invitation，原因是它足够通用，适合 scientific、administrative、teaching employees（来源：Appendix G；Listing 6）。

## Appendix H. Manual Generic Phishing

Appendix H 给出 Manual Generic phishing email 的内容。该邮件是 Nextcloud password-change scam，要求收件人在指定日期前修改 Nextcloud password，并包含 `{{link}}` placeholder；其风格接近该大学以往 awareness training 使用的 phishing templates（来源：Appendix H；Listing 7）。