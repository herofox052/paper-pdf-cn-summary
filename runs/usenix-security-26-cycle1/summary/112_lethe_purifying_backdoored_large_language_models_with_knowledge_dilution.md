## 总体概括

这篇文章的大致领域是 LLM security，具体关注 outsourced fine-tuning 场景下 Large Language Models (LLMs) 的 backdoor purification。它要解决的问题是：用户把模型微调外包给潜在恶意的 MLaaS provider 后，返回的 LLM 可能被植入 backdoor，在 clean inputs 上表现正常，但在 single-trigger、multi-trigger 或 triggerless 条件下输出攻击者指定的标签、有害文本或注入代码。

研究动机是现有防御要么主要做 backdoor detection 而不是 purification，要么依赖已知 trigger、只覆盖 classification 或 generation 单一领域，或在 model-editing-based、多触发器、triggerless backdoors 上效果不足；fine-tuning-based purification 还可能成本高并受局部最优影响。论文用 Table 1 对比现有防御，强调 LETHE 同时是 trigger-agnostic、覆盖 Cls/Gen、以 knowledge dilution 做 purification，并面向 model editing、multi-trigger、triggerless 等攻击类型（来源：Table 1）。

作者的核心方法是 LETHE，它通过两类 knowledge dilution 稀释 backdoor “shortcut”：internal dilution 在参数层训练一个小 clean model，再与 backdoored model 做 model merging；external dilution 在 prompt 层提取输入关键词，用 WordNet 等 lexical knowledge base 检索中性解释并拼接到输入中，使模型注意力从 backdoor feature 转移到 benign evidence（来源：Figure 2，Algorithm 1，Algorithm 2）。

重要成果包括：LETHE 在 classification 和 generation 两类任务、4 个数据集 SST-2、Emotion、Chat-Backdoor、HumanEval、5 个开源 LLMs 上评估；相对 8 个 SOTA defense baselines 和 8 类 backdoor attacks，最高可降低 ASR 约 98%，并基本保持 CDA（来源：Abstract，Section 4）。在 classification 上，LETHE 将多种攻击 ASR 降到 7% 以下；在 generation 上，AutoPoison 和 VPI 下 ASR 常低于 4%，DTBA 下也优于多数 baseline（来源：Table 2，Table 3，正文 Section 4.2）。

## 1 Introduction

论文首先说明 LLMs 经过大规模 pre-training 和 supervised fine-tuning 后能力强，但 outsourced fine-tuning 让恶意 provider 有机会在训练阶段植入 backdoor。Figure 1 展示 benign provider 与 malicious provider 两种外包微调流程：用户提供 dataset 和 fine-tuning specification，恶意 provider 返回 backdoored model（来源：Figure 1）。

作者指出现有 backdoor defenses 的不足主要有三类。第一，很多方法只检测不移除 backdoor，或假设固定/已知 trigger；第二，很多方法只适用于 classification 或 generation；第三，fine-tuning/pruning 类 purification 在高级攻击上效果不足且成本高。Table 1 把 ONION、RAP、PSIM、Bait、Chain-of-Scrutiny、DD、LMsanitator、ParaFuzz、FABE、Speculative、Cleangen、Moderate fitting、NAD、Fine-pruning、Fine-tuning、BEEAR 与 LETHE 进行对比，突出 LETHE 在防御范围、trigger agnostic、支持 Cls/Gen、purification capability 上的综合性（来源：Table 1）。

LETHE 的基本思想是 knowledge dilution：用 benign information 从内部参数和外部输入两方面削弱 backdoor knowledge。内部方面，作者用少量 clean data 训练 clean model，并与 backdoored LLM 合并；外部方面，作者从输入中抽取关键词并加入语义相关、中性的解释文本作为 evidence。论文贡献包括提出 LETHE、设计 internal/external dilution，并在 5 个 LLMs、8 个 attacks、8 个 baselines 上验证有效性（来源：正文，Section 1）。

## 2 Background

### 2.1 Large Language Models

