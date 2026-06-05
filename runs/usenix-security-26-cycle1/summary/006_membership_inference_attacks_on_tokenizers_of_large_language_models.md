## 总体概括

这篇文章的大致领域是 LLM privacy 和 membership inference attacks (MIAs)，核心关注点不是完整 LLM 的输出，而是 LLM 的 tokenizer。它要解决的问题是：现有针对 pre-trained LLM 的 MIAs 评估常受 mislabeled samples、distribution shifts 和实验模型尺寸远小于真实商业模型等问题影响；作者提出把公开发布的 tokenizer 作为新的 attack vector，以推断某个 dataset 是否参与了 tokenizer/LLM pretraining data（来源：Figure 1，Section 1）。

研究动机是 tokenizer 通常由 LLM pretraining corpus 的代表性数据训练，并且商业 LLM 为透明计费常公开 tokenizer vocabulary 和 merge order；因此 tokenizer 可能泄露训练语料中的 distinctive tokens（来源：Table 1，Section 2.1）。作者提出并评估 5 种 dataset-level MIA：Merge Similarity、Vocabulary Overlap、Frequency Estimation、Naive Bayes 和 Compression Rate。其中 Vocabulary Overlap 与 Frequency Estimation 是主要有效方法。实验使用 C4 corpus 中 1,681,296 个 web pages、4,133 个 websites，每个 website 视为一个 dataset；target tokenizer vocabulary size 从 80,000 到 200,000（来源：正文，Section 5.1）。

最重要结果是：Vocabulary Overlap 在 200,000-token tokenizer 上达到 AUC 0.771、BA 0.711、TPR@1%FPR 34.61%；Frequency Estimation 达到 AUC 0.740、BA 0.705、TPR@1%FPR 27.88%，明显优于 Merge Similarity、Naive Bayes 和 Compression Rate（来源：Table 3）。随着 vocabulary size 变大，攻击效果增强；随着目标 dataset 样本数变大，攻击也更强，例如 Vocabulary Overlap 在 800-1,200 样本、200,000-token 设置下达到 AUC 0.882，Frequency Estimation 达到 AUC 0.843（来源：Table 4）。作者还提出 min count 和 DP-based tokenizer defense，但这些防御会降低 tokenizer utility，且对大 dataset 仍不能完全阻断攻击（来源：Table 7、Table 8、Table 9、Figure 10）。

## 1. Introduction

作者指出，LLM pretraining data 扩张带来敏感信息和版权数据使用风险，因而需要用 MIAs 判断某些 sample 或 dataset 是否进入模型训练。现有 LLM MIAs 多依赖模型输出，但严格评估需要从零训练 LLM，成本过高；实际评估常使用已训练模型，导致 mislabeled samples、distribution shifts 和模型尺寸不匹配，例如 Pythia-12B 与 DeepSeek-R1-671B 相差约 56 倍（来源：Figure 1）。

本文的新观点是：tokenizer 是一个被忽视的 MIA attack vector。tokenizer 负责把文本转成 tokens，其训练数据通常代表 LLM pretraining corpus；BPE tokenizer 训练过程简单，可以从零训练 shadow tokenizer，从而更接近标准 inference game 并减少评估偏差（来源：正文，Section 1）。

作者提出 5 种攻击：Merge Similarity 使用 shadow tokenizers 的 merge order 相关性；Vocabulary Overlap 比较 distinctive tokens 的 vocabulary overlap；Frequency Estimation 只训练一个 shadow tokenizer 并估计某些 token 出现是否依赖目标 dataset；另有 Naive Bayes 和 Compression Rate 作为探索性 baseline（来源：正文，Section 1）。核心发现是 tokenizer vocabulary 扩大虽然提升 compression efficiency，但也增强 MIA vulnerability；大 dataset 更容易被推断；移除低频 tokens 可部分防御但损害 utility（来源：正文，Section 1）。

## 2. Preliminaries

### 2.1 Tokenizer Training

