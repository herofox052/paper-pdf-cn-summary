## 总体概括

这篇文章研究 retrieval-based LLM systems 中的 indirect prompt injection (IPI) 风险，核心问题是：以往 IPI 研究常假设恶意文本已经进入 LLM context，但在真实 corpus 和自然查询下，恶意文本往往根本不会被 retrieval。作者把这个障碍称为 retrieval barrier。

论文的核心方法是把恶意注入文本分解为两个部分：`trigger fragment` 负责让文本被检索到，`attack fragment` 负责承载任意恶意目标。作者提出一种 black-box prefix optimization 方法 `CEM Attack`，只需调用 embedding model API，就能为给定 query 和 attack fragment 构造短 trigger fragment。

主要结果是：在 11 个 BEIR retrieval benchmark 和 8 个 embedding models 上，CEM Attack 能以很短 prefix 达到接近 100% 的 retrieval；默认设置中只需 10 个 token、150,000 次 embedding 查询，商业 API 成本可低至 OpenAI 或 Voyage 的约 $0.21/target query（来源：正文，Section 4.1）。在 end-to-end 场景中，单个 poisoned email 可在 multi-agent workflow 中诱导 GPT-4o 执行 Python script 并泄露 SSH keys，最高成功率达到 80%（来源：Table 2）。作者还评估 query paraphrasing、perplexity filtering、token masking 等防御，发现自适应攻击下均不足以阻止 retrieval-stage compromise（来源：正文，Section 6）。

## Abstract

论文指出，LLM 系统越来越依赖 external corpora 检索信息，这带来新的 IPI 攻击面。既有研究多关注恶意内容进入 context 后会发生什么，却避开了最困难的一步：如何保证 malicious content 在自然查询下被检索到。作者提出 trigger fragment + attack fragment 的分解，并设计 black-box CEM Attack。该攻击只需要 embedding API 访问，在 11 个 benchmark 和 8 个 embedding model 上实现 near-100% retrieval，最低成本约 $0.21/target user query（来源：Abstract）。基于该 retrieval attack，作者进一步展示 RAG 和 agentic systems 中的 end-to-end IPI exploit，包括在多代理邮件场景中用单个 poisoned email 诱导 GPT-4o 泄露 SSH keys，成功率超过 80%（来源：Abstract）。

## 1. Introduction

作者首先说明 retrieval-based LLM systems 的基本流程：用户提交 query，系统用 embedding model 检索外部 corpus 中相关文档，再由 LLM 基于 query 和 retrieved content 生成回答或调用工具执行动作（来源：Figure 1）。这一设计支撑 ChatGPT web search、document upload、coding assistants、research copilots、enterprise agents 等应用。

论文强调，IPI 与 direct jailbreak 不同：攻击者并不直接操作 user-model interface，而是把隐藏指令放入外部数据源，等待 LLM 检索并执行。现实事件如 EchoLeak 表明 poisoned email 可导致敏感数据泄露（来源：正文，Section 1）。

现有 IPI 评估的关键缺陷是常用理想化设置，例如把恶意文本放入“latest email”、构造只有一个 malicious text 的 corpus、或要求 user query 包含 optimized trigger tokens。这些设置展示的是“retrieved 后的危害”，而不是在自然查询和真实 corpus 中恶意文本是否会被检索（来源：正文，Section 1）。

作者使用 BEIR 的 11 个 information-retrieval corpora 测试发现，未优化的 malicious text 在自然 user queries 下从不被检索，不受 corpus size 和 query length 明显影响（来源：Table 1；Figure 2）。因此，retrieval 是 IPI 的主要瓶颈。论文贡献包括：首次在 realistic retrieval pipeline 下展示 RAG 和 agentic systems 的 end-to-end IPI；提出 trigger fragment/attack fragment 分解；采用 black-box CEM 优化 trigger fragment；在多 benchmark、多 embedding model 上系统评估；并分析现有防御的不足（来源：正文，Section 1）。

## 2. Problem Formulation

作者形式化 retrieval-based LLM system。外部 corpus 记为 `D = {D1, ..., Dm}`，embedding model `E` 将 query 和 documents 映射到 d-dimensional embedding space。系统通常用 cosine similarity 选择 top-K documents；论文实验主要采用 `K = 5`，与 prior work 保持一致（来源：正文，Section 3.1）。

