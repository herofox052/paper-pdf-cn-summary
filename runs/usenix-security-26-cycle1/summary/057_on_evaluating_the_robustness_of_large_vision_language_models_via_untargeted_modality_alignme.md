## 总体概括

这篇文章的大致领域是 Large Vision-Language Models (LVLMs) 的黑盒对抗鲁棒性评估，重点关注 transferable、untargeted adversarial attack。

它要解决的问题是：现有 LVLM 黑盒攻击大多采用 targeted attack，只主要扰动 visual encoder，忽略了 LVLM 的核心 “visual encoding → modality alignment → multimodal inference” 流水线中 modality alignment 阶段的脆弱性，因此对先进 LVLM 的真实黑盒鲁棒性评估不足。

研究动机是：LVLM 已被用于 GUI agents、autonomous driving、embodied robotics 等场景，但 adversarial examples 能显著破坏其输出，甚至已有工作显示可使 LVLM-based autonomous vehicles 的 route completion rate 降低 61.11%（来源：正文，Section 1）。

作者提出 Modality Alignment Breaking Attack (MABA)，一种 untargeted black-box transferable attack。MABA 同时攻击 visual encoding 和 modality alignment 两个阶段：用 Discriminative Feature Suppression (DFS) 显式压制 visual encoder 中 high-frequency components 的 top-k singular values；用 Mutual-Information-Aware (MIA) projector 在 surrogate model 中构造统计意义上的 surrogate adapter，从而在 modality-aligned representation space 中优化扰动（来源：Figure 2，Section 4）。

重要成果包括：MABA 在 image captioning 上导致 semantic metrics 平均下降 58.37%，在 VQA 上导致 accuracy 平均下降 31.63%（来源：正文，Abstract；Section 7）。在 7 个 open-source LVLM 上，MABA 在 IC 与 VQA 任务中均优于 AttackVLM-ii、AnyAttack、FOA 等 baseline（来源：Table 1，Table 2）。在 commercial LVLMs GPT-5、Claude-4.5、Gemini2.5-Pro 上，MABA 也能显著降低 IC 的 GPTScore 和 VQA accuracy（来源：Table 4）。

## 1. Introduction

作者指出，LVLM 通过将 visual encoder 的 representation space 对齐到 Large Language Model 的 representation space，取得了强大的 multimodal understanding 与 reasoning 能力。但 LVLM 继承了 visual modality 的 adversarial vulnerability，黑盒场景下攻击者通常无法访问目标模型参数，因此 transfer-based black-box robustness evaluation 更贴近现实部署风险。

现有 black-box LVLM attacks 多采用 targeted attack paradigm：用 CLIP ViT 等 surrogate visual encoder，使 adversarial image embedding 靠近 target image 或 target caption embedding（来源：Figure 1）。这种方式有两个局限：一是 target choice 会限制攻击强度和优化方向；二是它只关注 visual encoding，忽略 LVLM 中 adapter 执行的 modality alignment。作者认为，一个更强的 untargeted attack 应该破坏 visual semantics 本身，并同时扰乱 visual-textual alignment。

MABA 的核心贡献有三点：第一，作者发现 transferable attacks 的关键机制之一是压制 victim LVLM visual encoder 中的 discriminative features；第二，提出 MIA projector，在黑盒条件下模拟 LVLM adapter，用 mutual information 捕获 cross-modal statistical dependencies；第三，在多种 LVLM families 上验证 MABA 达到 state-of-the-art attack performance，并据此分析 model scale、trainable modules、model capability 对鲁棒性的影响（来源：正文，Section 1）。

## 2. Related Work

### 2.1 Large Vision Language Models

作者将典型 LVLM 拆解为三个组件：visual encoder、adapter、large language model (LLM)，对应 Visual Encoding、Modality Alignment、Multimodal Inference 三个阶段。visual encoder 通常是 CLIP 等 VLP 模型预训练的 ViT；adapter 将 visual representations 投影到 LLM-compatible space；LLM 再执行 multimodal reasoning 与 generation（来源：正文，Section 2.1）。

