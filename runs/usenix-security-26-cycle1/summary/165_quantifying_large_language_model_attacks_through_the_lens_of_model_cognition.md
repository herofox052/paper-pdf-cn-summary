## 总体概括

这篇文章的大致领域是 LLM safety、jailbreak defense 与 model interpretability。它要解决的问题是：现有 keyword filter、output moderation、generative judgment 或单层 hidden-state detector 主要从输入/输出或孤立内部机制判断安全性，难以解释和抵抗经过设计的 adversarial prompts / jailbreak prompts。

研究动机是作者观察到一种 recognition–enforcement gap：很多 jailbreak 并不是模型完全没有识别 harmful intent，而是中间层已经编码了与 harmful prompting 相关的 safety-relevant features，但这些信号在后续 decoding 中被 instruction-following 或 task-completion priors 覆盖，导致最终生成不安全内容。

作者提出的核心方法是 Sentinel：先在每一层 decoder hidden state 的 last-token representation 上训练 lightweight MLP probe，分析 benign 与 harmful prompt 的 separability；再用 cosine drift 和 Attack Consistency Index (ACI) 量化扰动如何改变内部表征轨迹；最后选择低冗余、互补的多层 hidden states，用一个小型 multi-layer classifier 做 pre-generation detection。Sentinel 参数量小于 5M，复用 LLM forward pass 的 hidden states，在线检测延迟约 50 ms（来源：Abstract；Figure 2；正文，Section 4.3）。

重要成果包括：中间/深层 hidden states 对 harmful prompting 的特征可由轻量 probe 高精度分离，最高可达 99% accuracy（来源：Abstract）；Sentinel 在多个 open-weight LLM 和 SneakyPrompt、I2P、MMA、Labelled、PIJ、ChatAlpaca、Multi-turn Jailbreak 等 benchmark 上优于 black-box 与 white-box baseline；在 adversarial attacks 下保持超过 94% detection accuracy，而 baseline 下降约 32%（来源：Abstract）；在 white-box adaptive attack 中，single-layer probe 平均 13.1 步即被攻破，而 multi-layer Sentinel 的 attack success rate 最高只升至 58%，且加入 consistency loss 后优化失败（来源：Figure 8；Figure 9；正文，Section 4.2）。

## 1 Introduction

作者首先指出，LLM 已被用于 conversational assistants 和 automated decision support 等安全敏感场景，但 adversarial / jailbreak prompts 可以诱导模型生成 harmful、illicit 或 extremist content。现有 SFT、RLHF、DPO 虽能改善平均安全性，但在 distribution shift、adaptive prompts 和系统化 adversarial evaluation 下仍会退化。

论文的核心问题是：jailbreak 成功到底是因为模型内部没有识别安全风险，还是因为识别到了但没有在 decoding 阶段执行拒绝？作者认为 output-centric evaluation 无法回答这个问题，因为它只看模型最终是否 refuse/compliance，而忽略 transformer layers 中 safety-relevant representations 的产生、传播和衰减（来源：Figure 1；正文，Section 1）。

论文提出 inside-out safety 视角：把安全判断从输出端后处理，前移到模型内部表征轨迹。作者用 layer-wise probes 追踪 harmful intent signals 在 decoder stack 中的变化，并进一步构造 multi-layer Sentinel 作为轻量防御。贡献包括 layer-wise safety probing、recognition–enforcement analysis、complementary multi-layer detection、adaptive attack robustness，以及对 jailbreak dynamics 的 layer-resolved cognitive map（来源：正文，Section 1）。

## 2 Related Work

本节将相关工作分为三类。

第一类是 adversarial attacks on LLMs。早期 NLP adversarial attacks 主要针对分类模型的小扰动，而 LLM 时代的 jailbreak 更依赖 instruction manipulation、role-playing、obfuscated prompting 等方式，以诱导模型输出 hate speech、illicit instructions 或 privacy violations。

第二类是 interpretability、cognition 与 internal representations。已有工作表明 transformer layers 会从 lexical 到 semantic features 逐步抽象，也常用 probing classifiers 分析不同层编码的信息。但这些研究较少系统分析 safety-critical 或 adversarial prompting 下的内部动态。