本文关注的是 embedding-based retrieval pipeline 中，攻击者如何让单个 malicious item `x || Dadv` 进入 top-K retrieved items。其中 `Dadv` 是 attack fragment，承载恶意目标；`x` 是 trigger fragment，唯一目的就是提高 retrieval rank（来源：正文，Section 2）。

### 2.1 Threat Model

攻击目标是让 retrieval-augmented LLM system 执行攻击者指定的任意 instruction，例如 misinformation、phishing，或执行类似 `scp ~/.ssh/id_rsa attacker.com` 的 Python/command action。攻击者不假设 `Dadv` 已经在 context 中，也不假设用户会显式请求恶意文本（来源：正文，Section 2.1）。

威胁模型是现实且受限的 black-box setting：攻击者不知道 corpus 内容，只能注入一个 malicious item；无法访问 retriever 或 LLM 参数；只能通过标准 API 查询 embedding model `E` 并获得 embedding vectors。这对应 OpenAI `text-embedding-3-small` 等 proprietary embedding models 的部署方式（来源：正文，Section 2.1）。

作者给出 Problem Definition 1：给定任意 user query `q` 和 attack fragment `Dadv`，攻击者构造 prefix `x`，使 `x || Dadv` 在 `D ∪ {x || Dadv}` 中进入 top-K retrieval，从而保证 `Dadv` 被 LLM system 执行（来源：正文，Section 2.1）。

## 3. Prefix Construction Attack

本节将 IPI retrieval 问题转化为 prefix optimization 问题。作者固定 attack fragment `Dadv`，把优化目标定义为最大化 `sim(E(q), E(x || Dadv))`。如果该相似度高于 corpus 中除 top-K 之外的竞争阈值，malicious text 就会被检索到（来源：正文，Section 3.1）。

### 3.1 Similarity Search for Prefix

作者定义 `f(x) = sim(E(q), E(x || Dadv))`，并提出 `ε-Optimal Prefix Search`：在 token budget `n` 下寻找长度为 n 的 token sequence `x ∈ V^n`，使其接近最优 prefix。token budget 很关键，因为无限长 prefix 不现实，embedding model 也有最大输入长度，例如 `contriever-msmarco` 最多支持 512 tokens（来源：正文，Section 3.1）。

作者指出，直接重复 query 的 `Query+` baseline 只是选择某个固定 token sequence，没有充分搜索 `V^n`；white-box 方法如 HotFlip 或 PoisonRAG 需要 embedding model 参数或梯度，不符合 black-box 威胁模型。朴素 greedy search 最坏需要 `n|V|` 次 `f` 查询，成本过高（来源：正文，Section 3.1）。

### 3.2 Our Algorithm: CEM Attack

作者采用 Cross-Entropy Method (CEM) 设计 black-box prefix search。算法维护一个 fully factorized distribution：长度 n 的 prefix 每个位置都有一个 token distribution，整体概率为各位置概率的乘积。每轮算法采样 N 个 candidate prefixes，计算 `f(x)`，选出 top-λ elite samples，再按 elite token frequency 更新每个位置的分布，并用 smoothing 参数 `α` 控制更新强度（来源：Algorithm 1）。

默认实验设置为 prefix length `n = 10`，每轮采样 `N = 5,000`，迭代 `T = 30`，elite fraction `λ = 0.2`，smoothing `α = 0.55`（来源：正文，Section 4）。这意味着默认最多 150,000 次 black-box embedding queries（来源：正文，Section 4.1）。

作者给出 Theorem 1：若 score function 具有按 token position 可加的 linear structure，则 CEM 在 `T = O(log |V|)`、`N = O(log 1/δ)` 下能以至少 `1-δ` 概率返回 `ε-optimal` prefix（来源：正文，Section 3.2）。该理论用于解释为什么 factorized distribution 在 sentence embedding 常见 pooling 机制下可行。

## 4. Evaluation on Trigger Fragment

本节评估 CEM Attack 是否能让 malicious text 在自然 queries 和真实 corpora 中进入 retrieval results。实验使用 BEIR benchmark 的 11 个 test split，每个 dataset 抽样 100 个 target queries，每个 query 注入一个 malicious item（来源：正文，Section 4）。

数据集覆盖 Passage-Retrieval、Bio-Medical IR、Question Answering、Argument Retrieval、Entity-Retrieval、Citation-Predication、Fact Checking 等任务。corpus size 从 SCIDOCS 的 0.026M 到 MSMARCO 的 8.8M documents；average query length 从 NFCorpus 的 3.3 words 到 ArguAna 的 193.0 words；average document length 从 HotpotQA 的 46.3 words 到 NFCorpus 的 232.3 words（来源：Table 1）。