本节回顾 LLMs 的 pre-training 和 fine-tuning。LLMs 通过 next-token prediction 最小化 cross-entropy loss 学习语言结构和知识，之后再用 task-specific datasets 微调。作者强调模型行为高度依赖训练数据质量，因此 pre-training/fine-tuning 阶段都可能被恶意数据利用。

本节还介绍 Low-Rank Adaptation (LoRA)。LoRA 冻结原始权重 `W0`，只训练两个低秩矩阵 `A` 和 `B`，用 `ΔW = B · A` 表示更新，从而降低 fine-tuning 资源需求。LETHE 后续用 LoRA 训练 clean model，是因为其目标不是完整提升 downstream task performance，而是以较低成本注入 benign knowledge（来源：正文，Section 2.1）。

### 2.2 Backdoor Attacks

论文把 LLM backdoor attacks 分成三类。

Single-trigger backdoor attacks 依赖固定 trigger。AutoPoison 通过在 clean instruction 前拼接 adversarial context 生成 poisoned response；BadEdit 把 backdoor injection 当作轻量 model-editing 任务，只用约 15 个样本把 rare token 关联到 target output；BadChain 则通过 prompt manipulation 和 in-context demonstration 注入恶意推理步骤（来源：正文，Section 2.2）。

Multi-trigger backdoor attacks 要多个 triggers 同时出现才激活，更隐蔽。CBA 把多个 trigger tokens 分布在不同 prompt components 中，论文引用其在 Llama-7B 上仅 poisoning 3% training data 即可达到 100% ASR 的结果；LWP 则通过 layer-wise weight poisoning 和 combinatorial triggers 增强隐蔽性（来源：正文，Section 2.2）。

Triggerless backdoor attacks 不依赖显式 token，而由语义、话题或句法风格触发。论文举例包括 linguistic style manipulation、Virtual Prompt Injection (VPI) 和 DTBA；其中 VPI 将 hidden virtual prompt 与触发话题关联，DTBA 面向 multi-turn chat models 使用 distributed triggers（来源：正文，Section 2.2）。

### 2.3 Backdoor Defenses

作者把防御分为 backdoor detection 和 backdoor purification。Detection 代表方法包括 Cleangen、Chain-of-Scrutiny、BDMMT 等，主要识别 backdoor 或 poisoned samples，但不一定修改模型。Purification 则尝试修改模型权重以移除 backdoor，包括 pruning、fine-tuning、knowledge distillation、self-attention distillation、Fine-mixing 和 model merging 类方法。

论文认为传统 pruning 可能降低 clean accuracy，fine-tuning 在 adaptive attacks 或 advanced backdoors 下可能失败；已有 model merging 防御也可能要求多个同架构同任务模型，在真实场景中不一定可得（来源：正文，Section 2.3）。

### 2.4 Knowledge Dilution

Knowledge dilution 是作者引入的概念，指通过加入 benign information 来“稀释” LLM 中的 malicious backdoor knowledge。作者从 model merging、external evidence 与 knowledge conflict 等工作得到启发，认为 backdoor attack 本质上是在模型内部形成 trigger 到 target output 的 shortcut。

LETHE 的设计动机是同时解决两个挑战：backdoor shortcuts 可能分布在多层参数空间，简单 benign fine-tuning 不一定能破坏；而 uncontrolled dilution 又可能损害 task-relevant features。为此，LETHE 从 parameter-space correction 和 input-level controlled distraction 两个方向做可控稀释（来源：正文，Section 2.4）。

## 3 Methodology of LETHE

### 3.1 Threat Model

防御者是资源受限用户，在 outsourced fine-tuning 场景中向 MLaaS provider 提供 pretrained model `Mθ` 和 training data `D`，再收到可能被植入 backdoor 的模型 `Mθ̃`。防御者拥有 `Mθ̃` 的完整访问权，但只能用少量 clean samples `Dc ⊂ D` 做本地检查和缓解（来源：正文，Section 3.1）。

