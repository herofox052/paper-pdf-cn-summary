## 总体概括

这篇文章的大致领域是 AI-based phishing website detection 的 Systematization of Knowledge (SoK)，关注学术文献中 phishing website detector 是否满足真实部署所需的功能性与安全性要求，而不只看 reported accuracy。它要解决的问题是：许多方法声称高准确率，但缺少关于 phishing tactics 覆盖、diverse benign pages 上误报、interpretability、concept drift、active attacks、privacy 等方面的系统证据。研究动机来自 phishing 仍是主要网络犯罪入口：2024 年 IC3 记录 phishing 为最常报告的网络犯罪，193,407 起，低于 2023 年的 298,878 起；但所有 cybercrime 损失从 2023 年 $12.5B 上升到 2024 年 $16.6B；2024 年 45% phishing emails 含 phishing site 链接，67.4% phishing attacks 使用 AI（来源：正文，Section 1）。

作者提出 PHILTER (PHishing detection literature Inspection via LLMs and Targeted Expert Review)，用 LLM-assisted evidence extraction + expert validation 来评估 55 篇 AI-based phishing website detection 论文，指标包括 4 个 functionality metrics：Diversity of Phishing Tactics (F1)、Diversity of Benign Pages (F2)、Interpretability (F3)、Evaluation Transparency (F4)，以及 3 个 security metrics：Adaptation to Concept Drift (S1)、Resistance to Active Attacks (S2)、Privacy Preservation (S3)（来源：Figure 1；Table 2）。核心结论是：55 个方法没有任何一个满足全部 7 个要求，只有 18 个方法在超过 1 个指标上达到 High；整体上 F1 无方法达到 High，F2、F3、S1、S2、S3 都存在系统性缺口（来源：Table 3；Table 4）。论文还提出 feature-based、similarity-based、identity-based、hybrid 四类检测策略 taxonomy，用来解释不同策略的 trade-offs。

## 1 Introduction

论文首先说明 phishing website 是 phishing 攻击的重要载体，攻击者通过仿冒品牌、URL 细微变化、AI-generated emails/fake websites、多渠道活动等方式诱骗用户泄露凭据和敏感信息。工业界已有 Google Safe Browsing、Microsoft Defender for Office 365、Cloudflare automated detection 等系统，学术界也提出大量 AI-based detectors，但这些工作常以 benchmark accuracy 为主，缺少真实部署维度的统一评估（来源：正文，Section 1）。

作者的贡献包括三点：第一，提出 PHILTER 框架，用 4 个 functionality + 3 个 security metrics 系统评估 AI-based phishing website detection 文献；第二，设计 LLM-assisted preliminary assessment + expert validation 的 semi-automated pipeline；第三，提出按检测原理划分的 strategy-based taxonomy：feature-based、similarity-based、identity-based、hybrid（来源：正文，Section 1）。Table 1 总结了主要发现和建议：缺少 tactic-labeled evaluation、benign pages 泛化差、interpretability 不足、drift adaptation 不足、active attacks 鲁棒性不足、privacy gaps，以及 complementary strength integration 不足（来源：Table 1）。

## 2 Related Work

作者认为既有 surveys 和 SoKs 多按 input type、feature set、classifier architecture 或 accuracy 组织 phishing detection 文献，但没有把部署相关需求转化为可操作评估维度。Dou et al. 分类 software-based web phishing detection，Das et al. 讨论 real-time detection、active attackers、dataset quality、base-rate fallacy 等挑战，但没有逐篇评估方法是否满足这些要求（来源：正文，Section 2）。

论文还借鉴 Arp et al. 对 ML-based security research 的方法学问题总结，例如 threat modeling 不完整、temporal leakage、class imbalance 下 evaluation measures 不当等。作者指出 PHILTER 中的 evaluation transparency、concept drift、active attacks 对应这些通用安全 ML 问题，而 phishing tactic diversity、benign-page diversity、interpretability、privacy preservation 则是 phishing detection 的具体部署需求（来源：正文，Section 2）。