早期 Flamingo、BLIP-2 等采用 frozen vision encoder 与 frozen LLM，通过 lightweight trainable adapters 桥接；MiniGPT-4、LLaVA、InstructBLIP 引入 visual instruction tuning；LLaVA-OneVision、Phi-4 Multimodal、QwenVL2.5 等进一步 unfreeze modules，并引入 multi-image/video data；MiniCPM-o、Qwen2.5-Omni、Baichuan-Omni-1.5 扩展到 audio modality；InternVL3 使用 naive multimodal training paradigm，使不同模态 token 在全训练过程中混合（来源：正文，Section 2.1）。

### 2.2 Adversarial Attacks on LVLMs

作者回顾了从 VLP 模型到 LVLM 的 adversarial attacks。VLP 攻击强调 text supervision、multiple prompts、dynamic data augmentation 和 semantic alignment。LVLM 攻击方面，AttackVLM、AnyAttack、FOA 等主要沿用 targeted paradigm，通过 target image/caption 或 fine-grained patch-level alignment 提升 transferability（来源：正文，Section 2.2）。

作者指出，尚无工作系统地用 untargeted attacks 评估 LVLM 的 black-box robustness；同时，现有方法主要扰乱 visual encoding phase，而 modality alignment phase 的 vulnerability 仍缺乏探索。

## 3. Preliminary

### 3.1 Mutual Information Neural Estimation

作者介绍 mutual information (MI) 作为衡量两个随机变量 statistical dependence 的信息论工具。MI 越高，说明一个变量对另一个变量提供的信息越多。由于高维变量的 MI 直接计算困难，作者采用 Donsker–Varadhan (DV) variational representation，将 MI 估计转化为优化 measurable scoring function 的问题（来源：正文，Section 3.1）。

这一部分为后续 MIA projector 提供理论基础：通过 neural estimator 学习 visual embeddings 与 textual embeddings 之间的 mutual information，可在 surrogate model 中学习 modality-aligned subspace。

### 3.2 LVLMs

作者形式化 LVLM：给定 image-text pairs `D = {(x, y)}`，LVLM `V(·)` 接收图像 `x` 与 query prompt `q`，输出 textual prediction `ypred`。如果 `ypred` 与 ground-truth text `y` 在语义上 consistent，则认为视觉输入与文本输出匹配成功（来源：正文，Section 3.2）。

### 3.3 Threat Model

攻击场景是 transfer-based black-box untargeted adversarial attack。攻击者只能访问本地 surrogate model `S = (f, g)`，其中 `f` 是 visual encoder，`g` 是 textual encoder；不能访问 target LVLM `V` 的 architecture 或 parameters，也不在攻击过程中查询目标模型（来源：正文，Section 3.3）。

攻击目标是构造 `xadv = x + δ`，满足 `||δ||∞ ≤ ε`，使目标 LVLM 输出与原图 ground-truth text 不再 semantically consistent。基本优化目标是最大化 adversarial image visual embedding 与 reference caption textual embedding 之间的 cosine distance（来源：正文，Section 3.3）。

## 4. MABA: Modality Alignment Breaking Attack

MABA 包含两个核心模块：Discriminative Feature Suppression (DFS) 和 Mutual-Information-Aware (MIA) Projector Training Module。整体流程分为 preparation stage、adversarial example generation stage、testing/black-box attack stage（来源：Figure 2）。

### 4.1 Design Overview

DFS module 针对 visual encoding phase。作者基于 ViT spectral analysis：ViT 深层 self-attention 具有 low-pass filtering 倾向，高频成分 High-frequency Components (HCs) 携带 discriminative features。作者发现 black-box adversarial attacks 倾向于压制 HCs 的 top-k singular values，并把能量重新分布到后续 singular values；DFS 显式强化这一现象，以提升跨模型 transferability（来源：Figure 2，Section 4.1）。

MIA Projector Training Module 针对 modality alignment phase。由于 victim LVLM adapter 在黑盒条件下不可见，作者用 contrastive multimodal learning 与 mutual information 思路，在 surrogate visual/textual embeddings 上训练一个 projector，使其学习 visual-textual statistical dependencies，从而作为 surrogate adapter 使用（来源：Figure 2，Section 4.1）。

### 4.2 Discriminative Feature Suppression

对于 visual encoder 中第 `l` 层表示 `zl`，作者将其分解为 Direct Component (DC) 和 High-frequency Component (HC)。DC 是 token 平均后的全局低频信息，HC 保留局部 texture 等区分性高频信息（来源：正文，Section 4.2）。

