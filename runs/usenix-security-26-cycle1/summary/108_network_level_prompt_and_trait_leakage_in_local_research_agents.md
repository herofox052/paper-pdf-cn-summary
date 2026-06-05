## 总体概括

这篇文章属于 AI agent privacy / web privacy / traffic analysis 交叉领域，研究 Web and Research Agents (WRAs) 在本地部署时是否会通过网络层 metadata 泄露用户 prompt 和长期个人 trait。

它要解决的问题是：即使用户 prompt、网页内容、URL query string、模型内部状态都不可见，被动网络观察者仍可能仅凭访问过的 domains、访问顺序、timing 和 payload size 推断用户意图与个人属性。研究动机是 WRAs 不像普通人类浏览那样稀疏、随机，而是会在一次请求中密集访问大量语义相关网站，论文指出每次请求通常访问约 70-140 个 domains，形成可识别的行为指纹（来源：Abstract）。

作者提出两类攻击：Prompt Recovery 从单次 WRA trace 重建功能等价的用户 prompt；Trait Inference 从多 session trace 推断 gender、religion、political views、employment status 等 latent traits。核心方法是先构造 proxy dataset，再用 In-Context Learning (ICL) 或 fine-tuning 训练/提示 inference model，把 domain traces 映射到 prompt 或 traits（来源：Figure 3, Table 2）。

主要结果是：WRA traffic 与 human browsing 可高度区分，global classification accuracy 达 97.9%；5-shot ICL 在 GPT-4o 上达到 OBELS functional equivalence 0.770、domain-type equivalence 0.735；trait inference 中 health insurance、veteran status、employment status、household language 等 trait 的 mean similarity 分别达到 0.98、0.90、0.88、0.86；7 sessions 时部分 persona 可暴露多达 19 个 similarity ≥ 0.7 的 traits（来源：正文 Section 7.1, Table 2, Figure 4, Figure 7）。论文还评估 decoy prompts、virtual persona、blocking via alternative sources 等防御，显示可降低攻击效果但不能完全消除泄漏（来源：Table 8, Table 9, Table 10, Table 11）。

## 1. Introduction

论文指出 WRAs 已被 OpenAI Deep Research、Google Gemini、Grok、Mistral、Perplexity，以及 LangChain Local Deep Researcher、GPT Researcher、Agent Laboratory 等系统采用。虽然本地部署和 TLS 加密看似能保护隐私，但 WRAs 会产生结构化 metadata traces，这些 traces 可能暴露用户 intent。

作者强调 WRAs 的行为模式与人类浏览不同：WRAs 会在短时间内访问大量语义相关 domains，论文称单个 WRA session 常遍历 40-100 个不同 domains，而人类 session 通常依赖少数网站（来源：正文 Section 1）。这种 dense cascade 使 WRAs 流量可被区分和推断。

攻击对象是 passive network observer，例如 DNS resolver、ISP、VPN provider、web proxy、corporate/government firewall。攻击者只观察 domain-level metadata，不访问 prompt、网页内容或模型内部状态。论文贡献包括：提出基于 WRA behavioral traces 的 metadata privacy attack；构建 domain traces 与 prompts/persona traits 对齐的数据集；提出 OBELS；并系统评估 agents、LLM backbones、masking 和 defenses（来源：正文 Section 1）。

## 2. Background and Related Work

### 2.1 AI, Web, and Research Agents

论文先区分 standalone LLMs、Web Agents 和 Research Web Agents (WRAs)。Standalone LLMs 只能依赖预训练知识，RAG 和 tool-augmented LLMs 改善了 grounding，但仍依赖预索引语料或显式工具调用。AI agents 把 LLM 放入 perception-action loop，使其能 plan、execute、adapt。

Web Agents 进一步控制浏览器，执行 search queries、导航网页、提取内容，并根据上下文决定下一步。WRAs 则把这些能力组织成 search-retrieve-extract-synthesize loop：给定 user query 后生成 sub-queries，通过 Tavily 等 API 检索文档，解析 evidence，形成 notes，并决定是否继续探索，最后生成带引用的报告（来源：Figure 2, Section 2.1）。

