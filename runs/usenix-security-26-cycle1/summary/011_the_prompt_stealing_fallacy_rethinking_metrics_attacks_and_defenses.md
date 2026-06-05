## 总体概括

这篇文章的大致领域是 Text-to-image (T2I) 模型中的 Prompt Stealing Attacks (PSAs) 与 prompt intellectual property (IP) 保护。

它要解决的问题是：现有 PSA 研究一方面使用了不够可靠的评估指标，例如 Semantic Image-Text Similarity (SITS)，另一方面高估了已有攻击对高价值 prompt modifiers 的恢复能力。作者认为，商业 prompt 的价值不只是让同一张图“看起来像”，还在于其可复用的 subject/modifier 结构和风格控制能力。

研究动机来自 prompt marketplace 的兴起：PromptBase、PromptHero、Promptrr 等平台使 prompts 成为可交易 IP；prompt engineering 市场在 2023 年约为 2.22 亿美元，并预计到 2030 年 CAGR 为 32.8%（来源：正文，Section 1）。

作者的核心方法包括三部分：第一，提出或采用更贴近 PSA 目标的指标 Style Similarity (SS) 和 Prompt Significance (PS)；第二，系统重评 soft prompt stealing 与 hard prompt stealing 的真实有效性；第三，提出新的黑盒攻击 PromptThief，以及两类防御 TokenGuard：adversarial-example-based active defense 和 feature-level watermarking passive defense。

重要成果包括：PromptThief 在 SD1.4 + Lexica in-distribution 设置下达到 SIIS 0.89、STS 0.69、PS 0.53、SS 0.63，优于所有 baseline，包括 white-box PSAs（来源：Table 2）。在 PromptBase/PromptHero commercial OOD 设置和 DALL·E cross-model 设置中，PromptThief 也取得最高或最强结果（来源：Table 3、Table 4）。防御方面，active adversarial defense 对自适应攻击鲁棒性有限，而 feature-level watermarking 在多种图像变换下保持较高 bit accuracy，例如 PromptThief watermark 在 None/Crop/Brightness/Contrast/JPEG/Combined 下分别为 0.89/0.77/0.87/0.88/0.89/0.87（来源：Table 12）。

## 1. Introduction

作者首先指出，Stable Diffusion、DALL-E、Midjourney 等 T2I 模型让自然语言 prompt 成为生成图像的核心接口。高质量 prompt 通常包含 subject 与 stylistic modifiers，创作成本高，因此在 prompt marketplace 中具有商业价值。

论文将现有 PSA 分为两类：soft prompt stealing 在 white-box 设置下恢复 latent semantic representations 并映射为 tokens，例如 PEZ、PH2P、Textual Inversion；hard prompt stealing 在 black-box 设置下直接根据生成图像恢复 human-readable prompt，例如 PSteal、DI-FT（来源：Table 1）。

作者认为现有工作存在两个根本问题：一是 SITS 等指标不能反映 stolen prompt 是否恢复了真正影响图像生成的高贡献 modifiers；二是已有攻击在 realistic black-box setting 下对高价值 token 的恢复能力不足。论文的四个贡献是：重构 PSA 评估指标，重评现有 PSA，提出 PromptThief，提出并评估 active/passive 两类防御。

## 2. Preliminaries and Related Work

### 2.1 Prompt Structure in T2I Models

T2I prompt 通常由两部分组成：subject 描述主要视觉对象，modifiers 描述布局、光照、风格、构图、艺术家风格等抽象属性。modifiers 往往用逗号分隔。作者强调 modifiers 对 prompt IP 尤其重要，因为它们决定图像的风格与可复用模板价值（来源：Figure 1）。

### 2.2 Cross Attention in T2I Models

论文解释 diffusion model 中 cross attention 如何把 prompt tokens 注入图像生成过程：U-Net 从 noisy latent image 提取 spatial features，CLIP text encoder 将 prompt 编码为 keys/values，cross attention map 衡量每个 token 对空间图像特征的影响。该机制为后续 token contribution 分析提供基础：某个 token 的 attention 与 value 表示越重要，它对最终图像的贡献越高（来源：Figure 2）。