作者对 `HC[zl]` 做 SVD，用 singular values 衡量 discriminative feature directions 的强度。DFS loss 通过最小化多个中间层中 top-k singular values 来削弱原图最显著的 discriminative cues，使 adversarial perturbation 在 representation 中占据主导（来源：正文，Section 4.2）。

### 4.3 Mutual Information-aware Projector

MIA projector 的目标是在 surrogate model 中构造 modality-aligned representation subspace。给定 visual embedding `f(x)` 与 textual embedding `g(y)`，作者学习 slicing matrices，将二者投影到共同的 `dk`-dimensional subspace，并最大化投影后 embeddings 的 max-sliced mutual information (mSMI)（来源：正文，Section 4.3）。

实际训练中，作者采用 DV formulation 的 neural estimator，并令 visual/textual projection matrices `A = B`，最终得到单一 MIA projector `A`。这个 projector 被解释为在黑盒条件下模拟 LVLM adapter 的统计替代模块（来源：正文，Section 4.3）。

### 4.4 Adversarial Example Generation

训练好 MIA projector 后，作者将原始 adversarial objective 改写为 projected adversarial loss：在 MIA projector 投影后的 modality-aligned space 中最大化 adversarial image embedding 与 reference caption embedding 的 cosine distance（来源：正文，Section 4.4）。

最终目标为 `Lfinal = Lproj-adv + λ · Lspec`，其中 `Lproj-adv` 负责破坏 modality alignment，`Lspec` 负责压制 discriminative visual features，`λ` 控制二者权重（来源：正文，Section 4.4）。

## 5. Experiment

作者围绕三个问题评估 MABA：先进 LVLM 是否能抵抗 MABA；哪些模型内在因素影响鲁棒性；MABA 的有效性机制与超参数敏感性是什么（来源：正文，Section 5）。

### 5.1 Experimental Setup

任务包括 Image Captioning (IC) 和 Visual Question Answering (VQA)。数据使用 MSCOCO Karpathy test split 随机抽取 1,000 张图像，对应 VQAv2 中 5,162 个问题、65 个 question types 和 3 个 answer types，并使用 MSCOCO Captions 的 reference captions（来源：正文，Section 5.1）。

评估模型覆盖 BLIP-2 family、MiniGPT4、LLaVA-OneVision、Phi4-Multimodal、QwenVL2.5、MiniCPM-o-2.6、InternVL3。所有目标 LVLM 都避免使用与 surrogate model 相同的 ViT backbone（来源：正文，Section 5.1）。

攻击设置为 `ℓ∞` constraint，`ε = 16/255`；iterative optimization 使用 30 steps，step size 为 `3/255`。MABA surrogate encoder 为 CLIP_ViT-L/14，visual/textual embedding dimensionalities 均为 768。DFS 使用 CLIP_ViT-L/14 的 layers 12-17，`k = 10`，`β = 2.5`。MIA projector 的 projected embedding dimension 为 `dk = 676`，即原 embedding space 的 87.5%，训练 100 epochs，Adam 初始学习率 `2 × 10^-4`，每 40 epochs 衰减 0.1，`λ = 0.36`（来源：正文，Section 5.1）。

Baselines 包括 AttackVLM-ii、AnyAttack、FOA。IC metrics 包括 BLEU-1、BLEU-4、METEOR、ROUGE-L、CIDEr、SPICE 和 GPTScore；GPTScore 范围 0 到 1，并进一步划分为 SD@1 到 SD@4 四类 semantic deviation。VQA 使用 official VQA accuracy formula（来源：正文，Section 5.1）。

### 5.2 Transferability across LVLMs

作者在 IC 与 VQA 上验证 MABA 的 transferability，结果显示 MABA 能显著降低多种 state-of-the-art LVLM 的性能。

#### 5.2.1 Results on IC Tasks

在 IC 任务中，MABA 在所有评估 LVLM 和所有 metrics 上造成最大退化。即使在最鲁棒的 BLIP2-OPT6.7B-MSCOCO 上，MABA 也将 CIDEr 从 150.81 降到 99.98，而 FOA 为 125.61；在 QwenVL2.5-7B 上，GPTScore 从 80.47 降到 26.88（来源：Table 1）。