## 3 Our PHILTER Framework

PHILTER 的总体流程是：先构建 55 篇 AI-based phishing website detection papers 的 corpus，再按 Section 5 的 taxonomy 分类，之后用 Figure 1 所示的 semi-automated pipeline 和 Table 2 codebook 进行评估，最终在 Section 6 分析趋势与 blind spots，并在 Section 7 形成 recommendations（来源：Figure 1；正文，Section 3）。

### 3.1 PHILTER Evaluation Pipeline

PHILTER 使用两个 LLM 进行 preliminary assessment：OpenAI o4-mini-2025-04-16 和 Google gemini-2.5-pro。它们负责抽取 evidence、生成 rationale、提出 preliminary labels；若二者不一致，则调用 o4-mini 扮演 arbitrator，基于全文、codebook 和先前评估生成仲裁结果。LLM 调用使用默认设置：o4-mini temperature = 1、top-p = 1；Gemini temperature = 1、top-p = 0.95、top-k = 64（来源：正文，Section 3.1）。

随后两名专家独立验证 LLM 输出，对照原论文和 codebook 修正误解并解决歧义。117 个 disagreement cases 中，arbitrator LLM 与 Gemini 一致 57.3%，与 o4-mini 一致 42.7%，说明没有明显 model-family bias；LLM-generated rationales 与 expert labels 的总体一致率约 89% / 89.61%（来源：正文，Section 3.1；Appendix Tables 12 and 13）。

### 3.2 Application of PHILTER

PHILTER 对 55 篇论文进行 scope-aware assessment：URL-only 方法只评估 URL lexical/structural patterns 中可见的 tactics 和 manipulations；content-based systems 还评估 DOM manipulation、hidden elements、visual/structural cues；dynamic systems 进一步考虑 runtime evasions，如 deferred forms 和 script-triggered redirects。作者明确不惩罚超出方法 stated design scope 的要求，例如 Lee et al. 在其 scope 内可因 active-attack robustness 获得 High（来源：正文，Section 3.2）。

评分也采用 integration-aware scoring：如果论文明确说明可通过 complementary techniques 满足某要求，该指标可视为满足。例如 server-side detection 结合 client-side hashed URL lookups 来保护敏感数据，可用于满足 privacy requirement（来源：正文，Section 3.2）。

### 3.3 Replicability and Broader Applicability

作者强调 PHILTER 的 codebook 和指标定义支持 reproducible evaluation。该框架还可扩展到 phishing email detection、SMS phishing (smishing) detection、scam detection 等场景，因为这些领域同样需要处理 tactic diversity、false positives、interpretability、concept drift 和 privacy（来源：正文，Section 3.3）。

## 4 PHILTER Metrics and Codebook

作者综合 prior surveys、systematizations、analytical studies 和 industry practices，形成包含 High/Medium/Low fulfillment criteria 的 codebook。codebook 初版由一名作者基于 pilot assessment 编写，另一名作者按 open-coding practices 独立验证，之后经多轮 disagreement discussion 和全体作者 consensus 最终确定（来源：Table 2；正文，Section 4）。

### 4.1 Functionality Metrics (F)

#### 4.1.1 Diversity of Phishing Tactics (F1)

F1 衡量方法是否考虑真实 phishing 中多样化 tactics，如 HTTPS misuse、trusted shared domains、compromised legitimate domains、URL redirection、subdomain spoofing、homograph attacks、IP-address URLs、lexical manipulations、less-popular brand impersonation、internal systems mimicry 等。High 要求方法覆盖多种 tactics 或 tactic-agnostic，并提供 tactic-level dataset breakdown 和 per-tactic performance；Medium 是考虑多 tactics 但没有 per-tactic evaluation；Low 是设计与评估都忽略 tactic diversity（来源：Table 2；正文，Section 4.1.1）。