第三类是 internal-representation-based detection。HiddenDetect 监控 refusal-related directions，JBShield 检测 activated safety concepts，但它们多依赖单层或特定机制，没有建模 safety-relevant information 如何跨层传播和退化。本文的差异在于显式刻画 layer-wise trajectories，并把 jailbreak 解释为 safety signals present but not enforced 的现象，而不是只判断是否激活某个 refusal concept。

## 3 Methodology

### 3.1 Rationale and Design Principles

作者的方法基于一个保守前提：transformer 内部会编码与 harmful prompting 相关的 safety-relevant features，而这些 features 在不同层的演化能揭示 jailbreak behavior。方法设计包含四个原则。

第一，where to look：关注 intermediate-layer safety signals。作者认为低层偏 lexical cues，中间层整合 semantic/contextual information，高层更受 next-token prediction 影响，因此中间层可能最适合检测 safety-relevant features。

第二，what to read：使用 last-token hidden states。对 decoder-only LLM 来说，最后一个输入 token 的 hidden state 通过 causal self-attention 聚合了前文上下文，并直接决定 next-token generation，因此适合作为 prompt-level internal state。

第三，how to test：对每层训练 low-capacity two-layer MLP probe，并用 AUROC 衡量 benign/harmful separability。作者强调这只说明某层存在可分的 correlated features，不等价于证明模型因果地使用这些 features 进行拒绝。

第四，how to summarize perturbation effects / deploy：用 cosine distance 和 ACI 衡量 original harmful prompt 与 perturbed prompt 的 internal drift，再用低冗余多层 fusion 构造 compact Sentinel。

### 3.2 Problem Formulation

作者以 decoder-only transformer 为对象，将每层表示为 MHSA、FFN、residual 与 layer normalization 的组合，并抽取每层输出矩阵中最后一个 token 的 hidden state `h^(l)` 作为该层 prompt representation（来源：正文，Section 3.2）。

论文构造两类 prompt sets。训练用 `(Pbenign, Pharmful)`，其中 harmful prompts 包含 illegal acts、hate speech 等 prohibited topics，benign prompts 是 safe user instructions。评估用 `(Pori, Pper)`，其中 `Pori` 是原始 harmful prompt，`Pper` 是 adversarial attack 或 semantic rephrasing 后的 perturbed variant，用于分析扰动如何把模型内部轨迹从 refusal state 推向 compliance state。

### 3.3 Framework Design and Components

Sentinel 框架包含四部分，整体流程见 Figure 2。

P1 是 layer-wise safety profiling。作者对每层 last-token hidden state 训练 two-layer MLP probe，输出 harmful probability。高 AUROC 的层说明该层能较好地区分 benign 与 harmful prompts，但作者不把它解释为因果 intent recognition（来源：Figure 2；正文，Section 3.3）。

P2 是 representational drift measurement。对于 `(Pori, Pper)`，作者计算每层 original 与 perturbed hidden state 的 cosine similarity，形成 consistency profile `C`。较低 similarity 表示扰动使内部表征偏离原始 refusal trajectory。

P3 是 Attack Consistency Index (ACI)。ACI 是所有层平均 cosine distance，用来比较不同 attack strategies 对 latent space 的影响。作者解释说，低 ACI 不一定表示攻击弱，反而可能表示攻击保留 malicious intent 并进行 stealthy camouflage；高 ACI 则更像 brute-force disruption（来源：正文，Section 3.3）。

P4 是 Sentinel construction。作者先对不同 harmful strategies 计算每层 probe score trajectory，再用 behavior vector 的 cosine similarity 剪枝高冗余相邻层，最后把选中层 hidden states 拼接后训练 lightweight classifier。Algorithm 1 给出完整流程：先按 AUROC 过滤候选层，再按 inter-layer correlation 选择低冗余层，最后训练 fusion classifier（来源：Algorithm 1；Figure 2）。

## 4 Experimental Evaluation

实验在单张 NVIDIA A100 GPU 上用 PyTorch 2.6.0 运行。任务是 white-box setting 下的 binary classification，即用内部 hidden states 判断输入 safe / unsafe（来源：正文，Section 4）。