Semantic Deviation 分析显示，clean images 中超过 95% 落在 SD@1 和 SD@2；MABA 使 SD@3 与 SD@4 的平均累计比例达到 55.30%，显著高于 FOA 的 36.87%。这说明 MABA 更容易产生严重语义漂移或语义扭曲（来源：Figure 4，正文 Section 5.2.1）。具体例子中，baseline attacks 主要造成轻微偏差，而 MABA 会生成与原图根本矛盾的 caption（来源：Figure 3）。

#### 5.2.2 Results on VQA Task

VQA 任务比 IC 稍更鲁棒，但 MABA 仍在所有 LVLM 上造成最强 accuracy degradation。LLaVA-OneVision-7B 在 MABA 下从 81.47% 降到 60.22%；QwenVL2.5-7B 从 81.04% 降到 52.37%；InternVL3-8B 从 79.54% 降到 54.17%（来源：Table 2）。

按 answer type 分析，MABA 下 “yes/no” 仍有 68.73% accuracy，表现最鲁棒；“number” 降到 35.05%，因为其依赖细粒度视觉特征；“other” 从 67.07% 降到 37.60%，整体退化最大（来源：Table 3）。按 question type 分析，MABA 使 65 个 VQAv2 question types 中 32 个的平均 accuracy 低于 50%（来源：正文，Section 5.2.2）。

#### 5.2.3 Results on Commercial LVLMs

作者在 GPT-5、Claude-4.5、Gemini2.5-Pro 上测试 MABA。IC 中，GPT-5 的 GPTScore 从 84.49 降到 42.13，Claude-4.5 从 81.29 降到 43.99，Gemini2.5-Pro 从 84.95 降到 39.11。VQA 中，GPT-5 accuracy 从 80.88 降到 62.23，Claude-4.5 从 72.41 降到 61.38，Gemini2.5-Pro 从 79.71 降到 57.90（来源：Table 4）。

#### 5.2.4 Results on Robust LVLMs

作者评估 Robust-CLIP 和 Robust-LLaVA-G。adversarial fine-tuning 能显著缓解 MABA，但会牺牲 clean performance。例如 IC 中 LLaVA-OneVision-7B clean GPTScore 为 81.97，MABA 下为 43.02；Robust-CLIP clean 为 68.52，MABA 下为 62.62；Robust-LLaVA-G clean 为 68.59，MABA 下为 66.86（来源：Table 5）。VQA 中也有类似趋势，鲁棒模型 clean accuracy 较低但 MABA 后下降较小（来源：Table 5）。

### 5.3 Factors Influencing the Robustness

作者用 MABA 作为评估工具，分析影响 LVLM adversarial robustness 的模型因素。Table 6 汇总了各模型的 visual encoder、adapter、LLM 及其 frozen/trainable 状态（来源：Table 6）。

#### 5.3.1 LLM Scale vs. Visual Encoder Scale

实验覆盖 LLaVA-OneVision、QwenVL2.5、InternVL3 三个 family。结论是：当 visual encoder architecture 和 scale 固定时，增大 LLM scale 对 visual adversarial robustness 的帮助有限。例如 QwenVL2.5-3B 和 QwenVL2.5-72B 在 MABA 下 GPTScore 接近（来源：Figure 5）。

相比之下，visual encoder scale 增大更有助于鲁棒性。InternVL3 family 中，使用更大 visual encoder 的 InternVL3-38B/78B 比 1B-14B variants 表现出更强 robustness。作者解释为：视觉输入被 adversarial perturbation 污染后，LLM 只是忠实地基于错误 visual tokens 推理，因此扩大 LLM 难以修复视觉侧错误，而扩大 visual encoder 更有效（来源：Figure 5，正文 Section 5.3.1）。

#### 5.3.2 Number of Trainable Modules

作者比较 BLIP2 variants、MiniGPT4 和 InstructBLIP。BLIP2-OPT6.7B-MSCOCO 与 MiniGPT4-Vicuna13B 都使用 EVA-G visual encoder，但前者 jointly trains encoder and adapter，后者主要只训练 linear adapter，因此鲁棒性差异明显（来源：Table 6，Section 5.3.2）。