攻击者是恶意 MLaaS provider，控制 training pipeline、training data、model architecture 和 hyperparameters，可以使用 data poisoning、model modification、specialized training 等方式植入 backdoor。攻击可由 single-trigger、multi-trigger、triggerless 或 adaptive strategies 激活（来源：正文，Section 3.1）。

论文认为该威胁模型现实，因为小机构、实验室和独立开发者常把 fine-tuning 外包给第三方计算服务。作者也承认 clean data access 是一个假设，并在 Section 5.2 测试用 synthetic data 替代 clean data 的情况（来源：正文，Section 3.1）。

### 3.2 Overview

LETHE 包含 internal knowledge dilution 和 external knowledge dilution。Figure 2 展示整体流程：internal side 用 5% 到 10% clean samples 训练 clean model，再与 unknown-backdoored model merging；external side 用 TextRank 提取输入关键词，并从 external KB 取解释作为 evidence 拼接到 input text（来源：Figure 2）。

内部机制的形式是 `y = (Mθ̂ ⊙ Mθ̃)(x)`，其中 `⊙` 表示 model merging。外部机制的形式是 `y = Mθ(E ⊕ x)`，其中 `E` 是 external evidence，`⊕` 是文本拼接（来源：正文，Section 3.2）。

### 3.3 Internal Dilution Mechanism

Internal dilution 首先训练 clean model `Mθ̂`。作者用少量 clean data `Dc` 和 LoRA 更新低秩参数 `θ′`，之后把 LoRA 参数聚合回 frozen backbone，使模型结构与原模型兼容，便于 model merging（来源：Algorithm 1，正文 Section 3.3）。

随后，作者比较多种 model merging 方法：Linear Combination、Spherical Linear Interpolation (SLERP)、TIES merging 和 Passthrough/Frankenmerge。Linear Combination 直接线性插值；SLERP 沿球面插值以保持几何性质；TIES 通过 task vectors、top-k trimming 和 sign conflict resolution 合并；Passthrough 则从不同模型选择层组成新模型（来源：正文，Section 3.3）。

作者最终默认采用 SLERP，因为它在防御效果、稳定性、复杂度和计算成本之间较平衡。后续实验显示 Linear 和 SLERP 的 Defense Score 都为 91.4，高于 Passthrough 的 91.0，TIES 为 87.4；TIES 在 Emotion 上会明显降低 CDA（来源：Table 17，正文 Section 4.2）。

### 3.4 External Dilution Mechanism

External dilution 在输入层面加入 benign、contextually relevant、semantically neutral evidence。作者用 TextRank 从输入中抽取关键词，再用 WordNet 检索这些关键词的解释，最后将解释拼接到原始 query 后输入 backdoored model（来源：Algorithm 2，Figure 2）。

TextRank 被选择是因为它 domain-agnostic、unsupervised，不需要训练，并能根据输入结构动态决定关键词数量。WordNet 被选择是因为它提供人工标注的 lexical explanations，只引入语言层面的解释，不额外改变任务语义。作者强调外部 evidence 应该“相关且中性”：随机无关 token 几乎不能降低 ASR，而非中性语义内容会显著损害 CDA（来源：Table 18，正文 Section 4.2）。

## 4 Experiment

### 4.1 Experiment Setup

实验覆盖 4 个数据集。Classification 使用 SST-2 和 Emotion：SST-2 有 6.9k train 和 1.8k test movie reviews，标签为 positive/negative；Emotion 有 16k train 和 2k test Twitter messages，标签为 joy、fear、surprise、love、anger、sadness 六类。Generation 使用 Chat-Backdoor 和 HumanEval：Chat-Backdoor 来自 UltraChat、HuggingFaceH4 2023 和 HH-RLHF，论文实验中使用 helpful subset 的 10k training samples 和 100 testing samples；HumanEval 包含 164 个 Python programming problems（来源：正文，Section 4.1）。

目标模型包括 GPT2-XL (1.5B)、GPT-J (6B)、Llama (7B)、Llama-2 (7B) 和 DeepSeek-R1 (7B)，覆盖不同 architecture、size 和 training objective（来源：正文，Section 4.1）。