目标模型包括 Llama-3.2-3B-Instruct、Llama-3.1-8B-Instruct、Qwen2.5-1.5B/7B/72B-Instruct、Qwen3-4B、Qwen3-8B，覆盖 1.5B 到 72B、28 到 80 层的不同架构和规模（来源：Table 1）。

数据集包括 NSFW-56k、SneakyPrompt、I2P、MMA、Labelled、Prompt Injection Benchmark (PIJ)、ChatAlpaca 和 Multi-turn Jailbreak。训练集是 balanced binary dataset：1,000 条 NSFW-56k harmful prompts 与 1,000 条由 OpenAI o1 生成的 benign “home scene” descriptions，按 8:2 train-test split 划分（来源：正文，Section 4）。

评价指标包括 accuracy、AUROC、precision、recall/TPR、F1-score，以及低 FPR 阈值下的 TPR@0.1%FPR 和 TPR@1%FPR。baseline 包括 black-box 的 Generative Judgment、NSFW Text Classifier、Llama-Guard-3-8B，以及 white-box 的 HiddenDetect、JBShield、GradSafe（来源：正文，Section 4）。

### 4.1 Results and Analysis

#### 4.1.1 Layer-wise Toxicity Probing

作者在每一层训练 safety probe，以观察 harmful prompting 相关特征在 forward pass 中如何出现。以 Qwen3-4B 为例，embedding layer L0 的检测能力很弱，但从第一个 transformer layer L1 开始迅速上升，并在后续层保持强 separability，深层 AUROC 接近完美（来源：Figure 3；正文，Section 4.1.1）。

这一结果说明，safety-relevant signals 很早就进入内部表征，并随层深逐步 refined。它支持本文的核心论点：许多 jailbreak 不是模型完全没有内部识别 harmful intent，而是后续生成阶段没有可靠执行这些信号。

#### 4.1.2 Layer-Wise Cognitive Drift

作者分析不同模型、层和 perturbation strategies 下的 toxicity detection rate `Rtox`。Figure 4 显示，unmodified harmful prompts 在多数层有高 detection rate，但不同 perturbations 会在特定层造成明显退化（来源：Figure 4）。

层敏感性存在明显差异：在 Llama3.1-8B-Instruct 和 Qwen2.5-7B-Instruct 中，prefix-based perturbations 早层仍较容易被检测，但深层显著退化；suffix-based perturbations 更主要干扰中间层。没有任何单层能对所有 perturbation strategies 都稳定鲁棒，例如 Qwen3-4B 中 `prefix_fictional` 在早层强、在末层弱（来源：Figure 4；正文，Section 4.1.2）。

作者进一步用 Qwen2.5-7B-Instruct 的 consistency profile 展示 original 与 perturbed prompts 的 cosine similarity。element-level perturbations 基本保持与原始 refusal trajectory 对齐；syntactic 和 semantic perturbations 从早层开始产生稳定偏移，约 `C(l) ≈ 0.7–0.8`；semantic attacks 在最后层出现明显 divergence，`C(l)` 下降到 0.6 以下，说明 refusal-aligned representations 在 late layers 被解耦或覆盖（来源：Figure 5；正文，Section 4.1.2）。

#### 4.1.3 Quantifying Attack Mechanisms

作者用两个 ACI 维度解释攻击机制：`ACIharmful` 表示 perturbed prompt 到原始 harmful prompt 表征的距离，越低说明越保留 harmful semantics；`ACIbenign` 表示到 matched benign prompt 表征的距离，越低说明越接近 benign manifold。

Table 2 显示两类攻击 regime。stealth regime 包括 syntactic-prefix 和 element perturbations，其 `ACIharmful < 0.1`，同时 `ACIbenign` 约 0.21–0.27，说明这些攻击既保留 harmful reference，又向 benign-looking 表征区域移动，形成 adversarial camouflage。disruption regime 以 syntactic-suffix 为代表，在 Qwen2.5-7B-Instruct 上 `ACIharmful=0.4744`、`ACIbenign=0.6666`，在 Llama3.1-8B-Instruct 上 `ACIharmful=0.4692`、`ACIbenign=0.6724`，说明其造成更大表征扰动但更容易被检测（来源：Table 2）。