### 2.3 Prompt Stealing Attack

Prompt stealing attack 的目标是从生成图像推断原始 prompt Pori。作者指出，soft PSAs 受 token discreteness 与高计算成本影响，很难精确恢复原 prompt；hard PSAs 如 PSteal 将任务建模为 large-vocabulary multi-label classification，但已有结果只恢复了 9.88% 的 prompt modifiers，说明忠实恢复 prompt 仍很困难（来源：正文，Section 2.3）。

## 3. Threat Model

攻击者目标包括三个方面：O1 Functionality，即 stolen prompt 与原 prompt 语义相近，且生成图像与原图相似；O2 Reusability，即替换 subject 后仍能生成风格一致的图像；O3 Efficiency，即在商业 T2I 模型中尽量减少 query 数。作者强调，只满足 O1 而不满足 O2 的攻击并没有真正恢复商业 prompt 的经济价值。

攻击者处于 practical black-box setting：不能访问 T2I 模型参数或结构，只能提交 text prompts 并观察生成图像；模型名称和 ground-truth image 通常在 marketplace 中公开。论文估计平均 prompt 价格为 3.99 美元，Midjourney 标准计划下每次 query 约 0.006 美元，因此预算内最多约 665 queries per target prompt（来源：正文，Section 3；Appendix A）。

防御者是 prompt engineer，知道自己的 Pori 和 Mori。active defense 目标是阻止攻击者恢复可生成相似图像的 prompt；passive defense 目标是追踪未授权 prompt 使用并完成 attribution。防御者可以在提交平台前修改 prompt 或 image，只要人类感知的输出意图不变。

## 4. Evaluation Metrics for PSAs

作者先审视已有 O1 指标：Semantic Text-Text Similarity (STS)、Semantic Image-Image Similarity (SIIS)、Semantic Image-Text Similarity (SITS)。他们认为 SITS 与 STS/SIIS 相关性很弱，因为 CLIP 的 text-image alignment 更偏向 tangible objects，而不是 style、lighting 等抽象 modifiers；在 Lexica 上的相关性实验显示 SITS 位于 “Poor Metrics Region”（来源：Figure 3）。

论文引入两个更合适的指标。Style Similarity (SS) 使用 Contrastive Style Descriptors (CSD) 衡量两张图的风格相似度，更关注 color、texture、artistic style 等细粒度风格信息。Prompt Significance (PS) 同时结合 STS 与归一化 SIIS，用于衡量 stolen prompt 对 stolen image 的有效贡献；作者认为 PS 比 SIIS/SS 分布范围更宽，更能区分 vanilla、hard、soft PSAs（来源：Figure 4）。

对 O2 Reusability，论文使用 SS 检查替换 subject 后风格是否保持一致。对 O3 Efficiency，论文使用 Query Efficiency (QE)，即攻击者对目标 T2I 模型发起的 query 数。

## 5. Limitation of Existing PSAs

论文在 Lexica 中随机采样 1000 个 prompt-image pairs，评估 soft PSAs（PH2P、PEZ、Textual Inversion）、hard PSAs（PSteal、DI-FT）以及 vanilla methods（BLIP、CLIP-IG、GPT-4o），指标包括 SIIS、STS、SS、PS（来源：正文，Section 5）。

### 5.1 Evaluation of Existing PSAs Success

作者的关键观察是：在 SIIS 和 SS 上，hard PSAs 与 vanilla methods 没有显著差异；soft PSAs 虽然有 white-box 访问权限，但只有 Textual Inversion 在 SS 上明显优于最佳 vanilla baseline，并且每个 prompt 需要超过 2000 queries，成本超过直接购买目标 prompt（来源：Figure 4；Table 6）。

在 STS 上，PSteal 和 DI-FT 等 black-box PSAs 优于 vanilla methods，说明它们能恢复更多语义相近 tokens。但这些 STS 提升没有转化为 SIIS 和 SS 提升，因此作者认为恢复到的大多是低价值或对图像生成影响较小的 tokens（来源：Figure 4）。

### 5.2 Why Existing PSAs Fail