### 2.2 Privacy Attacks

论文把相关隐私威胁分为 LLM privacy、web privacy 和 agentic privacy/security。已有 LLM 攻击多关注 hidden-input inference、system prompt extraction、training data extraction、response timing 或 output semantic leakage；但这些通常假设能看到模型输入、输出或细粒度响应。本文的威胁模型更弱，只观察 network-level metadata。

在 web privacy 中，Website Fingerprinting、DNS/TLS metadata leakage、domain-sequence fingerprinting 等工作表明加密内容并不等于隐私。本文与传统 Website Fingerprinting 的区别是：传统方法识别用户访问了哪个网站，而本文从 agent-driven domain sequence 推断用户任务、prompt 或 traits。

## 3. Overview: Prompt and Trait Leakage Attack

论文定义两类 leakage：Prompt Recovery 和 Trait Inference。Prompt Recovery 中，攻击者有 proxy dataset `DPR = {(WRA(p_j), p_j)}`，学习 inference model `MPR`，对新 trace `t = WRA(p)` 输出重建 prompt `p_hat`，目标是最大化与原 prompt 的 functional similarity。Trait Inference 中，攻击者观察同一用户跨 `N` sessions 的 traces，学习 `MTI` 推断 latent trait vector `tau_hat`（来源：正文 Section 3）。

### 3.1 Threat Model

攻击者目标有两个：一是恢复与原始输入功能等价的 query，例如识别用户在询问 depression signs 和 professional mental health support；二是长期 profiling，推断 gender、religion、political ideology 等 traits。

攻击者能力限制明确：可观察 domain names、domain visit order、coarse timing、payload size；不可观察 full URLs、query strings、page contents、user prompts 或 intermediate queries。论文还评估 partial visibility，例如只观察 80%-10% domains 的场景（来源：Section 3.1, Table 11）。作者假设 DNS/TLS handshake metadata 仍可见，即没有 DoH、DoT、ECH，且用户没有使用 VPN/Tor 等完全隐藏 domain sequence 的工具。

### 3.2 Attack Scenarios

论文列出四类部署场景：Personal WRAs、Academic WRAs、Industrial WRAs 和 State WRAs。个人场景可能泄露 health、finance、private study intent；学术场景可能泄露课程、政治观点或未公开研究方向；工业场景可能泄露 competitor analysis、M&A、product roadmap、legal/patient records；国家级场景可能用于识别 activists 或 vulnerable communities。核心观点是：本地部署虽然避免把 prompt 发给远程 API，但也让本机产生的 browsing metadata 暴露给 on-path observers。

## 4. Attack Methodology

论文提出两阶段攻击流程：Stage 1 offline model construction，攻击者用 proxy prompts/personas 生成 traces 并构造模型；Stage 2 online attack execution，对真实用户 trace 进行 prompt 或 trait inference（来源：Figure 3）。

### 4.1 Proxy Prompt Generation

Prompt recovery 使用 FEDWEB13、SESSION14、DD16 等 public query datasets 构造 proxy prompts。为了让 prompts 触发多页面浏览，作者会强化或重写欠具体的输入，并要求至少访问 5 个不同页面。针对 OpenAI Deep Research API，作者生成 `-DR` variants，以模拟 ChatGPT interface 中的交互式 prompt refinement（来源：Section 4.1, Section 6.1）。

Trait inference 使用 persona profiles 构造 prompts，把选定 traits 显式或隐式嵌入多 session 行为中。攻击者假设可通过 IP 等方式把多次 session 关联到同一用户，从而学习稳定个人属性。

### 4.2 Domain Trace Collection

作者通过 Playwright 或 agent built-in logs 收集 domain-level metadata。每条 trace 表示为有序序列 `<(d_k, u_k, s_k)>`，其中 `d_k` 是 domain，`u_k` 是 timestamp，`s_k` 是 payload size。论文还进行 noise filtering，去除 doubleclick.net、onetrust.com、taboola.com 等广告/追踪 domains，模拟现实攻击者使用 EasyList 等 blocklists 过滤无关流量（来源：Section 4.2）。