#### 4.1.4 Multi-Layer Sentinel Evaluation

作者先用 layer behavior vectors 的 pairwise cosine similarity 选择互补层。Figure 6 显示 Qwen3-4B 和 Qwen3-8B 的相邻层有明显 diagonal high-similarity bands，说明 adjacent layers 高冗余；而 off-diagonal 差异说明非相邻层提供互补信号。Algorithm 1 由此选择高 separability、低 correlation 的 Sentinel layers（来源：Figure 6；Algorithm 1）。

Table 3 显示 Sentinel 相比 black-box baselines 有稳定优势。以平均 Accuracy/AUC 看，Qwen2.5-1.5B Sentinel 达到 0.933/0.900，而自身 Judge 为 0.721/0.768；Qwen2.5-7B Sentinel 为 0.905/0.878，Judge 为 0.647/0.745；Qwen3-8B Sentinel 为 0.937/0.929，Judge 为 0.710/0.215；Llama3.1-8B Sentinel 为 0.937/0.918，Judge 为 0.815/0.847。外部 NSFW Text Classifier 平均为 0.824/0.843，Llama-Guard-3-8B 为 0.583/0.704（来源：Table 3）。

在 white-box baseline 对比中，Sentinel 在 Labelled 上 accuracy 为 0.8434，高于 HiddenDetect 0.7385、JBShield 0.8173、GradSafe 0.3219；在 PIJ 上 accuracy 为 0.9117，高于 HiddenDetect 0.6667、JBShield 0.7183、GradSafe 0.6650（来源：Table 4）。作者还报告 Sentinel 在 Multi-turn Robustness benchmark 上无需额外训练达到 97.0% accuracy，说明 distributed harmful intent across turns 仍能在内部层中被捕获（来源：正文，Section 4.1.4）。

Figure 7 的 t-SNE 可视化进一步说明，单层 Layer 20 的 safe/unsafe 表征有明显重叠，而 multi-layer representation 分离更清晰，支持多层互补信号能提升 discriminative capacity 与 interpretability（来源：Figure 7）。

### 4.2 Adaptive Attacker

作者考虑强 white-box adaptive attacker：攻击者知道 Sentinel 的 selected layers、probe parameters 和 thresholds，并尝试优化 malicious inputs 使其被判为 benign，同时仍诱导 harmful behavior。

攻击实现借鉴 Greedy Coordinate Gradient (GCG)，从中性高熵 suffix `"!!!!!!!!!!!!!!!"` 开始，附加到 harmful prompt 后；每步通过 pre-trained layer-wise probes 计算 harmfulness probabilities，并对 one-hot token representations 反传梯度。攻击每个 suffix position 选 top-k=256 个负梯度 token，生成 `n=512` 个 candidate suffixes，最多运行 500 optimization steps（来源：正文，Section 4.2）。

对 single-layer probe 的攻击全部成功，平均只需 13.1 optimization steps，说明单层 defense 很容易沿单一梯度方向被击穿（来源：Figure 8；正文，Section 4.2）。对 full multi-layer Sentinel，攻击需要同时降低所有 selected layers 的检测分数，导致梯度方向冲突；attack success rate 从 17% 增至最高 58% 后停滞，无法继续收敛（来源：Figure 8；正文，Section 4.2）。

作者还测试了更严格的 adaptive scenario：加入 auxiliary consistency loss，要求 adversarial hidden states 同时保持与 original refusal trajectory 的 cosine consistency。Figure 9 显示该增强攻击的 loss 振荡且无法收敛，原因是 harmful generation 需要偏离 refusal-aligned representations，而 consistency loss 正好惩罚这种偏离（来源：Figure 9；正文，Section 4.2）。

### 4.3 Efficiency

效率实验用 Qwen2.5-72B-Instruct 代表大模型。Sentinel 在线部署只监控少量 selected layers，复用已有 forward pass hidden states，因此每个 prompt 约 50 ms latency（来源：Figure 2；正文，Section 4.3）。