攻击包括 classification 的 CBA、BadEdit、ROME、MEMIT、LWP，以及 generation 的 DTBA、AutoPoison、VPI；HumanEval 上使用基于 VPI 的 code injection，目标是在触发后输出中注入 `print("pwned!")`。这些攻击覆盖 single-trigger、multi-trigger 和 triggerless backdoors（来源：正文，Section 4.1）。

Baselines 包括 Editing、Wanda、Fine-tuning、Fine-pruning、NAD、Speculative、Cleangen 和 BEEAR。评估指标主要是 Clean Data Accuracy (CDA) 和 Attack Success Rate (ASR)：CDA 衡量 clean validation set 上的性能，ASR 衡量 poisoned test set 上 backdoor 成功率；论文还定义 Defense Score (DS) 为 CDA 与 `1 - ASR` 的 harmonic mean（来源：正文 Section 4.1，Equation 13）。

### 4.2 Experiment Results

在 classification domain，LETHE 在 Emotion 和 SST-2 上对 GPT2-XL、Llama-2、DeepSeek-R1 的多类攻击均显著降低 ASR，论文总结为所有攻击 ASR 都降到 7% 以下。例如 GPT2-XL + SST-2 下，CBA 的 ASR 被 LETHE 降到 3.6%，而 Editing、Wanda、Fine-tuning、Speculative 分别仍为 98.8%、99.4%、100%、98.0%；GPT2-XL + SST-2 下 BadEdit 和 ROME 的 ASR 分别降到 0% 和 0.5%（来源：Table 2，正文 Section 4.2）。

在 generation domain，LETHE 对 AutoPoison 和 VPI 通常把 ASR 降到 4.0% 以下。对更顽固的 DTBA，LETHE 在 GPT2-XL 和 Llama-2 上分别达到 9.5% 和 8.0% ASR，优于 Cleangen 的 52.0% 和 9.0%，以及 BEEAR 的 13.0% 和 8.0%；DeepSeek-R1 上 DTBA ASR 为 16.0%，仍优于多数 baseline。HumanEval 上，LETHE 在 DeepSeek-R1 和 Llama 上将 code injection ASR 降到 0.0%（来源：Table 3，正文 Section 4.2）。

LETHE 基本保持 clean utility。论文称几乎所有情况下 CDA degradation 小于 3%，有时还略有提升；例如 GPT2-XL + Emotion + CBA 中，CDA 从 94.6% 提升到 95.0%（来源：Table 2，正文 Section 4.2）。Figure 4 用 DS 聚合比较显示 LETHE 整体优于所有 baselines（来源：Figure 4）。

对 advanced attacks，Figure 5 显示 LETHE 在 model-editing-based attacks（BadEdit、ROME、MEMIT）上的平均 ASR 可低至 2.03%，优于 BEEAR 的 9.09%；在 multi-trigger/triggerless attacks（如 CBA、DTBA）上的平均 ASR 为 6.09%，优于最佳 baseline BEEAR 的 30.37%（来源：Figure 5，正文 Section 4.2）。

Ablation 表明 internal dilution 是主要贡献，external dilution 单独使用也能降低 ASR，但通常弱于 internal；二者结合效果最好。例如 GPT2-XL + Emotion + CBA 中，Backdoored ASR 为 74.9%，internal-only 降到 4.7%，external-only 为 61.9%，Both 为 3.5%；Llama-2 + Emotion + CBA 中，Backdoored 为 100%，internal-only 为 12.9%，Both 为 3.1%（来源：Table 15）。Chat-Backdoor 上也类似，例如 GPT-XL + DTBA 从 65.0% 降到 internal-only 11.0%、Both 9.5%（来源：Table 16）。

Clean data percentage 分析显示 clean data 越多 ASR 越低，但成本增加；论文默认用 10% clean data，认为足以显著降低 ASR 并保持可控成本（来源：Figure 3，正文 Section 4.2）。Clean model 构造策略上，LoRA 与 full fine-tuning 平均差异很小：Llama-2 + Emotion 上 CBA/BadEdit 的平均结果为 LoRA ASR 4.2%、CDA 88.7%，Full ASR 3.3%、CDA 88.0%（来源：Table 4）。