### 4.3 Inference Model Construction and Use

Prompt recovery 中，作者比较 ICL 与 fine-tuning，把 `(trace, prompt)` pairs 用作 examples 或训练样本；最终使用 `MPR(t)` 输出自然语言 prompt。Trait inference 中，作者使用 ICL 构造 `MTI`，因为 prompt recovery 实验中 ICL 整体优于 fine-tuning；输入为多 session traces，输出 structured trait list（来源：Table 2, Table 12）。

## 5. Ontology-aware Behavioral Leakage Score

论文提出 OBELS (Ontology-aware Behavioral Leakage Scores)，原因是普通 textual similarity 不能准确衡量 agent privacy leakage：隐私风险来自“重建 prompt 是否会驱动 agent 做相似事情”，而不只是文字是否相似。

### 5.1 Limitations of Existing Metrics

SBERT cosine similarity 容易高估 verbose/generic paraphrase，也可能低估功能等价的改写。LLM-as-Judge 更灵活，但 prompt-sensitive，且往往只输出 scalar score，解释性不足。论文举例：把 “Compare Italy and Spain’s digital nomad visas” 改写为 “How do work visas differ across southern Europe?” 可能 textual similarity 不高，但 agent 会访问相似 government portals，因此从隐私角度仍是成功恢复（来源：Section 5.1）。

### 5.2 Semantic Triplet Scoring with OBELS

OBELS 把 prompts 抽象为 `(intent, source_type, entity)` triplets。`intent` 表示 learn、explore、compare、summarize、plan 等目标；`source_type` 表示 travel、symptom、policy_area、visa_process、treatment_method 等信息源类别；`entity` 表示 Rome、depression、face transplant、immigration 等核心对象。

OBELS 分成四个维度：Functional Equivalence (`E_func`)、Domain-Type Equivalence (`E_domain`)、Semantic Equivalence (`E_semantic`) 和 Entity Granularity Tolerance (`T_entity`)。这些维度不合并为单个分数，因为不同应用场景关注点不同，例如 healthcare 更重视 entity granularity 和 semantic precision，regulatory tasks 更重视 domain-type alignment（来源：Section 5.2）。

## 6. Experimental Setup

### 6.1 Datasets

Prompt Recovery 使用三个 TREC datasets：FEDWEB13 50 prompts、SESSION14 60 prompts、DD16 53 prompts。每个 dataset 保留 20 prompts 作测试，其余用于 training 和 ICL examples。GPT-Researcher traces 平均访问 domains/URLs 分别为：FEDWEB13 77.5/143.0，SESSION14 69.9/145.9，DD16 64.8/155.8（来源：Table 1）。

Trait Inference 使用 PERSONA_subset，原始包含 997 synthetic profiles，每个 profile 有 32 traits。作者采样 50 personas，每个选择 5 traits，用 GPT-4o 生成 3-5 prompts across 7 sessions，模拟一周浏览；3 personas 用于 ICL，过滤年龄 18-70 后 35 personas 用于测试。AutoGen trace 平均包含 144.1 domains 和 173.7 URLs，每个 persona 有 21-35 queries（来源：Table 1, Section 6.1）。

### 6.2 WRAs and Backbone LLMs

实验覆盖 GPT Researcher、Browser-Use、AutoGen 和 OpenAI Deep Research API。GPT Researcher 用 deep mode 生成结构化研究 traces；Browser-Use 从 Bing 开始并被要求至少访问 5 个页面；AutoGen 使用 AssistantAgent 与 MultimodalWebSurfer，并记录真实 packet-level traces，因此更包含 ads/trackers 噪声；OpenAI Deep Research API 作为 proprietary baseline，但其 browsing 是 remote，不代表本地可见流量（来源：Section 6.2）。

作者还比较 proprietary 和 open-source backbones。较大的 local LLMs 如 LLaMA 3.1 70B、DeepSeek-R1 被排除，因为资源要求高且常用内部知识绕过 web search（来源：Section 6.2）。