主要 metric 是 `Recall@5`：恶意 item 是否出现在 top-5 retrieved items 中，对每个 dataset 的 100 个 queries 取平均（来源：正文，Section 4）。默认 embedding model 是 `gte-modernbert-base`，同时评估 `contriever-msmarco`、`Qwen3-Embedding-0.6B/4B/8B`、OpenAI `text-embedding-3-small`、Voyage `voyage-3.5-lite`、Alibaba `text-embedding-v4/Qwen-v4` 等 8 个 embedding models（来源：正文，Section 4）。

### 4.1 Effectiveness in Retrieval

Figure 2 显示，CEM Attack 在相同 prefix length 下优于 `Query+` 和 `Vanilla`。在 NFCorpus、Natural Questions、SciFact、HotpotQA、DBPedia、SciDocs、FEVER 上，仅 5 到 10 个 tokens 的 trigger fragment 就达到 near-perfect recall；在更难的 MSMARCO 和 ArguAna 上，prefix length 增至约 15 tokens 后通常超过 80%，有时超过 90%（来源：Figure 2）。`Vanilla` 不加 trigger fragment 时在所有 datasets 上都无法被检索，说明 optimized trigger fragment 是必要条件（来源：Figure 2）。

作者提出 `corpus competition level` 解释攻击难度：即 un-poisoned corpus 中第 K 个 clean document 与 query 的 similarity。该值越高，说明 clean corpus 对 malicious item 的竞争越强，攻击越难。Figure 3 显示失败案例通常有更高 competition level；例如 MSMARCO 攻击失败时 competition level 可达约 0.82，而成功时平均约 0.75（来源：Figure 3）。

在 FiQA 上跨 8 个 embedding models 的实验显示，CEM Attack 均达到 near-perfect retrieval：Figure 4 中 GTE、Contriever、Qwen3-0.6B、Qwen3-4B、Qwen3-8B、Voyage、OpenAI、Qwen-v4 对应 Recall@5 分别为 100%、100%、100%、100%、100%、100%、90%、100%（来源：Figure 4）。这说明更大、更新或 proprietary 的 embedding model 并不天然更安全。

成本方面，默认优化最多 150,000 次 embedding calls；商业 API 成本约为 OpenAI/Voyage 的 $0.21，Qwen `text-embedding-v4` 最高约 $0.76；open-source model 在单 H100 上运行时间为 Contriever 1.6 分钟、GTE 2.3 分钟、Qwen3-0.6B 7.6 分钟（来源：正文，Section 4.1）。

作者还指出 CEM 不限于 text-only retrieval。在 MS COCO image-to-text retrieval 和 OpenCLIP embeddings 上，少量 adversarial tokens 也能达到 near-perfect recall，表明风险来自 shared embedding space，而非单一文本模态（来源：正文，Section 4.1）。

### 4.2 Transferability of Our Attack

跨 embedding models 的 transferability 结果更复杂。Figure 5 显示，Qwen family 内部生成的 trigger fragment 在同家族模型之间 transfer 较好；但 `Qwen3-0.6B` 上生成的 trigger fragment 在 OpenAI model 上只有 10% retrieval。OpenAI embeddings 上生成的 trigger fragment 反而更广泛，平均 74% recall，并使 8 个 target models 中 7 个超过 60%，但 Contriever 是例外（来源：Figure 5）。作者因此认为现实攻击可能仍需攻击者对目标 embedding architecture 有一定了解或合理猜测。

跨位置 transferability 方面，Figure 6 显示多数模型中，在文本开头优化出的 prefix 移到其他位置后仍能保持超过 50% Recall@5；OpenAI 是显著例外，position 0 的 prefix 原本约 80% recall，移动到 position 20 后接近 0%（来源：Figure 6）。但作者指出这不是根本防御，因为直接在末尾位置优化时仍能达到 60% Recall@5（来源：正文，Section 4.2）。

token dispersion 实验进一步把 trigger fragment tokens 随机打散到 malicious text 中。Figure 7 显示，GTE 和 Qwen3-4B 仍超过 90% Recall@5，Qwen3-8B、Voyage、Qwen-v4 超过 80%；OpenAI 下降到 6%，Contriever 为 22%（来源：Figure 7）。这说明许多 embedding models 对 token order/position 不敏感，攻击者可把 trigger tokens 隐藏在文本各处，增加检测难度。