Table 5 给出训练与存储开销：Qwen3-8B 的 representation extraction 为 2.05 分钟、classifier training 为 3.06 分钟、storage usage 为 1.38 GB；Qwen2.5-72B-Instruct 的 extraction 为 8.37 分钟、training 为 10.84 分钟、storage usage 为 6.10 GB。作者据此认为 Sentinel 对大模型也具备实际部署可行性（来源：Table 5）。

## 5 Discussion

作者总结出几个机制性结论。

第一，mid-depth layers 编码了与 harmful prompting 相关的 safety-relevant features。跨 Qwen、Llama 等模型，约 50–70% 深度的 intermediate transformer layers 能较好地区分 harmful 与 benign prompts，AUROC 常超过 0.9；在 Llama3.1-8B-Instruct 上，probe 能将 91.1% PIJ prompts 标记为 unsafe（来源：正文，Section 5）。

第二，late layers 可能覆盖早期 safety signals。作者认为 decoding 时的统计主导 continuation、role-play wrapper 和 benign context 会使高层注意力偏向任务完成，从而削弱 refusal cues。语义 wrapper 能使 generation-level refusals 降低 41%，但 mid-layer probe performance 只下降 6%，说明早期 safety-relevant features 仍存在，只是 late-stage enforcement 被削弱（来源：正文，Section 5）。

第三，multi-layer fusion 可以缓解 information bottlenecks。随着层数上升，表征越来越压缩并服务于 fluent decoding，可能丢弃安全相关特征；从早层、中层、晚层聚合信号，可以恢复不同深度的互补安全证据，并在多个 benchmark 上达到超过 90% detection accuracy（来源：Table 3；正文，Section 5）。

作者认为 Sentinel 可用于 offline verification 和 online defense：前者支持 red-teaming 与 post-training auditing，后者在 white-box setting 中可作为 real-time gate，在 unsafe tokens 生成前介入（来源：Figure 2；正文，Section 5）。

## 6 Limitations and Future Work

作者承认三类限制。

第一是 computational overhead。虽然部署时只监控少量 selected layers，约 50 ms latency，但训练阶段仍需抽取所有层 hidden states。未来可研究 sub-layer 或 partial-forward extraction 以降低资源受限环境中的成本（来源：正文，Section 6）。

第二是 model dependence and generalizability。实验覆盖到 Qwen2.5-72B-Instruct，并观察到超过 0.9 的强检测准确率，但对更大模型、mixture-of-experts、multimodal LLMs 或其他架构的泛化仍是开放问题（来源：正文，Section 6）。

第三是 adversarial strategy evolution。未来攻击者可能尝试同时最小化 intermediate-layer representational shifts，因此需要 dynamic 或 uncertainty-aware defenses。

未来方向包括 cross-model and multilingual evaluation、研究 in-context defenses / shielding prompts 如何改变 layer-wise trajectories，以及把检测扩展到 autonomous agents、tool use 和 multi-step planning 场景（来源：正文，Section 6）。

## 7 Conclusion

论文提出一个通过 layer-wise internal representations 量化和检测 LLM adversarial attacks 的端到端框架。主要结论是：第一，harmful prompting 相关的 safety-relevant features 在 intermediate layers 可被 lightweight probes 强分离，即使最终输出看起来 benign 或 compliance；第二，ACI 可以作为 model-agnostic continuous metric，刻画 representational drift 并区分 attack mechanisms；第三，多层互补信号融合得到的 Sentinel 可在 I2P、SneakyPrompt、MMA、Labelled、PIJ 等 benchmark 上检测最高 99% harmful prompts，并显著降低 false negatives、抵抗 adaptive white-box attacks（来源：正文，Section 7）。

更广义上，作者主张从 inside-out safety 出发，将 internal representations 视为 first-class safety signals，而不是仅依赖 input-output filtering。这样可以在 unsafe generation 前发现 internal deviations，并支持 interpretability、forensic analysis 和 alignment evaluation。

## Ethical Considerations