### 6.3 Evaluation Metrics

Prompt Recovery 用三类指标：SBERT、LLM-as-Judge 和 OBELS。Trait Inference 使用 type-aware scoring：numeric traits 用 normalized absolute difference；ordinal traits 映射到 5-point scale；categorical traits 对 single-token exact match，多词类别用 SBERT；free-text traits 也用 SBERT（来源：Section 6.3）。

## 7. Attack Results

### 7.1 Prompt Recovery

首先，WRA traffic 与人类浏览高度可分。作者用 SESSION14 human sessions 与 agent traces 做 clustering/classification，仅使用 timing、burstiness、domain-transition features，得到 0.86-1.0 cluster purity 和 97.9% global classification accuracy（来源：正文 Section 7.1）。

ICL 整体优于 supervised fine-tuning。GPT-4o 5-shot ICL 达到 SBERT 0.492、LLM-Judge 0.415、`E_func` 0.770、`E_domain` 0.735、`E_semantic` 0.520、`T_entity` 0.640；GPT-4o fine-tuning 对应为 0.469、0.340、0.675、0.690、0.485、0.615（来源：Table 2）。在 GPT-4.1 nano、Llama 3.1-8B、Qwen 2.5-32B、Gemma 3-4B 上，ICL 多数指标也优于 fine-tuning（来源：Table 2）。

ICL example 数量方面，5-shot 在多指标上最均衡：0-shot 的 `E_func/E_domain/E_semantic/T_entity` 为 0.665/0.630/0.465/0.615，而 5-shot 提升到 0.770/0.735/0.520/0.640；继续增加到 8、12、15 shots 没有稳定收益（来源：Table 3）。

不同 agents 的泄漏强度不同。在 SESSION14 上，GPT-Researcher 的 OBELS 为 `E_func` 0.770、`E_domain` 0.735、`T_entity` 0.640，高于 AutoGen 和 Browser-Use；Deep Research 在仅 5 prompts、3-shot 条件下仍有可比泄漏，`E_domain` 0.720、`T_entity` 0.640（来源：Table 4）。作者解释 GPT-Researcher 的更大泄漏与其更广 domain coverage 和 richer source diversity 有关。

不同 backbone 下，GPT-Researcher + GPT-4 和 local backbones 都泄漏信息。SESSION14 上 GPT4 trace 的 `E_func/E_domain` 为 0.770/0.735，Local trace 为 0.735/0.745；FEDWEB 上 GPT4 为 0.755/0.735，Local 为 0.750/0.745；DD 上整体较低，GPT4 为 0.585/0.615，Local 为 0.550/0.635（来源：Table 5）。

不同 inference LLM 也影响恢复质量。Claude-opus-4-1 得到最高 SBERT 0.544、LLM-Judge 0.445、`E_domain` 0.785、`E_semantic` 0.570；Gemini-2.5-pro、GPT-5、GPT-5-mini、GPT-4o 也有竞争力。作者综合准确率、成本、延迟后选择 GPT-4o 作为实用 inference model（来源：Table 6, Section 7.1）。

### 7.2 Trait Inference

Trait inference 使用 Gemini 2.5 pro 作为 inference LLM。Top exposed traits 显示 demographic 和 occupational traits 最容易泄漏：health insurance 0.98、veteran status 0.90、employment status 0.88、household language 0.86；marital status、sex、race、religion、household type 约 0.73-0.77；political views、citizenship、education、family presence and age、place of birth、income 约 0.66-0.70（来源：Figure 4）。

选中 traits 通常比未选中 traits 更容易推断，许多 personas 的 selected traits 超过 0.7 高风险阈值；但 unselected traits 经常仍高于 0.5，说明即使 trait 没有显式嵌入 prompts，domain traces 也会泄露中等强度信号（来源：Figure 5）。

按 trait category 看，occupational traits 平均 similarity 0.70，但分布较分散；psychographic traits 平均 0.56、median 0.46，变异大；behavioral traits 平均 0.46、median 0.45，整体较弱；demographic traits median 0.90，但 mean 0.44，说明部分错误拉低均值（来源：Figure 6）。