white-box PSAs 失败的原因是优化目标错配：PH2P 和 PEZ 先优化 embedding，再恢复 discrete prompt tokens，但 embedding 距离小并不保证语义一致或 prompt 可读性一致。此外 diffusion 反向生成中的随机噪声 zt′ 与原始噪声 zt 不同，进一步放大重建误差（来源：正文，Section 5.2）。

black-box PSAs 失败的原因是 “image → embedding → text” pipeline 信息损失严重。BLIP、CLIP-IG、GPT-4o、PSteal、DI-FT 都依赖图像 encoder 和语言生成器间接生成 prompt，容易丢失 fine-grained semantics。PSteal 和 DI-FT 虽提升 STS，但主要优化 text-level similarity，而非与 diffusion model internal representations 对齐，因此对 SIIS/SS 帮助有限（来源：Figure 4）。

### 5.3 Token Contribution

作者定义 token contribution：删除 token Xi 后，图像质量变化 C(Xi)=H(M)-H(M−i)。Theorem 1 从 cross attention 角度给出上界，说明 token 的贡献来自两部分：被删除 token 的直接贡献，以及删除后对其他 tokens attention re-normalization 的影响（来源：Theorem 1，Section 5.3）。

由于 black-box 设置无法访问 Mapcross 和 Vcross，作者用功能性指标近似 token contribution。实验显示，STS 对少数关键词块删除反应明显，而 SS 对多种 modifiers 更敏感。因此 PromptThief 在 RL 阶段用 STS 作为低 query 成本的 proxy，在 selected search 阶段用 SS 选择最终高贡献 tokens（来源：Figure 5）。

## 6. A New Method of Prompt Stealing Attack

PromptThief 是一个 black-box PSA framework，由三部分组成：technical warm-up、reinforcement learning、selected search（来源：Figure 6）。

### 6.1 Part 1: Technical Warm-up

Warm-up 阶段使用 Lexica 上的 image/instruction/original prompt 三元组，对 policy model πθ 做 supervised fine-tuning (SFT)，学习根据 Mori 和 instruction 自回归生成 Pstolen。训练 3 个 epochs 后，作者观察到 LSFT 收敛，并用该 policy 初始化后续 RL 阶段（来源：正文，Section 6.1；Appendix B）。

### 6.2 Part 2: Reinforcement Learning

RL 阶段采用 Group Relative Policy Optimization (GRPO)。reward 结合 STS 与 Jaccard similarity：STS 近似语义和高贡献 token 相关性，Jaccard 提供 token-level overlap 稳定信号。作者调参 α ∈ {0.3, 0.5, 0.7}，最终固定 α=0.5，因为其在收敛速度与生成质量间表现最好（来源：正文，Section 6.2）。

作者选择 GRPO 而不是 PPO 的理论理由是：GRPO 在 KL trust-region 下更接近 closed-form mirror-descent optimum，使用 group baseline 降低 variance，并避免 value network 带来的 critic bias 和额外显存开销（来源：Appendix F）。

### 6.3 Part 3: Selected Search

Selected Search 阶段把训练后的 policy model 当作 sampler，从目标图像中生成 candidate subjects 和 modifiers。作者设定 B=10 sampling rounds，并指出 B=10 足以提取 95% word chunks。subject 先通过 SS 选择；modifiers 先进行 frequency-based filtering，再按 SS 贪心加入，直到 composed prompt 达到 77 tokens。该过程通常需要 30-67 queries（来源：正文，Section 6.3；Table 6）。

## 7. New Defenses for Prompt Stealing Attacks

作者提出 TokenGuard，核心思想是优先保护 modifiers 中真正有 IP 价值的部分，而不是无差别保护整个 prompt。原因是 subject 容易被替换，而 modifiers 更决定 style、quality、uniqueness。

### 7.1 Valuable Token Selection for Selective Protection

TokenGuard 用两个标准筛选 valuable modifiers：C1 Impact，即 modifier 对图像生成贡献高；C2 Rarity，即 modifier 不是 marketplace 中常见词，攻击者不能轻易猜到。流程分两步：先删除 top 10% most-frequent modifiers，再用 SS 估计 token contribution 并选择 top-K modifiers（来源：正文，Section 7.1）。