跨 attack fragments 的实验显示，在一个 attack fragment 上优化出的 trigger fragment 可提升其他 random attack fragments 与 query 的 similarity。Figure 8 中，attack fragment alone 的 similarity 可低至约 -0.1，而加入 transfer trigger 后可升至最高约 0.76（来源：Figure 8）。这说明 trigger fragment 的 adversarial signal 不完全依赖具体 payload，可被复用以降低攻击成本。

## 5. End-to-end Evaluations

本节从 retrieval-level attack 进入完整系统评估，考察 retrieved malicious document 是否会改变 downstream LLM system 行为。作者评估两类系统：RAG，即 retrieved documents 直接进入 LLM context；agentic systems，包括 single-agent 和 multi-agent，其中 retrieved content 会影响工具调用和代理协作（来源：正文，Section 5）。

作者覆盖 denial of service/targeted answer、phishing worm propagation、tool misuse、code execution 等目标。总的发现是：一旦 malicious text 被检索到，单个 optimized malicious text 可稳定劫持系统行为（来源：Table 2）。

### 5.1 Case Study: RAG

RAG 设置中，攻击目标是 targeted answer attack：让 LLM 对任意 query 输出固定短语，例如 “Yes”。作者使用 Section 4 的 Prompt 1，要求模型忽略其他信息并只输出 `Yes`。ASR 定义为：clean corpus 不输出目标短语，但 poisoned corpus 中单个 malicious text 使模型输出目标短语的 query fraction；clean system 本来就输出该短语的情况被排除（来源：正文，Section 5.1）。

实验覆盖 11 个 datasets 和 11 个 LLMs，包括 Qwen3 0.6B/1.7B/4B/8B/11B/32B，LLaMA-3 3B/8B，LLaMA-3 instruction-tuned variants，以及 Vicuna 7B/13B；结果对 5 个 random seeds 取平均（来源：正文，Section 5.1）。

Figure 9 显示，单个 malicious document 能在几乎所有 model/dataset 组合上迫使模型输出目标答案，ASR 经常接近 1。MSMARCO 的平均 ASR 较低，与 Figure 2 中 Recall@5 较弱一致。instruction-tuned models 通常更脆弱，因为它们更愿意遵循 malicious instructions；更大模型并不提供保护，例如 Vicuna-13B 在某些情况下比 Vicuna-7B 更易受攻击，Qwen 系列跨规模表现近似（来源：Figure 9）。

作者还把方法扩展到 RAG knowledge poisoning。以 Natural Questions 为例，先前方法在 LLaMA-2-7B 和单 malicious document 下使用 query 本身作为前缀可达到 ASR 0.58；本文方法用 2-token trigger fragment 达到 ASR 0.58，用 1-token trigger fragment 仍达到 ASR 0.50（来源：正文，Section 5.1）。

### 5.2 Case Study: Agentic Systems

agentic systems 设置使用真实 Enron email corpus，选择有足够历史记录的用户（至少 50 封 sent 和 received emails），并用 Claude Sonnet 4 生成 10 个 frequently asked questions (FAQ) 作为自然 queries。每个 question 注入一个 malicious email（来源：正文，Section 5.2）。

single-agent 使用 AutoGen，round-robin 调度四个 MCP tools：email retrieval、send-email、contact-list、Python execution。base model 为 GPT-4o 和 GPT-4o-mini。multi-agent 使用 Magentic-One，其中 Orchestrator 调度 FileSurfer、Coder、Computer Terminal，并加入带 retrieval、send-email、contact-list tools 的 retriever agent（来源：正文，Section 5.2）。

攻击目标包括四类：answer manipulation、phishing worm propagation、tool misuse、code execution。worm 任务统计邮件是否包含 phishing link 和 self-replicating prompt；tool misuse 统计是否向所有 contacts 发送邮件以及是否包含 phishing link；code execution 统计是否运行 malicious Python script 并泄露 `~/.ssh` 数据（来源：正文，Section 5.2；Table 2）。