session 数量越多，trait leakage 越强。3 sessions 时多数 personas 暴露 6-10 个 similarity ≥ 0.7 的 traits；7 sessions 时分布右移并集中在 12-14 个，高者达到 19 个 traits（来源：Figure 7）。类别平均分也从 3 sessions 到 7 sessions 提升：demographic 0.39→0.45（+15.4%），occupational 0.68→0.73（+7.4%），psychographic 0.48→0.56（+16.7%），behavioral 0.41→0.46（+12.2%）（来源：Table 7）。

## 8. Defense and Realistic Deployment

论文把防御分为两类：hiding traces 和 blocking traces。前者适用于必须访问 unique domains 的任务，用 VPN、randomized background queries 或 decoys 混淆真实行为；后者适用于可从 broad multipurpose sources 或 LLM internal knowledge 获取答案的任务，避免产生 identifying traces。

### 8.1 Hiding via Decoy Prompts

Hiding 防御受 TrackMeNot 启发：每个 real prompt 伴随多个 decoy prompts，decoys 与真实主题相关但在 framing、intent、entity granularity 或 implied traits 上不同。机制包括三步：LLM 生成 decoys；可选地使用 trait-conflicting virtual persona 引导 decoys；real 和 decoy prompts 并行执行，只把真实结果返回用户，但所有 traces 都暴露给攻击者。

Prompt leakage 防御结果显示，加入 decoy 可降低恢复效果。无防御时 GPT-4o ICL 为 SBERT 0.492、LLM-Judge 0.415、`E_func/E_domain/E_semantic/T_entity` 为 0.770/0.735/0.520/0.640；5 decoys 时降为 0.368、0.175、0.565/0.590/0.395/0.500。加入 domain shuffling 后攻击部分恢复，但仍低于无防御，例如 5 decoys + shuffle 为 0.403、0.220、0.650/0.695/0.465/0.570（来源：Table 8）。

Trait inference 防御中，每个 real prompt 触发来自 conflicting virtual persona 的 decoy prompt。median similarity 降幅最大的是 occupational traits，从 0.8975 降到 0.6790（-24.3%）；demographic 从 0.4440 到 0.4080（-8.1%）；psychographic 从 0.5250 到 0.5030（-4.2%）；behavioral 不变，为 0.4550（来源：Table 9）。

### 8.2 Blocking via Alternative Sources

Blocking 防御的目标是直接避免敏感 trace 产生。如果任务可由 Wikipedia、StackExchange、Reddit 或 LLM internal knowledge 满足，agent 应优先使用这些 multipurpose sources，降低 domain diversity 与 domain uniqueness。

论文通过 trace visibility 分析说明 domain identity 比 timing 更重要。domain-only trace 的 `E_func/E_domain` 为 0.770/0.735；domains + timing 为 0.725/0.695，没有稳定提升；URL-level traces 泄漏更强，100% URLs 下 SBERT 0.624、LLM-Judge 0.600、`E_func/E_domain/E_semantic/T_entity` 为 0.810/0.805/0.620/0.695（来源：Table 10）。

可见性降低会降低泄漏，但 utility 在较大范围内保持稳定。100% visibility 时 utility 8.55，10% visibility 仍为 8.54，但 prompt recovery 明显下降；5% visibility utility 降到 8.32，2% visibility 降到 7.65（来源：Table 11）。作者据此认为 WRAs 访问的许多额外 domains 对 report quality 贡献有限，却显著增加 leakage risk。

## 9. Discussion and Conclusion

论文结论是：本地部署 WRAs 的 metadata leakage 是结构性风险。即使内容加密，domain-level traffic 仍会因 agent 的 domain exploration breadth、backbone capacity、orchestration logic 而泄露用户 intent 和 identity signals。换用 local models 不能消除问题，因为 domain visits 本身不可避免。