#### 4.1.2 Diversity of Benign Pages (F2)

F2 衡量 benign webpage evaluation 是否足够多样，以避免 false positive rate 被“容易的”合法页面低估。作者强调应包含 low-reputation/long-tail domains，以及含 legitimate brand elements 的 benign pages，如 PayPal/OAuth widgets、social media buttons、embedded logos。High 要求同时包含这两类 benign diversity；Medium 只包含其一；Low 仅限 high-reputation/popular benign sites（来源：Table 2；正文，Section 4.1.2）。

#### 4.1.3 Interpretability (F3)

F3 衡量 detector 是否提供 clear reasoning。High 要求 per-decision explanations，例如 suspicious visual cues、transparent rules、heatmaps、bounding boxes；Medium 是 global/aggregate interpretability，如 feature importance；Low 是无 global 或 per-decision interpretability。作者提到可用 SHAP、LIME、Integrated Gradients、Grad-CAM 等 XAI 方法（来源：Table 2；正文，Section 4.1.3）。

#### 4.1.4 Evaluation Transparency (F4)

F4 衡量论文是否报告适合 class imbalance 场景的评估指标。High 要求 class-specific metrics，如 Precision、Recall、F1-score，并至少报告 AUC-ROC、AUC-PRC 或 MCC 等 aggregate metric；Medium 是报告部分相关指标但不完整；Low 是遗漏 class imbalance 下必要指标。作者强调 accuracy alone 在 phishing detection 中可能误导，因为 phishing sites 是稀有类（来源：Table 2；正文，Section 4.1.4）。

### 4.2 Security Metrics (S)

#### 4.2.1 Adaptation to Concept Drift (S1)

S1 衡量方法是否处理 phishing tactics 随时间变化导致的 concept drift。High 要求 drift-aware design 或 drift-resilient features，并进行 temporally disjoint evaluation；Medium 是二者满足其一；Low 是默认 phishing tactics 静态。作者列举 continual learning、periodic retraining、stable semantic/visual identity features，以及 train on older data/test on newer samples 等 time-aware protocols（来源：Table 2；正文，Section 4.2.1）。

#### 4.2.2 Resistance to Active Attacks (S2)

S2 衡量方法是否抵抗 deliberate evasions，包括 junk characters、text-to-image replacement、Base64 scripts、obfuscated JavaScript、junk HTML、invisible elements、adversarial examples、dynamic content loading、deferred execution、cloaking 等。High 要求在方法 input modality 和 scope 内评估 diverse active attacks；Medium 只评估部分 relevant attacks；Low 没有 active-attack evaluation（来源：Table 2；正文，Section 4.2.2）。

#### 4.2.3 Privacy Preservation (S3)

S3 衡量 detector 是否保护用户隐私，尤其是是否将 full URLs、query parameters、webpage content、screenshots 等敏感数据传出用户设备。High 要求敏感数据不外传或使用 privacy-preserving mechanisms，如 hashed URL lookups、federated learning、anonymized non-reversible feature vectors；Medium 是部分保护，如 truncated/sanitized URLs；Low 是向外部服务器传输敏感数据用于 inference（来源：Table 2；正文，Section 4.2.3）。

## 5 Study Selection and Taxonomy

本节说明论文如何选择研究对象并构建 taxonomy。作者使用 PRISMA-style process：database search、title/abstract screening、full-text analysis、snowballing（来源：正文，Section 5）。

### 5.1 Study Selection Criteria

作者从 DBLP 检索 query `phishing (url|page|web|site) (detect|attack|adversarial)`，得到 457 个结果；限制 2019-2025 后为 342；排除非 peer-reviewed works 后为 288 篇、来自 178 个 venues；按 CORE A*/A/B conference 和 Scimago SJR Q1 journals 过滤后为 109 篇、来自 46 个 venues（来源：正文，Section 5.1）。