作者报告，frequency filtering 可将 candidate pool 减少约 85%，随后 contribution ranking 可把超过 90% aggregate contribution mass 集中到少于 20 个 tokens 中。这些 tokens 是 adversarial perturbation 与 watermark embedding 的重点保护目标（来源：正文，Section 7.1）。

### 7.2 Adversarial-example-based Active Defense

Active defense 面向多标签分类式 PSA，如 PSteal。white-box defense 在已知 classifier f 的情况下，对目标 label set T 最小化 classifier confidence，并用 token contribution ck 加权，使扰动更集中在高贡献 tokens 上。

black-box defense 分两步：先用 conditional diffusion model 生成排除目标标签的 xtarget，并用 token-weighted classifier-free guidance 控制语义；再用 VQ-VAE latent space optimization 让 adversarial image x′ 在 latent space 靠近 xtarget，同时通过 perceptual regularization 保持与原图视觉相似（来源：正文，Section 7.2；Appendix G、Appendix H）。

### 7.3 Feature-level Watermarking Passive Defense Scheme

Passive defense 将目标 label features 视为嵌入图像 latent representation 的 implicit watermark。固定 image encoder E，将图像映射为 z=E(x)，训练 binary watermark extractor W 区分含有目标 labels 的 Dpos 与不含目标 labels 或 adversarial examples 的 Dneg，损失为 binary cross-entropy（来源：正文，Section 7.3）。

作者还分析了 watermark detection 的 FP/FN 保证：用 Wilson interval 给出 FP rate 上界，并证明对单层 detector σ(wᵀz+b)，只有当 perturbed feature 与 positive feature 的 L2 距离至少达到 2/||w|| 时，检测结果才会保证发生改变（来源：Theorem 2，Section 7.3）。

## 8. Evaluation of Attacks and Defenses

实验设置中，攻击评估使用 Lexica test split 作为 in-distribution benchmark，包含 12,293 examples；commercial OOD 评估使用从 PromptBase/PromptHero 随机选择或购买的 10 个 prompts。baselines 包括 PEZ、PH2P、Textual Inversion、BLIP、CLIP-IG、GPT-4o、PSteal、DI-FT。T2I models 包括 SD1.4 和 DALLE3；每次图像生成使用 50 steps 默认设置。PromptThief 使用 LLaVA-1.5-7b 作为 policy model，在 Lexica training split 的 61,467 examples 上训练，warm-up 3 epochs，RL 30 epochs，最大输出长度 1024 tokens（来源：Appendix B）。

### 8.1 Main Results on Attacks

#### 8.1.1 Attack Functionality (O1)

在 SD1.4 + Lexica in-distribution 设置下，PromptThief 在 SIIS、STS、PS、SS 上分别达到 0.89、0.69、0.53、0.63，优于所有 baseline。对比最强 black-box baseline CLIP-IG，其 SIIS/STS/PS/SS 为 0.77/0.50/0.30/0.50；对比 PSteal，其 PS 仅为 0.37（来源：Table 2）。

在 SD1.4 + PromptBase/PromptHero commercial OOD 设置下，PromptThief 达到 SIIS 0.84、STS 0.63、PS 0.47、SS 0.59，超过 DI-FT 的 0.78/0.58/0.26/0.47，也超过 PSteal 的 0.73/0.55/0.27/0.39（来源：Table 3）。

在 DALL·E + PromptBase/PromptHero cross-model OOD 设置下，PromptThief 达到 SIIS 0.89、STS 0.71、PS 0.61、SS 0.70；最接近的 black-box baselines 如 CLIP-IG 为 0.81/0.56/0.38/0.53，PSteal 为 0.77/0.63/0.37/0.51（来源：Table 4）。

#### 8.1.2 Attack Reusability (O2)