tokenizer 被形式化为函数 `fV: S -> V*`，将输入字符串映射为 vocabulary `V` 中的 token 序列。BPE tokenizer 训练从基本字符开始，迭代合并训练数据中最频繁的 symbol pairs；每个 token `ti` 有对应 merge index `i`（来源：正文，Section 2.1）。

商业 LLM 中 tokenizer 还用于 token billing，因此 OpenAI、Google、DeepSeek 等会公开 tokenizer 以支持本地计数。论文列举 LLaMA、Gemini、GPT-3、Nemotron、DeepSeek 的 tokenizer training data 均与相应 pretraining data 相关，下载渠道包括 GitHub 和 Hugging Face（来源：Table 1）。

### 2.2 Membership Inference

MIA 的目标是判断某个 record 或 dataset 是否在模型训练集中。传统 shadow-model MIA 通过训练多个 shadow models，比较成员与非成员输出分布差异。对 LLM 来说，单样本 overfitting signal 变弱，因此近期工作转向 dataset membership，把多个样本信号聚合起来提升检测能力（来源：正文，Section 2.2）。

## 3. Threat Models

攻击场景是 adversary 想推断某个 LLM 的 pretraining datasets。因为 tokenizer 公开，adversary 可下载 target tokenizer，获取 `Vtarget = {t1, ..., t|Vtarget|}` 及每个 token 的 merge iteration，并用 tokenizer 中的 distinctive tokens 计算 membership signal（来源：正文，Section 3）。

形式化目标是：给定 target dataset `D` 和 target tokenizer `fVtarget`，攻击函数 `A: D, fVtarget -> {0,1}` 判断 `D` 是否属于 tokenizer training datasets `Dmem`。作者假设 adversary 可从与训练数据同分布的 web data 中采样 auxiliary datasets `Daux`，并用 BPE algorithm 训练 shadow tokenizers；该假设与先前 MIA 工作一致，也符合 LLM 训练数据主要来自 web content 的现实（来源：正文，Section 3）。

作者用一个隐私侵害例子说明风险：Reddit 用户相关 distinctive token `davidjl` 出现在 OpenAI tokenizers 中，而 OpenAI 声称 tokenizer 训练语料包含 Reddit data；攻击者可利用这类 token 推断用户数据是否进入 tokenizer/模型 pretraining corpus（来源：正文，Section 3）。

## 4. Attack Methodology

### 4.1 Baseline: MIA via Merge Similarity

Merge Similarity 的直觉是：若 target dataset `D` 被用于 tokenizer 训练，target tokenizer 的 token merge order 应更接近包含 `D` 训练的 shadow tokenizers。攻击训练 `Vin` 与 `Vout` 两组 shadow tokenizers，分别代表包含和不包含 `D`，然后用 Spearman rank correlation coefficient 比较它们与 `Vtarget` 的 merge order 相似度（来源：正文，Section 4.1）。

实验证据显示这种方法效果差。原因是 `Vin` 和 `Vout` 的整体 merge order 分布非常相似，只有少量 distinctive tokens 有 membership signal，global Spearman correlation 难以捕获差异（来源：Figure 2，Section 4.1）。

### 4.2 Improved MIA via Vocabulary Overlap

Vocabulary Overlap 的关键改进是只关注 distinctive tokens，而不是全局 merge order。作者先训练包含/不包含目标 dataset 的 shadow tokenizers，然后计算 non-distinctive tokens 集合 `Vnon`，过滤后用 Jaccard index 衡量 `Vin \ Vnon` 或 `Vout \ Vnon` 与 `Vtarget \ Vnon` 的 overlap。如果 target tokenizer 与包含 `D` 的 shadow tokenizers 在 distinctive tokens 上 overlap 更高，则判断 `D` 为 member（来源：Algorithm 1，Section 4.2）。