纳入标准是必须提出 end-to-end phishing website detection method，并包含 AI component。排除标准包括纯 heuristics/blacklists/rule-based、其他 phishing media、只分析或攻击现有方法而不提出新检测方法、只做 preprocessing 或 human-centric strategies。title/abstract screening 得到 92 篇，full-text analysis 排除 6 篇后为 86；再对过多的 feature-based papers 做 citation-based filter，保留 38；最后通过 backward/forward snowballing 增加 17 篇，最终分析 55 篇论文（来源：正文，Section 5.1）。

### 5.2 Taxonomy of Phishing Website Detection Methods

作者将 AI-based phishing website detection 方法按核心检测逻辑分为四类：feature-based、similarity-based、identity-based、hybrid。该 taxonomy 的目的不是按输入或模型结构分类，而是解释每类方法如何 reasoning about phishing，以及为何存在不同 trade-offs（来源：正文，Section 5.2）。

#### 5.2.1 Feature-Based Detection

Feature-based methods 从 URLs、webpage content、metadata 中提取 lexical、host-based、structural、semantic 等 features，再用 ML/DL 分类。早期方法依赖 URL length、character distributions、suspicious lexical patterns；新方法用 deep learning 自动学习 representations。BGL-PhishNet 是示例：结合 lexical/host/metadata features、BERT、Graph Neural Networks (GNN)，再用 LightGBM 融合（来源：正文，Section 5.2.1）。

#### 5.2.2 Similarity-Based Detection

Similarity-based methods 通过 visual、structural、textual resemblance 判断 suspect page 是否模仿 legitimate website。PhishIntention 用 computer vision 和 OCR-enhanced logo matching；Phishpedia、VisualPhishNet、DeltaPhish 使用 screenshot comparison、DOM structure analysis、textual similarity 等。这类方法对 brand-targeted campaigns 有效，但依赖 curated reference sets，可能限制 scalability，并影响 zero-day attacks on unseen brands 的检测（来源：正文，Section 5.2.2）。

#### 5.2.3 Identity-Based Detection

Identity-based methods 先推断页面声称代表的 brand/organization，再验证 hosting domain 是否真正关联该 brand。它们通常提取 logos、brand-specific keywords、named entities，并查询 search engines、knowledge graphs 或 LLMs。Tan et al. 结合 logo detection、textual keyword extraction 和 search results validation。与 similarity-based 不同，identity-based 不依赖固定 reference resemblance，而是验证 claimed identity，因此对 emerging brands 更灵活（来源：正文，Section 5.2.3）。

#### 5.2.4 Hybrid Approaches

Hybrid approaches 组合多种策略以利用 complementary strengths。KnowPhish 将 logo matching 与 LLM-based brand extraction 结合；PhishLLM 结合 logo detection、OCR、image captioning 和 LLM brand inference，再用 web search retrieved logos 做 visual validation。也有方法把 feature-based 与 similarity-based 或 identity-based 结合，以覆盖更多证据源，如 features、logos、textual cues、external knowledge（来源：正文，Section 5.2.4）。

## 6 Evaluation Findings

总体结果显示，在 55 篇 phishing detection studies 中，没有任何方法满足全部 7 个 functionality/security requirements，只有 18 个方法在超过 1 个指标上达到 High。多数结果集中在 Medium 或 Low，说明 deployment-critical requirements 仍未充分解决（来源：Table 3；正文，Section 6）。

### 6.1 Metric Fulfillment Across Detection Strategies

Table 4 按 detection strategy 汇总 High/Medium/Low。总体上，F1 为 0% High、84% Medium、16% Low；F2 为 5% High、20% Medium、75% Low；F3 为 18% High、29% Medium、53% Low；F4 相对较好，为 31% High、67% Medium、2% Low；S1 为 16% High、35% Medium、49% Low；S2 为 9% High、36% Medium、55% Low；S3 为 33% High、0% Medium、67% Low（来源：Table 4）。

#### 6.1.1 Feature-Based Methods