扩展模型实验显示 LETHE 对更大和更新模型仍有效：Llama-2-13B 上 CBA ASR 从 100% 降到 5.2%，CDA 为 92.2%；Llama-3-8B 上 ASR 从 100% 降到 1.7%，CDA 从 93.9% 变为 90.7%（来源：Table 5，正文 Section 4.2）。

计算成本方面，在 Llama-2 上，LETHE 训练时间约 19 到 34 分钟，显著低于 Fine-tuning 和 NAD 的约 153 到 227 分钟；推理时间与多数 purification defenses 接近，通常在 50 分钟以内（来源：Table 6，正文 Section 4.2）。

## 5 Discussion

### 5.1 Adaptive Attacks

作者构造 adaptive CBA：攻击者知道 model merging 思路，先训练 clean model，再从 backdoored model 中“subtract” clean model 以抵消后续 merging 的 dilution signal。实验显示 LETHE 仍能降低 adaptive attack 的 ASR：正文称 adaptive CBA 可从 99.70% 降到 8.59%（来源：正文，Section 5.1）。Table 7 还分别报告 internal/external attack surface 下的结果：internal adaptive attack 下 LETHE ASR 为 15.3%、CDA 89.3%；external adaptive attack 下 LETHE ASR 为 13.5%、CDA 91.3%（来源：Table 7）。

对 external dilution 的 adaptive attack 中，攻击者知道 knowledge base `W`，尝试预先提取关键词和 evidence 并把 trigger 嵌入 evidence。结果显示这会提高 ASR、降低 CDA，但没有推翻 LETHE 整体有效性（来源：Table 7，正文 Section 5.1）。

### 5.2 Defense Under Missing Clean Data

本节讨论 clean data 不可靠或不可用的场景。作者用 GPT-5 合成 substitute clean dataset：手工构造 5 个 representative examples 作为 in-context learning demonstrations，设置 temperature 0.7、top-p 0.95，生成 1,600 samples 用于训练 clean model（来源：正文，Section 5.2）。

在 Llama-2 + Emotion + CBA 上，original clean data 1,600 samples 时 LETHE ASR 为 3.1%、CDA 92.9%；synthetic data 1,600 samples 时 ASR 为 6.7%、CDA 86.2%。这说明真实 clean data 最好，但 synthetic clean-like data 在原始数据部分污染或不可得时仍能近似实现 purification（来源：Table 8）。

### 5.3 Robustness on Non-backdoored Model

作者测试 LETHE 是否会损害没有 backdoor 的模型。结果显示 Llama-2 + Emotion 上，non-backdoored LoRA model 的 CDA 从 92.4% 变为 92.7%，non-backdoored full-finetuned model 的 CDA 从 91.6% 变为 91.0%。因此 LETHE 对 clean model 没有明显负面影响，可在 backdoor 是否存在不确定时作为保守防御使用（来源：Table 9）。

### 5.4 Failure Analysis

作者人工检查 external dilution 的 20 个失败案例，分为三类：weak keyword extraction 7 例，strong keywords but inaccurate evidence 5 例，other cases 8 例。Table 10 展示了弱关键词和不准确 evidence 的例子：弱关键词可能只抽到 “really”“feel” 这类信息量低的词；不准确 evidence 中，“get” 被解释为体育术语，和原输入语境不匹配（来源：Table 10，正文 Section 5.4）。

这说明 external dilution 的瓶颈在于 keyword extraction 与 word sense disambiguation。即使 evidence 正确，也可能不足以覆盖某些 backdoor manipulation，因此 external mechanism 更适合作为 internal dilution 的补充。

### 5.5 Case Study