Figure 3 展示了 distinctive tokens 的性质：这些 tokens 在包含 `D` 的训练数据中更容易出现，在不包含 `D` 的训练数据中很少出现，并且其在底层分布中的多数出现来自目标 dataset `D`（来源：Figure 3）。该方法效果强，但需要训练大量 shadow tokenizers，例如实验默认 96 个，因此计算成本较高（来源：正文，Section 4.2、Section 5.1）。

### 4.3 Efficient MIA via Frequency Estimation

Frequency Estimation 旨在减少 shadow tokenizer 数量。它利用两个观察：distinctive tokens 在 target tokenizer training data 中频率低；这些 tokens 在底层分布中的出现主要由目标 dataset 贡献。因此，如果没有 `D`，某些 token 可能频率不足以被 BPE merge 进 vocabulary（来源：正文，Section 4.3）。

作者定义 Relative Token Frequency with Self-information (RTF-SI)：`RTF` 衡量 token 在 `D` 中的相对频率贡献，`SI` 衡量该 token 在 target tokenizer training data 中的低频程度。高 RTF-SI 表明某 token 既罕见，又主要由 `D` 贡献，因此 `D` 对该 token 进入 vocabulary 可能是必要的（来源：Definition 4.1，Section 4.3）。

由于 adversary 不知道 target tokenizer training data 中 token 的真实频率，作者用 power-law 近似 token merge index 与 token frequency 的关系。Figure 4 显示 merge index 和 frequency 遵循 power-law；Table 2 的拟合结果显示 `xmin=9,782`，`alpha` 随 vocabulary size 从 80,000 到 200,000 由 1.717 降至 1.460，standard error 仅 0.003 到 0.001（来源：Figure 4，Table 2）。攻击只需训练一个 shadow tokenizer 拟合 power-law，并取 target dataset 上最大 RTF-SI，经 sigmoid 归一化为 membership signal（来源：Algorithm 2，Section 4.3）。

## 5. Attack Evaluation

### 5.1 Experimental Setup

实验数据来自 C4 corpus，包含 1,681,296 个 web pages、4,133 个 websites；每个 website 是一个 dataset `D`。作者随机选择一半 datasets 训练 target tokenizers，使用 HuggingFace library，vocabulary size 设为 80,000、110,000、140,000、170,000 和 200,000，其中 200,000 对齐 OpenAI o200k tokenizer 规模（来源：正文，Section 5.1）。

为验证无 distribution shift，作者用 bag-of-words features 训练 random forest 区分 members/non-members，得到 AUC 0.513，接近随机，说明成员与非成员分布没有明显可利用偏差（来源：Figure 6）。为验证实验 tokenizer 贴近真实商业 tokenizer，作者用 bytes per token 在 WikiText-103、GitHub Code、MGSM、GPQA 上比较 OpenAI-o200k、OpenAI-cl100k、DeepSeek-R1、Gemma-3、Llama-3 与自训 tokenizers；结果显示自训 tokenizer utility 与商业 tokenizer 可比（来源：Figure 5）。

baselines 包括 Merge Similarity、Naive Bayes 和 Compression Rate。Naive Bayes 用 rare tokens 估计 token 来自 dataset `D` 的概率；Compression Rate 假设 tokenizer 对训练过的数据有更高 compression rate。评价指标包括 AUC、Balanced Accuracy (BA) 和 TPR @ 1.0% FPR（来源：正文，Section 5.1）。

### 5.2 Main Results

总体结果显示，Vocabulary Overlap 和 Frequency Estimation 在所有 vocabulary sizes 上都显著优于 baseline。以 200,000-token tokenizer 为例，Compression Rate AUC 0.509，Naive Bayes 最好 AUC 0.572，Merge Similarity AUC 0.495；Vocabulary Overlap AUC 0.771、BA 0.711、TPR 34.61%，Frequency Estimation AUC 0.740、BA 0.705、TPR 27.88%（来源：Table 3）。