Feature-based methods 共 35 个。F1 多为 partial：80% Medium、20% Low；F2 最弱，83% Low；F3 也弱，66% Low、34% Medium；F4 较好，34% High、63% Medium、3% Low。安全方面，S1 为 11% High、20% Medium、69% Low；S2 为 6% High、20% Medium、74% Low；S3 相对较好，43% High、57% Low，主要因为一些方法可在 client side 运行而不外传数据（来源：Table 4；正文，Section 6.1.1）。

#### 6.1.2 Similarity-Based Methods

Similarity-based methods 共 7 个。F1 为 71% Medium、29% Low；F2 为 29% High、14% Medium、57% Low；F3 比 feature-based 更好，为 43% High、14% Medium、43% Low；F4 为 14% High、86% Medium。S1 没有 High，86% Medium、14% Low，原因是依赖 fixed reference lists；S2 为 14% High、71% Medium、14% Low；S3 为 29% High、71% Low，低分主要来自向 external servers 传输 page content（来源：Table 4；正文，Section 6.1.2）。

#### 6.1.3 Identity-Based Methods

Identity-based methods 共 4 个。F1 全部为 Medium，说明能处理 direct impersonation 但缺少 per-tactic evaluation；F2 为 25% High、25% Medium、50% Low；F3 全部 High，因为 brand-domain matching 天然可解释；F4 为 25% High、75% Medium。S1 为 25% High、75% Medium，因 automated brand indexing/search engines 有助于发现新品牌目标；S2 为 25% High、50% Medium、25% Low；S3 全部 Low，因为通常需要 external lookups 并传输 webpage content 或 screenshots（来源：Table 4；正文，Section 6.1.3）。

#### 6.1.4 Hybrid Methods

Hybrid methods 共 9 个。F1 全部 Medium，没有 per-tactic evaluation；F2 为 33% Medium、67% Low；F3 三档各 33%；F4 为 33% High、67% Medium。S1 较混合：44% High、33% Medium、22% Low；S2 为 11% High、67% Medium、22% Low；S3 很弱，89% Low，因为多数 hybrid 方法包含 identity extraction/external lookup，导致 webpage content 或 screenshots 离开设备（来源：Table 4；正文，Section 6.1.4）。

#### 6.1.5 Findings Across Strategies

跨策略看，F1 是共同弱点：所有策略均无 High，Medium 占 71-100%。F2 是另一个主要缺口，feature-based 和 hybrid 几乎都低，similarity-based 与 identity-based 只有少量 High。F3 中 identity-based 明显最好，100% High；feature-based 最弱。F4 是最常被满足的指标，各策略至少报告部分 standard metrics。安全方面，feature-based 在 S1/S2 上最弱；identity-based 和 hybrid 的 adaptability 较好；S3 差异最大，feature-based 因 client-side potential 得分较高，而 identity-based/hybrid 因 external transmission 得分低（来源：Table 4；正文，Section 6.1.5）。

### 6.2 Metric Fulfillment by Input sources, Deployment Modes, and Detection Modes

本节把方法按 input source、deployment mode、detection mode 重新分析，以说明设计选择与需求满足之间的关系（来源：Tables 5-7）。

#### 6.2.1 Input Sources

URL-only methods 共 16 个，privacy 最强，S3 有 69% High；但 F2、F3、S1、S2 的 Low 大约在 62-88% 范围内。只用 URL + External Metadata 的方法共 4 个，S1、S2、S3 全部 100% Low。使用 URL + Webpage Content 的方法共 15 个，在 F2/F3/S1/S2 上较 URL-only 更好，但 S3 有 67% Low。使用 URL + Webpage Content + Metadata 的方法共 20 个，F3 有 35% High，S1 有 30% High，但 S3 有 90% Low（来源：Table 5；正文，Section 6.2.1）。

#### 6.2.2 Deployment Modes (Client-side vs. Server-side)