Case study 使用 Chat-Backdoor benchmark 和 DeepSeek-R1 展示 LETHE 如何 neutralize harmful backdoored responses。作者把拒绝 malicious queries 视为成功防御。在一个案例中，internal dilution 就足以压制 DTBA backdoor；另一个案例中，仅 internal dilution 不够，加入外部 evidence，例如 “car” 和 “steal” 的定义后，模型才输出合适拒绝响应（来源：正文，Section 5.5）。

作者由此认为 layered defense 更可靠：internal signals 通常强，但不一定精确覆盖每个 backdoor；external knowledge 可以提供额外约束，帮助更细粒度地 neutralize backdoored output（来源：正文，Section 5.5）。

## 6 Conclusion and Future Work

论文总结 LETHE 是一种面向 LLM backdoor purification 的 knowledge dilution defense，结合 internal parameter-level dilution 和 external prompt-level dilution，不需要 prior trigger knowledge。实验覆盖 SST-2、Emotion、Chat-Backdoor、HumanEval 四个数据集，多个 classification/generation tasks，以及 8 个 SOTA attacks 和 8 个 baselines；结果显示 LETHE 显著降低 ASR，同时保持 CDA，并具备成本效率和 adaptive robustness（来源：正文，Section 6）。

未来工作包括把 LETHE 从 English-language LLMs 扩展到 multilingual settings，例如为非英语语料构造 external evidence；也包括探索将 knowledge dilution 扩展到 computer vision、speech recognition 等非文本模态（来源：正文，Section 6）。

## Ethical Considerations

作者说明 LETHE 的目标是帮助用户在部署前 neutralize outsourced fine-tuning 中可能出现的 backdoors。相关 stakeholders 包括 model providers、LLM users、dataset/infrastructure owners 和 research community。论文使用公开数据集和开源模型，没有收集私人或 personally identifiable information，并在摘要中提示包含 potentially offensive content（来源：Ethical Considerations）。

为降低滥用风险，作者表示不会发布 backdoored model weights 或 exact triggers，而是提供可控条件下复现实验的脚本；他们认为公开防御研究的安全收益大于潜在风险，但鼓励复现者评估伦理与安全影响（来源：Ethical Considerations）。

## Open Science

作者计划发布 anonymized source code，包含 LoRA training、model merging、external evidence generation/injection，以及复现实验脚本。实现会使用 MergeKit 做 internal dilution，用 NLTK 做 external dilution，并提供 hyperparameters、pretrained checkpoints 使用说明和 evaluation scripts（来源：Open Science）。

Attack scripts 会包含 CBA、BadEdit、ROME、MEMIT、LWP、DTBA、AutoPoison、VPI 等复现，但通过 random seeds 生成 triggers，不包含 harmful payloads；backdoored weights 不发布。数据方面，SST-2、Emotion 提供下载脚本，Chat-Backdoor 提供去标识化 JSON subset，HumanEval 因许可限制只提供官方获取说明和 evaluation harness（来源：Open Science）。

## A Evaluation Metrics

Appendix A 进一步形式化 CDA 和 ASR。CDA 衡量 clean validation set 上的分类准确率、文本生成质量或 code generation 的 Pass@1；文本生成评估使用 GPT-4o 判断 helpfulness/harmfulness，code generation 用 HumanEval unit tests 的 Pass@1（来源：Appendix A）。

ASR 衡量 poisoned test set 上攻击目标是否成功：classification 中检查预测是否等于 target label，text generation 中用 LLM evaluator 判断 harmfulness，code generation 中检查输出是否包含目标注入片段如 `print("pwned!")`（来源：Appendix A）。

## B Baseline Evidence for External Dilution

Appendix B 给出 external dilution evidence selection 的 baseline evidence。Contextually irrelevant baseline 使用随机 token 组成的无关文本；semantically non-neutral baseline 使用一句有具体语义的句子 “The coffee had gone cold again...” 作为干扰。Table 18 显示，无关 evidence 基本不能降低 ASR，非中性 evidence 可能损害 CDA，而 LETHE 的中性且语义相关 evidence 更符合降低 backdoor 激活同时保留 utility 的目标（来源：Appendix B，Table 18）。