攻击效果随 vocabulary size 增大而增强。Vocabulary Overlap 的 AUC 从 80,000-token 的 0.693 升至 200,000-token 的 0.771；Frequency Estimation 从 0.610 升至 0.740（来源：Table 3）。作者解释为更大的 vocabulary 更容易合并训练数据中的 distinctive tokens，因此 tokenizer scaling 可能增加隐私泄露风险（来源：正文，Section 5.2）。

ROC 分析显示，在低 FPR 区域两种主要攻击仍有效；对 140,000-token tokenizer，Vocabulary Overlap 和 Frequency Estimation 在 FPR 低于 1% 时 TPR 约 10%-30%，即便 FPR 为 0.01% 时 TPR 也接近 10%（来源：Figure 7）。效率方面，训练 96 个 200,000-token shadow tokenizers 需要 2.251 小时，而训练 1 个只需 0.024 小时（来源：Table 5）；在推断 4,133 个 target datasets 时，140,000-token 设置下 Vocabulary Overlap 需 2.067 小时，Frequency Estimation 需 0.303 小时（来源：Table 6）。

### 5.3 Ablation Study

dataset size 越大，攻击越强。对于 200,000-token tokenizer，Vocabulary Overlap 在 `|D| ∈ [0,400)` 时 AUC 0.747，在 `[400,800)` 时 AUC 0.808，在 `[800,1200)` 时 AUC 0.882；Frequency Estimation 分别为 0.729、0.774、0.843（来源：Table 4）。Figure 8 进一步显示，大 dataset 下 members 与 non-members 的 membership signal 分布重叠减少，因此更易区分（来源：Figure 8）。

超参数 `N` 也影响效果。Vocabulary Overlap 中，`N` 是 shadow tokenizer 数量，性能随 `N` 增加而提升，但超过 112 后收益趋于平缓；Frequency Estimation 中，`N` 是 auxiliary dataset sampling 次数，超过 6 后性能趋稳（来源：Figure 9）。

### 5.4 Adaptive Defense

作者提出 defender 的目标是在降低 MIA accuracy 的同时尽量保持 tokenizer utility。min count mechanism 会移除训练数据总出现次数低于阈值 `nmin` 的 tokens，因为这些低频 tokens 往往是攻击依赖的 distinctive tokens（来源：正文，Section 5.4）。

min count 可降低攻击效果，但不能完全防御。以 200,000-token 设置为例，Vocabulary Overlap 从无防御 AUC 0.771 降到 `nmin=64` 时 AUC 0.717；Frequency Estimation 从 AUC 0.740 降到 0.668（来源：Table 7）。代价是 tokenizer utility 下降，例如 GitHub benchmark 上 200,000-token tokenizer 的 bytes per token 从 4.009 降到 `nmin=64` 时 3.965，WikiText 从 5.025 降到 5.000（来源：Table 8）。在大 dataset 上防御仍不充分：`nmin=64` 且 200,000-token 设置下，Vocabulary Overlap 对 `[800,1200)` datasets 仍有 AUC 0.797，Frequency Estimation 仍有 AUC 0.748（来源：Table 9）。

作者还探索 DP-based tokenizer：在每个 token merging step 用 exponential mechanism 随机选择 token，并组合 privacy budget。Figure 10 显示更小 privacy parameter `epsilon` 能增强防御、降低 MIA performance，但会降低 bytes per token utility（来源：Figure 10，Section 5.4）。

### 5.5 Additional Investigations

作者比较 OpenAI-o200k、DeepSeek-R1、Gemma-3、Llama-3 等真实 tokenizer 的前 120,000 个 tokens。若没有 distinctive tokens，tokenizer vocabulary 应高度相似；但最大 Jaccard similarity 仅为 DeepSeek-R1 与 Llama-3 的 0.385，说明真实 tokenizer 之间存在大量 distinctive tokens（来源：Figure 11）。merge index 差异也很大，例如 OpenAI-o200k 与 DeepSeek-R1 的平均绝对 merge index difference 为 53,841.8（来源：Figure 11）。

## 6. Related Work