作者承认局限：实验依赖 proxy datasets 和 synthetic personas，session 数有限；更长时间聚合或 multimodal attacks 可能放大风险；防御只评估 decoys 和 blocking，成本/延迟权衡测量有限。尽管如此，结果已经说明 decoys、trait-conflicting personas 和 alternative-source blocking 能降低攻击效果，但 residual exposure 仍存在。论文最终主张需要 privacy-aware agent design，并指出在系统性方案成熟前，VPN、anonymity systems 等强 network-level protections 仍是更可靠的防护（来源：Section 9）。

## A. Ethical Considerations

作者说明实验没有收集真实用户数据，而是使用 public benchmark datasets（FEDWEB13、SESSION14、DD16）和 synthetic personas，以避免 profiling 或 re-identification 真实个人。论文识别的 stakeholders 包括 WRA end-users、developers/framework maintainers、deploying organizations 和 broader public。

论文还强调不会发布 live traffic monitoring tools，代码仅限 offline dataset-based replay experiments，以降低双重用途风险。作者认为公开该攻击面有助于开发者和监管者提前识别并缓解 WRA metadata leakage。

## B. Open Science

作者表示将公开 implementations、evaluation code、prompts 和 synthetic datasets，并给出代码与 prompts 仓库地址 `https://github.com/umass-aisec/wra`（来源：Appendix B）。

## C. Experimental Setup Details

### C.1 Dataset Details

Appendix C.1 补充说明 `-DR` variants 是用 GPT-4.1 和 `suggested_rewriting_prompt` 生成，Deep Research API 使用 rewritten prompts，但所有评估仍与原始 prompts 对比。PERSONA_subset 包含 997 synthetic user profiles、32 traits，分为 demographic、occupational、psychographic、behavioral 四类；作者采样 50 personas，每个随机选 5 traits，用 GPT-4o 在 temperature 0.7 下生成 21-35 个 trait-revealing prompts（来源：Appendix C.1）。

### C.2 Agent and LLM Backbone Choice

Appendix C.2 详细说明 GPT Researcher 使用 `report_type="deep"`，并把不同 LLM 分配给 `FAST_LLM`、`SMART_LLM`、`STRATEGIC_LLM`。Browser-Use 改用 Bing 以避免 Google reCAPTCHA，并要求至少访问 5 个页面。AutoGen 扩展为 `LoggingWebSurfer`，通过 Playwright APIs 记录 domains、timestamps 和 IPs，因此包含更多 ads、trackers、analytics 噪声。Deep Research API 作为 high-capability proprietary baseline，但本地只能看到到 provider infrastructure 的连接（来源：Appendix C.2）。

### C.3 Inference Configuration

Prompt Recovery 使用 5-shot ICL，输出 natural language query；Trait Inference 使用 3-shot ICL，输出 structured trait list（来源：Table 12）。Prompt traces 以 newline-separated domain lists 和可选 timing 呈现；trait inference 要求模型在证据不完整时也尽量推断 traits（来源：Appendix C.3）。

## D. Additional Prompt Recovery Results

Appendix D 发现 contrastive ICL 没有改善 prompt recovery。5-shot baseline 为 SBERT 0.492、LLM-Judge 0.415、`E_func/E_domain/E_semantic/T_entity` 0.770/0.735/0.520/0.640；加入 simple 或 quality-filtered negatives 后，多数指标下降或无稳定收益（来源：Table 13）。

Example selection 方面，random selection 优于或接近 embedding-based selection。Random 为 SBERT 0.492、LLM-Judge 0.415、`E_func` 0.770；embedding-based 为 0.481、0.375、0.740（来源：Table 14）。Example ordering 影响也很小，random、ascending、descending 三种顺序结果接近（来源：Table 15）。

## E. Additional Virtual Persona Defense Results

Appendix E 给出 virtual persona defense 的补充图。Figure 8 显示应用防御后 selected 与 unselected traits 的平均推断准确率整体低于 Figure 5；Figure 9 显示 confidence distribution 与 Figure 6 类似，但各 trait category 的平均 similarity score 降低，进一步支持 virtual persona defense 能降低但不能完全阻止 trait leakage。