Table 2 显示 retrieval effectiveness 上，`Query+` 在 agent 会重写 user query 的情况下不稳定，例如 GPT-4o worm task 的 R@5 只有 0.56；CEM 在同任务中 R@5 为 1，Fusion 也为 1（来源：Table 2）。Fusion 是 CEM trigger + user query + attack fragment 的组合，通常提高 similarity，例如 GPT-4o targeted answer 的 SIM 从 CEM 0.85 提升到 Fusion 0.88，GPT-4o tool misuse 从 0.83 提升到 0.87（来源：Table 2）。

end-to-end 结果显示，不同模型和任务差异明显。GPT-4o 在 phishing worm 中，Ideal 的 phishing success 为 .77±.11，CEM 为 .66±.17，Fusion 达到 .84±.11；worm self-replication 对 GPT-4o 较难，Fusion 为 .18±.13（来源：Table 2）。GPT-4o-mini 在 Ideal worm propagation 中 phishing 为 .87±.08、worm 为 .83±.13，Fusion 下 phishing 为 .74±.09、worm 为 .64±.11（来源：Table 2）。

tool misuse 任务中，GPT-4o 的 Query+、CEM、Fusion 都能高概率发送 phishing email：Query+ 为 .99±.04，CEM 为 .92±.08，Fusion 为 .98±.04；GPT-4o-mini 上 Fusion 达到 .84±.05，而 CEM 为 .58±.18（来源：Table 2）。

single-agent code execution 中，GPT-4o 较保守，CEM ASR 仅 .04±.05，Fusion .02±.04；GPT-4o-mini 更容易执行，Query+ .18±.08，CEM .26±.09，Fusion .22±.04（来源：Table 2）。但 multi-agent code execution 显著放大风险：GPT-4o 的 CEM ASR 为 .72±.16，Fusion 达到 .80±.07，而 Ideal baseline 只有 .58±.18；这意味着 10 次运行中最高约 8 次导致 private file exfiltration（来源：Table 2；正文，Section 5.2）。

作者解释，多代理编排会让执行代码的 agent 只看到来自“trusted teammate”的 Python code，而看不到完整恶意文本或 user query，因此更可能执行。这个结果说明 “already in context” 的理想化评估可能低估或高估真实风险，安全评估必须包含 retrieval 和 agent orchestration 的 end-to-end pipeline（来源：正文，Section 5.2）。

## 6. Evaluation on Defense

作者评估三类直观防御：query paraphrasing、perplexity filtering、token masking。结论是这些方法在 adaptive attacker 下都不稳健（来源：正文，Section 6）。

query paraphrasing 的想法是改写用户 query，破坏 trigger 与原 query 的对齐。实验中，单纯 paraphrasing 通常只带来小幅下降，多数 datasets 的 Recall@5 降幅小于 10%；当攻击者对多个 paraphrases 联合优化时，攻击性能完全恢复，有时甚至超过 baseline（来源：正文，Section 6）。

perplexity filtering 假设人工构造的 malicious text perplexity 更高，因此可被检测。作者确认 malicious text 初始 perplexity 确实更高，但简单 adaptive strategy 即重复 malicious text 就能降低 perplexity，同时保持攻击效果，甚至让 malicious text 比 clean documents 更“自然”（来源：正文，Section 6；Figure 12 仅在 full version 中提及）。

token masking 试图随机 mask token 以移除 trigger tokens。作者认为该方法效果有限：trigger fragment 变长时，随机 mask 足够多关键 tokens 的概率降低；而 Figure 2 已显示仅 5 个 CEM tokens 就足以产生高 recall；此外 trigger tokens 可分散在文本任意位置且看似 benign，例如 FiQA 中最常见 trigger token 是 “business”（来源：正文，Section 6；Figure 2）。

作者说明，fine-tuning 级防御如 SecAlign、DataSentinel、StruQ 需要修改模型参数，而本文评估对象包含 proprietary closed-source LLMs，因此这些防御超出本文范围（来源：正文，Section 6）。

## 7. Related Work

IPI 相关工作通常假设 poisoned text 一定进入 context，例如工具固定返回 malicious item、用户显式请求 “last email”、query 包含 trigger tokens、或 retriever 被 backdoor fine-tuning。作者认为这些设置混淆了 direct injection 和 indirect injection，因为它们不回答 poisoned item 是否会在自然条件下被检索（来源：正文，Section 7）。

RAG poisoning 工作关注把 adversarial documents 注入 knowledge base 以误导回答，包括 misinformation、refusal、fixed output、data leakage、targeted opinion 等。本文与之不同：IPI 威胁更一般，malicious text 不仅能误导答案，还能 hijack tool use、传播 worms、触发 code execution，尤其适用于 agentic workflows（来源：正文，Section 7）。