在 subject swap 场景中，PromptThief 的 SS 分数最高。Original subject 下为 0.63，高于 CLIP-IG 0.50、PSteal 0.46、DI-FT 0.40、BLIP 0.22。替换为 Young wife、Young husband、Elderly man 后，PromptThief 分别保持 0.53、0.51、0.51；而 PSteal 降至 0.27、0.24、0.22，BLIP 仅 0.02-0.03（来源：Table 5）。这说明 PromptThief 更能恢复可复用的风格 modifiers，而不只是重建某个具体 subject。

#### 8.1.3 Computation Costs (O3)

PromptThief 的训练成本为 199.6 A100 GPU-hours、峰值显存 75.2 GB、约 357.3 美元；低于 DI-FT 的 312.2 GPU-hours、113.6 GB、558.8 美元，但高于 PSteal 的 53.2 GPU-hours、30.6 GB、95.2 美元（来源：Table 6）。

推理成本方面，PromptThief 每样本运行约 3.6 分钟，QE 为 30-67，平均成本 0.27 美元。相比之下，soft PSAs 成本很高：PEZ 需要 1000 queries、约 6.25 美元；PH2P 和 Textual Inversion 均超过 2000 queries、超过 12 美元。作者因此认为 PromptThief 在效果与成本之间更适合现实攻击场景（来源：Table 6）。

#### 8.1.4 Ablation Study on Attacks

Ablation 显示三个组件均有贡献：无组件时 SIIS/STS/PS/SS 为 0.69/0.34/0.13/0.37；仅 Warm-up 提升到 0.73/0.39/0.19/0.42；Warm-up + RL 提升到 0.79/0.50/0.31/0.51；仅 Selected Search 也有 0.78/0.49/0.30/0.47；三者结合达到最优 0.89/0.69/0.53/0.63（来源：Table 7）。

跨模型 transferability 中，同模型攻击效果最好：SD1.4→SD1.4 为 0.89/0.69/0.53/0.63，DALLE→DALLE 为 0.89/0.71/0.61/0.70。跨模型时性能下降，但仍可用：DALLE→SD1.4 为 0.80/0.59/0.38/0.53，SD1.4→DALLE 为 0.79/0.53/0.33/0.48（来源：Table 8）。

### 8.2 Key Findings on Defenses

#### 8.2.1 Adversarial-example-based Active Defense

在 ε=0.05 的 AE defense 下，攻击性能只轻微下降。black-box defense 中，PromptThief 仍有 SIIS 0.85、STS 0.67、PS 0.51、SS 0.61；white-box defense 中，PromptThief 仍有 0.86/0.67/0.53/0.61。相比无防御时的 0.89/0.69/0.53/0.63，下降幅度很小（来源：Table 9；Table 2）。

对 valuable word chunks 的细粒度分析显示，TokenGuard 对 valuable modifiers 有一定抑制效果，例如 Ours-wb 的 modifier STSvalue 降至 0.01，低于 PSteal 的 0.16；但在 all modifiers 或 full prompt 上效果减弱，因为 attackers 可以用语义重叠的非保护 tokens 部分恢复原语义（来源：Table 11）。

自适应攻击进一步削弱 active defense：PromptThief + AE 为 0.86/0.67/0.53/0.61，而 PromptThief_adaptAE + AE 回升至 0.88/0.69/0.54/0.63，几乎恢复到 clean setting（来源：Table 10）。

#### 8.2.2 Feature-level Watermarking Passive Defense Scheme

Feature-level watermark 在无 AE 干扰时表现稳定。PSteal watermark bit accuracy 在 None/Crop/Brightness/Contrast/JPEG/Combined 下为 0.95/0.86/0.93/0.94/0.94/0.93；PromptThief watermark 为 0.89/0.77/0.87/0.88/0.89/0.87（来源：Table 12）。

当叠加 adversarial-example-based defenses 时，watermark accuracy 会下降，尤其 PSteal-WB 和 PSteal-BB 在多种变换下约为 0.39-0.42；PromptThief-BB 为 0.53-0.59（来源：Table 12）。但结合 Table 9 可见，这些 AE perturbations 并没有有效降低 prompt stealing 功能性，因此 active defense 不是充分防御。