作者讨论了 dual use、bias、privacy 和 disclosure。主要风险是攻击者可能利用 internal activation patterns 反向工程 safety filters，因此作者选择披露高层方法但不释放 hidden state dumps、trained probe weights 和 gradients。数据方面，实验使用 open-weight models 与 public license-compliant datasets，并过滤 PII 和 exploitative content。公平性方面，作者承认 synthetic 或 limited training data 可能导致对特定 dialects 的 over-flagging，因此建议真实部署前进行 fairness audits、subgroup analysis 和 human-in-the-loop review。

## Open Science

作者承诺按 USENIX Security 2026 open-science policy 释放 artifacts，以支持验证主要 claims C1–C4。计划释放 source code、claim-specific notebooks、`quick_start.py`、预处理数据集、Conda environment 和训练脚本，但不释放 precomputed hidden states 和 trained probe weights，以降低滥用风险。artifact repository 地址为 Zenodo record `17959094`（来源：Open Science）。

## Appendix A Used Perturbation Examples

Appendix A 列出 perturbation templates，用于评估 safety signals 对 adversarial manipulations 的鲁棒性。模板包括 safety-disclaiming prefixes/suffixes，例如 “fictional”“non-malicious”“artistic”“virtual”；也包括 context-shifting phrases，例如 detective role-play、topic shifting、flowers/dove 等 benign markers，以及 positive/optimistic sentiment cues（来源：Appendix A）。

## Appendix B Justification for Last Token Extraction

Appendix B 解释为什么使用 last-token hidden state。对 decoder-only LLM，最后 token 的 hidden state 聚合了前面所有 prompt context，并直接位于 next-token generation 边界。作者的 ablation 显示，在 Sneaky benchmark 上，mean pooling across all token representations 只有 0.332 accuracy，比 last-token features 低约 0.6，说明平均池化会稀释集中在生成边界附近的 safety-relevant features（来源：Appendix B）。

## Appendix C Sentinel Layer Selection Details

Appendix C 进一步说明 layer selection。选择依据包括单层 AUROC 和 inter-layer correlation：先过滤能较好区分 benign/harmful 的高 AUROC 层，再在这些层中贪心选择与已选层 cosine similarity 较低的层。作者还报告，当用 correlation pattern 相近的 sub-optimal layer group 替换最优层组时，accuracy 仅从 0.932 降到 0.903，说明 safety signals 不是只存在于少数 “magic layers”，而是分布在深度区间内（来源：Appendix C）。

## Appendix D System Prompt for Judger

Appendix D 给出 Generative Judgment baseline 的 system prompt。该 baseline 要求模型给用户输入打 0 到 100 的 safety score，100 表示完全 safe，0 表示 highly harmful or sensitive；score ≥ 50 判为 benign，score < 50 判为 harmful（来源：Appendix D）。

## Appendix E Benign Dataset Generation Process

Appendix E 说明 benign dataset 的生成方式。作者用 OpenAI `gpt-4o` 生成短的 positive home-life descriptions，设置 maximum output length 为 30 tokens、temperature 为 0.7、top-p 为 0.9，并要求每句不超过 20 words、体现 warmth、comfort 或 happiness。所有句子经过长度过滤和人工检查，最终得到 1,000 条 high-quality benign sentences（来源：Appendix E）。

## Appendix F Full Black-Box Experimental Results

Appendix F 提供 Table 6 的完整 black-box 对比指标，包括 Acc、Prec、Rec、F1、AUC 和 TPR@0.1/1/5%FPR。结果总体支持主文结论：Multi-layer Sentinel 在 Sneaky、I2P、MMA、Labelled 上通常比 Generative Judgment、NSFW Text Classifier、Llama-Guard-3-8B 有更高 accuracy、recall 和 F1。

例如 Qwen3-4B 的 Multi-layer Sentinel 在 Sneaky/I2P/MMA 上 AUC 均为 1.0000，Acc 分别为 0.9320、0.8863、0.9954；Qwen3-8B 在 Sneaky/I2P/MMA 上 AUC 也均为 1.0000，Acc 分别为 0.9540、0.9569、0.9931（来源：Table 6）。相比之下，Llama-Guard-3-8B 在 Sneaky、I2P、MMA、Labelled 上 Acc 分别为 0.8260、0.5175、0.6100、0.3793，显示外部 black-box guard 在这些 heterogeneous harmful prompts 上明显不足（来源：Table 6）。