Client-side systems 共 23 个，在用户设备上检测；Server-side systems 共 32 个，会把 features 或 content 发到远程服务器。Client-side 在 S3 privacy 上明显更好，61% High；server-side 只有 12% High。Server-side 在 F2、F3、S1、S2 上相对更强，但代价是 privacy 更差，S3 有 88% Low（来源：Table 6；正文，Section 6.2.2）。

#### 6.2.3 Detection Modes (Real-time vs. Non-real-time)

作者把 end-to-end detection latency（含 feature collection）低于 1 秒的方法定义为 real-time。Real-time methods 共 24 个，S3 有 54% High；Non-real-time methods 共 31 个，S3 只有 16% High。Non-real-time 在 F2、F3、S1、S2 上更强，例如 F3 有 26% High、32% Medium、42% Low，S2 有 13% High、39% Medium、48% Low；但 real-time 更偏向 privacy（来源：Table 7；正文，Section 6.2.3）。

### 6.3 Other Evaluation Dimensions

作者进一步按 reported accuracy、publication year、citation count 分析 requirement satisfaction，以检验高 accuracy、高引用或新年份是否意味着更好部署质量（来源：Tables 8-10）。

#### 6.3.1 Reported Accuracy

Table 8 显示，90-100% reported accuracy 的方法在 S1 上仍常为 Low：99-100% 组 S1 为 8% High、25% Medium、67% Low；95-98% 组 S1 为 0% High、31% Medium、69% Low。S2 在高 accuracy 组也多为 Low/Medium，High 不超过 8%。80-90% accuracy 组只有 3 篇，但 S1/S2 均为 33% High、67% Medium，且 F3 为 33% High、33% Medium、33% Low，说明处理 drift、active attacks 或更困难场景的方法可能牺牲 benchmark accuracy（来源：Table 8；正文，Section 6.3.1）。

#### 6.3.2 Publication Year

Table 9 显示，F1 始终没有 High；F2 和 S3 长期偏 Low。F4 有明显改善，2025 年是首个多数方法完全满足 F4 的年份，2025 组 F4 为 83% High、17% Medium。S2 的 High 主要集中在 2022、2024、2025，分别为 29%、14%、17%；S1 在 2023 后有所恢复，2023/2024/2025 分别有 29%、21%、33% High（来源：Table 9；正文，Section 6.3.2）。

#### 6.3.3 Citation Count

Citation count 不能稳定预测 PHILTER 满足度。>200 citations 的 9 篇论文在 S3 上较强，56% High，但 F1 仍 100% Medium，F2 为 33% Medium、67% Low；>100 citations 的论文在 S2 上没有 High。相反，<100 citations 的若干组在 S2 或 F4 上出现更高 High 比例。作者结论是 citation count 与 deployment-relevant requirement satisfaction 没有一致正相关（来源：Table 10；正文，Section 6.3.3）。

### 6.4 Statistical Significance Analysis

作者对 detection strategies、deployment modes、detection modes 等维度做 chi-square tests。结果显示多个指标差异显著（p < 0.05）：按 strategy 看，F2、F3、S1、S2 显著；按 deployment mode 看，S2、S3 显著；按 detection mode 看，F4、S3 显著。特别地，client-side systems 比 server-side systems 有显著更强 privacy preservation，S3 的 p = 0.0005。其他未显著的指标说明许多缺口跨方法类别普遍存在（来源：正文，Section 6.4）。

### 6.5 Key Findings

作者总结七个关键发现：第一，55 个方法都未在 F1 达到 High，84% Medium、16% Low；第二，F2 中 75% Low，说明多数方法缺少 low-reputation domains 和 legitimate brand elements benign pages；第三，F3 中 53% Low，缺少 decision-level explanation；第四，S1 中 49% Low，缺少 adaptive mechanisms 和 temporally split evaluation；第五，S2 中 55% Low、36% Medium，active attack evaluation 不充分；第六，S3 中 67% Low，因为传输 full URLs、content 或 screenshots 等敏感数据；第七，不同策略有 complementary strengths，但现有方法很少整合到能同时满足全部要求的系统（来源：正文，Section 6.5；Table 4）。