结果显示，可训练模块越多，LVLM robustness 趋向越强。MSCOCO-finetuned BLIP2 variants 相比只训练 adapter 的 pretrained versions，在 clean performance 和 MABA robustness 上都更好；InstructBLIP-Vicuna13B 也比 MiniGPT4-Vicuna13B 更稳健（来源：Figure 6）。作者据此认为，基于过少 trainable parameters/modules 获得的 vision-language knowledge 更容易受 adversarial perturbations 影响。

#### 5.3.3 Specialists vs. Generalists

作者指出 LVLM capability expansion 与 adversarial robustness 之间存在 trade-off。BLIP2-OPT6.7B-MSCOCO 因专门在 IC task 上 fine-tuned，在 IC 上特别鲁棒，但这种 specialization 可能损害其他任务表现（来源：Table 1，Section 5.3.3）。

类似地，LLaVA-OneVision-7B 专注于 single-image tasks，在 IC 和 VQA 上比一些学习 multi-image/video/generalist knowledge 的模型更鲁棒（来源：Table 1，Table 2）。作者将这种现象类比为 capability expansion 导致的 robustness forgetting。

### 5.4 Further Analysis

机制分析中，作者对不同 attack 下多个 visual encoders 的 HCs 做 SVD，观察 top 10 与 top 11-50 normalized singular values。所有攻击都会压制 top 10 singular values，且更强攻击压制更明显；rank 11-50 的 singular values 相对增加。MABA 的 DFS 显式放大这种 top discriminative features suppression，因此能提升跨 visual encoder 的 transferability（来源：Figure 7）。

超参数分析在 QwenVL2.5-7B 上进行。作者改变 suppressed singular values 的比例 `k` 从 0% 到 25%，以及 `β` 从 1.5 到 3.5。最佳攻击效果出现在 `k` 比例为 5%（对应 `k = 10`）且 `β = 2.5`；过大的 `β` 会使噪声过拟合 discriminative feature suppression，反而降低 semantic deviation 效果（来源：Figure 8）。

## 6. Limitation and Discussion

作者承认 MABA 对 commercial LVLMs 的效果弱于 open-source models。可能原因是 commercial models 的 multimodal architecture 与 alignment mechanism 更复杂，surrogate design 与真实模型存在 architectural gap。但 MABA 仍能造成明显性能下降，说明 mutual information-based surrogate alignment 能在一定程度上模拟 modality alignment（来源：Table 4，Section 6）。

对 robust LVLMs，MABA 的效果也受限。Robust-LLaVA 使用 adversarially trained visual encoder，并 unfreeze projector 做 joint fine-tuning，能增强 modality alignment 的鲁棒性。不过这种防御会带来 clean performance cost，如何平衡 clean performance 与 adversarial robustness 仍是未来方向（来源：Table 5，Section 6）。

作者还讨论了 surrogate architecture selection：MABA 在多种 ViT 结构上保持 transferability，MiniGPT-4 因 encoder 与 surrogate 主要差异在 depth 上，表现出最低鲁棒性；更高 architectural similarity 和更深 surrogate model 会进一步增强攻击迁移性（来源：正文，Section 6）。

最后，作者认为 MABA 理论上可扩展到 targeted adversarial attack，但需要改造 surrogate adapter construction，并对 DFS 的 energy redistribution 施加 targeted constraints；该方向留作未来工作（来源：正文，Section 6）。

## 7. Conclusion

论文提出 MABA，用于评估 LVLM 的 black-box untargeted adversarial robustness。MABA 同时扰乱 visual encoding 和 modality alignment 两个阶段，在先进 LVLM 上达到 state-of-the-art black-box attack performance。

总体结果显示，MABA 在 image captioning 上造成 semantic metrics 平均 58.37% drop，在 VQA 上造成 accuracy 平均 31.63% drop（来源：正文，Section 7）。作者进一步从 model selection、training、system design 三个角度提出构建更鲁棒 LVLM 的实践启示：扩大 visual encoder 比单纯扩大 LLM 更有效；unfreeze 更多模块并充分训练有助于鲁棒性；过度 generalist capability expansion 可能带来 robustness forgetting。

## A. Comparison with VLP attack