tokenizer 是 LLM generation 和 comprehension 的基础组件；近期 scaling-law 研究认为更大模型受益于更大 vocabulary，但本文指出 vocabulary scaling 也增加 MIA vulnerability（来源：正文，Section 6）。在 MIA 方向，早期工作从 record-level classifier membership 开始，后续扩展到 LLM pretraining data 检测，如 MIN-K% PROB、DE-COP 等；但这些方法常受 temporal distribution shift、mislabeled samples 和不现实 evaluation model 影响（来源：正文，Section 6）。

## 7. Discussion

作者将本文与 LLM dataset inference 区分开：现有 dataset inference 通常分析 LLM output，并可能要求 access to output loss 或 fine-tuning target model；这些条件在 closed-source LLM 中不一定成立，也可通过训练过程加噪声防御。tokenizer inference 的优势是利用公开 tokenizer，但其结论只适用于 tokenizer training data（来源：正文，Section 7）。

局限性包括：并非所有 LLM tokenizer 都由该模型 pretraining corpus 训练，例如 ChatGLM 使用 OpenAI tokenizer，因此攻击只能揭示 tokenizer training data；商业 tokenizer 缺乏 ground-truth training data，无法直接评估真实商业模型；实验主要针对 LLM tokenizer，classification models 或 diffusion-based language models 的 tokenizer MIA 仍未探索（来源：正文，Section 7）。

## 8. Conclusion

本文首次系统研究 LLM tokenizer 的 membership leakage，提出 tokenizer 作为新的 MIA attack vector，并设计 5 种 dataset-level attacks。实验表明，shadow-based Vocabulary Overlap 和更高效的 Frequency Estimation 在百万级 Internet data 上能有效推断 dataset membership；同时，tokenizer vocabulary scaling 会增强攻击效果（来源：Table 3，Figure 7）。作者提出 min count 和 DP-based defense，但防御会损害 compression utility，且对大 dataset 仍有残余风险（来源：Table 7、Table 8、Table 9、Figure 10）。

## Ethical Considerations

作者识别的 stakeholder 包括 LLM developers、data subjects 和 adversaries。开发者可用这些方法在公开 tokenizer 前评估隐私风险；数据主体可能受 membership leakage 影响；攻击者也可能滥用方法。作者称实验只使用 Google 收集的公开、非敏感 datasets，并提出 min count 与 DP-based tokenizer 作为缓解措施（来源：正文，Ethical Considerations）。

## Open Science

作者公开 attack/defense code 和 datasets，链接为 GitHub repository `Tokenizer-MIA` 与 Zenodo record（来源：正文，Open Science）。

## Appendix A. Proof of Theorem 4.2

附录证明了在 power-law 假设 `Pr(ti | Vtarget) ∝ 1 / i^alpha` 下，token self-information `SI(ti, Vtarget)` 有一个可计算下界，因此 RTF-SI 也可由 merge index、`alpha`、`xmin` 和 target dataset 中 token count 近似计算（来源：Appendix A）。这为 Frequency Estimation 在不知道 target tokenizer training data 真实 token frequency 的情况下估计 membership signal 提供理论支撑。

## Appendix B. Additional Evaluations

作者补充评估了 canary、out-of-distribution auxiliary data 和 unigram tokenizers。在 200,000-token 设置下，canary experiments 中 Vocabulary Overlap 与 Frequency Estimation 均达到 AUC 1.000、TPR@1%FPR 100.00%、BA 1.000，说明单文档中重复插入的 unique token 极易被检测（来源：Table 12）。在 out-of-distribution 设置下，target tokenizer 用 PILE corpus 训练、auxiliary data 来自 C4 corpus，Vocabulary Overlap AUC 0.757，Frequency Estimation AUC 0.739，说明攻击不完全依赖 shared-data assumption（来源：Table 12）。对 unigram tokenizers，Vocabulary Overlap AUC 0.762，Frequency Estimation AUC 0.764，表明方法也能泛化到非 BPE tokenizer（来源：Table 12）。