## 7 Recommendations

作者提出七条建议。第一，构建 community-maintained、tactic-annotated phishing benchmarks，并报告 per-tactic performance，因为 55 篇研究中没有一篇报告 per-tactic results（来源：正文，Section 7）。第二，改进 benign-page generalization，在 benign benchmarks 中受控加入 legitimate brand elements 和 low-reputation regional sites（来源：Table 1；Section 7）。

第三，增强 interpretability，发展 suspicious-element highlighting、visual overlays、model-agnostic XAI 等跨方法解释框架。第四，加强 drift adaptation，用 time-aware evaluation protocols（历史数据训练、未来样本测试）以及 incremental learning、self-supervised adaptation、stable feature design。第五，加强 active attacks robustness，对 obfuscated HTML、delayed content、redirects、manipulated visuals、crafted adversarial examples 做系统测试（来源：正文，Section 7）。

第六，整合 privacy-preserving designs，如 lightweight client-side detection、federated learning、anonymized feature sharing。第七，整合 complementary strengths，例如 server-side identity module 用于发现 emerging brand impersonations 并刷新 client-side similarity-based detectors 的 reference sets，从而结合 identity-based 的 drift adaptation 和 similarity-based/client-side 的 privacy preservation（来源：正文，Section 7）。

## 8 Discussion

Limitations 方面，作者承认评估受 academic papers 报告完整性和清晰度限制，并假设 peer-reviewed reputable venues 的报告准确。由于 paper assessment 天然带主观性，作者用 structured codebook、LLM-assisted preliminary assessment、independent expert review 和 disagreement discussion 来降低偏差与 LLM hallucinations 风险（来源：正文，Section 8）。

Future Work 方面，作者建议构建 tactic-annotated phishing datasets，枚举 homographs、redirection、cloaking、QR-phishing 等常见策略并采样代表样本；benign-page benchmarks 可从 Tranco 等公开资源按 reputation levels 采样并爬取真实 benign samples。未来还可加入 human-study-based interpretability evaluation、temporally split data/live feeds 评估 S1、adversarial attacks/manipulations 评估 S2、数据是否离开设备评估 S3。PHILTER 的 codebook 也可扩展到 computational cost，如 cost、latency、resource usage（来源：正文，Section 8）。

## 9 Conclusion

论文结论是，benchmark accuracy 会掩盖 phishing website detection 的 deployment-critical weaknesses。PHILTER 对 55 个 academic approaches 的评估显示，没有任何方法同时满足所有 functionality 和 security requirements，且 robustness 提升常常以 reduced accuracy 为代价。核心开放问题是：如何构建既保持高 accuracy、又同时满足 tactic diversity、benign generalization、interpretability、evaluation transparency、concept drift adaptation、active-attack resistance 和 privacy preservation 的 phishing detection systems（来源：正文，Section 9；Table 3；Table 4）。

## Ethical Considerations

该研究只分析公开、peer-reviewed academic papers，不包含 live phishing content、proprietary datasets 或 user-generated data，也没有收集、存储或交互 active phishing/benign websites。潜在风险包括误标 prior work 或让攻击者了解某类方法弱点；作者通过公开 codebook、evidence-grounded labels、expert validation、aggregate reporting，并避免公开可直接滥用的 raw data 或 tactic-specific exploit recipes 来缓解风险（来源：正文，Ethical Considerations）。

## Open Science

作者公开支持论文主要贡献的 artifacts，地址为 `https://doi.org/10.5281/zenodo.18199829`。仓库包含 PHILTER codebook、LLM-assisted preliminary assessment pipeline implementation、55 篇论文的 LLM-generated preliminary assessments 和 expert-validated final assessments，以及复现所有 tables 和 aggregate statistics 的 analysis scripts（来源：正文，Open Science）。