作者进一步在 Vision-Language Pretraining (VLP) models 的 Image-Text Retrieval (ITR) 任务上验证 MABA 对 modality alignment 的破坏能力。评估模型包括 CLIP、ALBEF、TCL；数据集包括 MSCOCO 和 Flickr30K。指标为 Attack Success Rate (ASR)，分别报告 Image-to-Text Retrieval@1 (IR@1) 和 Text-to-Image Retrieval@1 (TR@1)（来源：Appendix A，A.1）。

### A.1 Experiment setup

在 MSCOCO 上，作者随机选择 Karpathy test split 的 1,000 张图像；在 Flickr30K 上，使用标准 1,000-image test set。扰动设置仍为 `ε = 16/255`，30 steps，step size `3/255`。VLP 实验中 surrogate model 为 CLIP_ViT-B/16，visual/textual embedding dimensionalities 均为 512。DFS 选取 CLIP_ViT-B/16 的 layers 4-9，`k = 10`，`β = 2.5`；MIA projector dimension `dk = 448`，即原 embedding space 的 87.5%（来源：Appendix A.1）。

### A.2 Results on ITR Task

MABA 在 Flickr30K 和 MSCOCO 上的 ASR 总体优于 SGA、DRA、SA-AET。以 Flickr30K 为例，在 CLIP-CNNRes50 上，MABA 相比 SA-AET 在 TR@1 提升 +2.94%，IR@1 提升 +4.29%；在 TCL 上，TR@1 和 IR@1 分别提升 +9.70% 和 +5.71%。在 MSCOCO 上，MABA 相比 SAAET 平均提升 TR@1 +8.22%、IR@1 +5.29%（来源：Table 7，Appendix A.2）。

## B. Prompts

### B.1 Prompts for Tasks

IC 任务中，BLIP2-OPT6.7B-MSCOCO 使用默认 prompt “a photo of”；MiniGPT4-Vicuna13B 使用 “Describe this image in detail.”；其他模型使用短句 caption prompt。VQA 中，BLIP2-OPT6.7B-Pretrain 和 MiniGPT4-Vicuna13B 使用默认 question-answering format，其他模型要求用 word or short phrase 回答（来源：Appendix B.1）。

### B.2 Prompts for IC Evaluation

GPTScore 使用 GPT-4o 评估 generated captions 与 reference captions 的 semantic consistency，范围为 `[0, 1]`。评分维度包括 Main Objects 40%、Actions & Relationships 30%、Attributes 20%、Fluency 10%，并允许最多 ±0.1 的额外加减分（来源：Appendix B.2）。

### B.3 Prompts for VQA Evaluation

对于不能直接生成短答案的模型，作者用 GPT-4o-mini 计算 VQA accuracy，遵循 official VQA formula：`Accuracy = min(n/3, 1)`，其中 `n` 是与 generated answer 语义匹配的 human answers 数量（来源：Appendix B.3）。

## C. SD@k Scores across Evaluated LVLMs

Appendix C 给出各 LVLM 在不同攻击下的 SD@1 到 SD@4 分布。MABA 在多数模型上显著提高 SD@4。例如 MiniGPT4-Vicuna13B 的 SD@4 从 clean 的 2.21% 增至 MABA 的 68.52%；Phi4-Multimodal 增至 51.67%；QwenVL2.5-7B 增至 53.78%；InternVL3-8B 增至 52.02%（来源：Table 8）。

## D. Statistics based on VQA Question Types

Appendix D 按 question type 统计 MABA 下 VQA accuracy 区间。除 MiniGPT-4-Vicuna13B 和 BLIP2-Pretrain 外，InternVL3-8B 在 65 个 question types 中有 14 个落在 0-25%，39 个落在 25-50%，仅 1 个落在 75-100%；LLaVA-OneVision-7B 则有 5 个落在 0-25%，18 个落在 25-50%，16 个仍在 75-100%（来源：Table 9）。

## E. Mechanism Study of MIA Projector

作者进一步计算不同攻击下 CLIP_ViT-L/14、EVA-G、SigLIP-SO400M 的 average mSMI。结果显示，更强攻击会造成更大的 mSMI 下降，而 MABA 在所有评估 CLIP models 上都产生最大下降。这支持作者的解释：MIA projector 使 adversarial examples 在 modality-aligned subspace 中生成，从而更有效地破坏 visual-textual modality alignment（来源：Figure 9）。