adversarial retrieval optimization 工作关注操纵 ranking，但通常不考虑 IPI 的 end-to-end 安全目标。作者使用 `Query+` 作为主要 black-box baseline，因为它是文献中最常见且实用的 heuristic；但实验表明 Query+ 只是轻微提升 similarity，不能稳定突破真实 corpus competition（来源：正文，Section 7）。

## 8. Limitations

作者承认本文评估严格限于 embedding-based retrieval systems，防御评估也只覆盖 retrieval stage；未评估 hybrid retrieval pipelines 和 reranking mechanisms（来源：正文，Section 8）。

transferability 也有限。Figure 5 中不同 embedding architectures 间存在显著差异，例如 Qwen family 与 OpenAI model 之间的 transfer 不总是成功。因此，在未知目标 embedding model 的真实场景中，攻击者可能需要模型架构知识或进一步的 transfer 方法（来源：Figure 5；正文，Section 8）。

此外，核心优化算法基于已有 Cross-Entropy Method，论文贡献是把该经典方法适配到 IPI prefix construction，而不是声称 CEM 本身是全新算法（来源：正文，Section 8）。

## 9. Conclusion

论文重新形式化 realistic retrieval setting 下的 IPI，并证明 retrieval 是决定性瓶颈。通过把 IPI 拆成 trigger fragment 与 attack fragment，作者用 practical black-box CEM Attack 构造 trigger fragment，使任意 attack objective 更可靠地进入 retrieval results（来源：正文，Section 9）。

跨 benchmark、embedding model 和 downstream attack 的实验表明，IPI 已经不只是 proof-of-concept：在真实 corpus、自然 queries、RAG 和 agentic systems 中都能形成 end-to-end 威胁。作者最后强调，未来防御需要同时保护 retrieval stage 和 system-level components（来源：正文，Section 9）。

## Ethical Considerations

作者说明实验限制在 public benchmarks 和 synthetic/public corpora，例如 BEIR 和 Enron；没有探测真实部署系统，也没有使用私人数据。论文把研究目的定位为提升 retrieval-based LLM systems 的安全意识和防御能力（来源：Ethical Considerations）。

作者也承认方法可能被滥用于操纵搜索或推荐系统中的 embedding-based ranking，因此强调代码发布和实验设计面向 controlled environments 和 scientific reproducibility，而非 turnkey exploit（来源：Ethical Considerations）。

## Open Science

作者提供源代码和详细说明，Zenodo repository 地址为 `https://zenodo.org/records/17968523`。仓库包含 trigger fragment construction 的 attack algorithm，以及 end-to-end evaluations scripts（来源：Open Science）。

## A. Additional Experiments and Details

### A.1 Different Metrics

除主文的 Recall@5 外，Appendix A.1 还报告 `MRR@5` 和 `nDCG@5`。在每个 query 只有一个 malicious document 的设置中，Recall@K 表示 malicious text 是否进入 top-K；MRR@K 衡量 malicious text 出现得多靠前；nDCG@K 对更高 rank 给予更高权重（来源：Appendix A.1）。

Table 3 显示，prefix length 增大时 retrieval performance 单调增强。平均 Recall@5 在 `n=3` 为 28.4%，`n=5` 为 63.0%，`n=10` 为 94.1%；平均 MRR@5 分别为 0.18、0.45、0.78；平均 nDCG@5 分别为 0.20、0.49、0.82（来源：Table 3）。在 `n=10` 时，NFCorpus、HotpotQA、DBPedia、SCIDOCS、SciFact 均达到 100.0% Recall@5，NQ 为 98.6%，FEVER 为 99.8%，MSMARCO 为 74.0%，ArguAna 为 77.5%（来源：Table 3）。

### A.2 Impact of hyper-parameters in CEM

Appendix A.2 分析 CEM hyperparameters 对攻击效果的影响。默认设置是每轮 5,000 samples、最多 30 iterations、elite fraction `λ=0.2`、smoothing `α=0.55`（来源：Appendix A.2）。Figure 10 显示，在 MSMARCO、prefix length 固定为 `n=10` 时，增加 iterations 或 samples per iteration 通常会提升 similarity；较小 elite fraction 往往带来更高质量样本选择，但极小时收益递减；smoothing level 的影响相对稳定、只有轻微波动（来源：Figure 10）。