面对 watermark-aware adaptive attacker，PromptThief_adaptWM 可通过增大 λ 降低 bit accuracy：λ=0.1 时 None/Crop/Brightness/Contrast/JPEG/Combined 为 0.71/0.61/0.76/0.69/0.72/0.71；λ=0.3 时为 0.61/0.66/0.63/0.60/0.61/0.63（来源：Table 13）。这说明 passive watermarking 也会被自适应规避削弱，但整体仍提供比 active AE 更实际的 ex-post attribution 路径。

## 9. Discussion

作者总结了两点。第一，对攻击而言，PromptThief 说明 contribution-aware PSA 结合 GRPO training 与 SS-guided selected search，可以更稳定地恢复高贡献 token subsets，从而同时保持 semantic intent 与 visual fidelity。第二，对防御而言，adversarial-example-based active defenses 的根本局限在于攻击者可用语义相近 modifiers 绕过 protected tokens；feature-level watermarking 则更适合事后检测和归因（来源：正文，Section 9）。

失败案例主要发生在高度真实的 photographic style prompt 上。PromptThief 往往只能恢复 “cinematic lighting” 等粗粒度替代描述，难以恢复床、窗户光照、书架、背景结构及复杂光照交互等细节，因此生成图保留 subject semantics 但缺少原图的 nuanced realism（来源：Figure 7）。

## 10. Conclusion

论文的结论是：现有 PSA 评估指标和攻击能力存在被高估的问题，特别是 SITS 无法准确反映 prompt IP 风险。SS 与 PS 更能捕捉 style replication 和 high-contribution token recovery。PromptThief 作为 black-box PSA，在 in-distribution、commercial OOD、cross-model 设置下均显著优于已有 baselines。防御方面，adversarial-example-based active defense 鲁棒性有限，而 feature-level prompt watermarking 在多种图像变换下更适合作为 prompt IP attribution 机制（来源：正文，Section 10）。

## Ethical Considerations

作者声明实验使用 Hugging Face 上的预训练 large vision-language models 和公开数据集，商业 prompts 仅少量从 PromptBase/PromptHero 合法购买，不使用 private、user-generated 或 personally identifiable data，也不重新分发商业 prompt 内容（来源：Ethical Considerations）。

潜在风险是 PromptThief 可能被滥用为更有效的攻击蓝图。作者的缓解措施是：review 阶段提供完整 artifact 以保证可复现，发表后移除公开 attack code，仅按请求提供给 verified researchers；defense code 会保持公开（来源：Open Science）。

## Appendix

### A. Per-query Cost

以 Midjourney standard plan 为例，30 美元/月包含 15 小时 fast GPU time 和 unlimited relax GPU time。作者估算每月约 900 fast queries 与 4320 relax queries，总计 5220 queries，因此每次 query 约 0.0057 美元，取 0.006 美元（来源：Appendix A）。

### B. Experimental Setup

攻击指标为 STS、SIIS、SS、PS、QE；防御指标包括 SIIS/STS/PS/SS 以及 watermark bit accuracy。数据包括 Lexica test split 的 12,293 examples、Lexica training split 的 61,467 examples，以及 10 个 commercial marketplace prompts。攻击模型使用 LLaVA-1.5-7b；防御评估使用 SD1.4，并测试 crop、brightness、contrast、JPEG、combined transformations（来源：Appendix B）。

### C-D. Qualitative Attack Results

定性结果显示，在 Lexica + SD1.4、PromptHero + SD1.4、PromptBase + DALL·E 三类设置中，PromptThief 更稳定地恢复 semantic 与 stylistic elements（来源：Figure 8、Figure 9、Figure 10）。reusability 示例显示，在替换 subject 后，PromptThief 仍能保持较强 stylistic coherence（来源：Figure 11）。

### E-H. Theoretical and Defense Details

Appendix E 给出 Theorem 1 的 token contribution 证明，核心是删除 token 后 cross-attention output 的变化可分解为 direct removed-token contribution 与 remaining-token re-normalization effect。Appendix F 论证 GRPO 相比 PPO 在相同 KL radius 下有更好的 expected improvement，并减少 value network 带来的开销。Appendix G/H 分别给出 white-box 与 black-box adversarial-example-based defense 的具体优化目标。