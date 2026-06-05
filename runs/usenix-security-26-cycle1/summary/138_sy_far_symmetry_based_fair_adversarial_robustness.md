## 总体概括

这篇文章的大致领域是 adversarial robustness 与 ML fairness，重点场景是安全敏感的 face-recognition 系统在 physical adversarial attacks 下的公平鲁棒性。

它要解决的问题是：现有 adversarial training 与 fairness-aware robust training 虽然能提高整体 robust accuracy，但经常导致某些 source classes 更容易被攻击；作者进一步指出另一类此前较少被系统刻画的问题，即某些 target classes 更容易成为 adversarial examples 的误分类“汇点”，从而带来 impersonation 风险。

研究动机是：在 face recognition 这类高风险任务中，追求所有类别完全相同的 robust accuracy 可能不现实，例如 siblings 或 twins 本来就视觉相似。作者认为更自然、可行的公平目标是 symmetry：从 class i 被攻击误分到 class j 的概率，应与从 class j 被攻击误分到 class i 的概率接近。

作者的核心方法是 Sy-FAR，即在 adversarial training 的 clean loss 与 adversarial loss 之外，加入基于 soft confusion matrix 的 symmetry regularization。该 regularizer 惩罚 class pair 之间的方向性混淆不平衡，同时对频繁混淆的 pair 给予更大权重；训练流程见 Algorithm 1，核心损失见 Eq. (1) 和 Eq. (2)。

重要成果包括：Sy-FAR 在 PubFig、PubFigSIB、PubFigViT、CIFAR-10、CIFAR-100 上，用 VGG-16、ViT、PreAct-ResNet18 三类模型进行评估，并与 adversarial training、FAAL、SpecNorm 比较。主实验中，Sy-FAR 在 PubFigSIB 的 untargeted eyeglass attack 下将 Robust accuracy 提高到 78.23%，高于 FAAL 的 70.65% 和 SpecNorm 的 73.46%；Worst-class accuracy 提高到 48.85%，明显高于 FAAL 的 0.78% 和 SpecNorm 的 14.06%；source-class Gap 降到 48.37，低于 FAAL 的 99.22 和 SpecNorm 的 81.84（来源：Table 3）。它还降低 target-class unfairness，例如 PubFigSIB 上 MaxTgt 降到 0.2008，低于 FAAL 的 0.5254 和 SpecNorm 的 0.4543（来源：Table 4）。

## 1. Introduction

作者首先说明 adversarial examples 对安全关键 ML 系统构成实际威胁，尤其是 face-recognition 中可物理实现的 eyeglass attacks。现有 defenses，包括 adversarial training，能提升整体 robustness，但会产生 unfair source-class adversarial robustness：某些个体或类别比其他类别更容易被攻击成功。Figure 1 展示了 PubFig 子集上不同训练方法的 per-class robust accuracy，说明即使使用 Adv. Train、FAAL、SpecNorm，某些 face classes 仍明显更脆弱（来源：Figure 1）。

文章进一步提出 unfair target-class adversarial robustness：某些类别更容易成为 adversarial examples 被误分类到的目标类别。在 face recognition 中，这意味着某些人更容易被 impersonated。作者认为这不仅是公平问题，也是直接的安全风险（来源：正文，Section 1）。

针对既有方法追求 perfect parity 的局限，作者提出 symmetry-based 目标：如果 adversarial examples 从 class i 到 class j 的误分类较常见，那么从 j 到 i 也应相近。这个目标与“类别相似性通常是对称关系”的直觉一致，并且作者证明 class-level symmetry 会诱导任意 subgroup partition 上的 subgroup symmetry（来源：正文，Section 1；Theorem 1）。

主要贡献包括：提出 Sy-FAR；设计可微、计算高效的 symmetry loss；在 face recognition 和 object recognition 上评估；发现并缓解 target-class unfairness；证明 class-level symmetry 与 subgroup symmetry 的关系；并展示 Sy-FAR 比 FAAL 和 SpecNorm 更快、更稳定（来源：正文，Section 1）。

## 2. Related Work

### 2.1 Adversarial Examples

本节回顾 adversarial examples，包括 imperceptible ℓp-norm bounded attacks 和更现实的 physical attacks。face-recognition eyeglass attack 是本文重点场景，它要求扰动可被物理实现，并在打印、相机噪声等约束下仍能误导模型。作者也区分 untargeted attacks 与 targeted attacks：前者只需任意误分类，后者要求误分类到指定 target class（来源：正文，Section 2.1）。

在 defenses 方面，作者讨论 detection、filtering、randomized smoothing、verification、adversarial training 等方法。本文选择 adversarial training 作为基础，因为它能实用地提高 robustness，且不增加 inference-time latency（来源：正文，Section 2.1）。

### 2.2 Fairness and Adversarial Robustness

作者回顾 ML fairness 的不同定义，并指出多数公平研究集中在 benign inputs，而 adversarial robustness 场景下的 fairness 更复杂。已有工作发现 defenses 会导致 class-level 或 group-level robust accuracy disparity，特别是在高风险任务中，一个模型可能整体 robust，却对某些个体或 subgroup 显著更脆弱（来源：正文，Section 2.2）。

已有 fair adversarial robustness 方法包括 FRL、BAT、FAAL、SpecNorm 等。FAAL 通过 fairness-aware weighting 与 DRO 改善 worst-class robustness；SpecNorm 通过 confusion matrix spectral norm 正则化控制 worst-case class-level robust error。Sy-FAR 与 SpecNorm 类似地利用 confusion matrix，但不做 norm constraint，而是直接惩罚 directional imbalance（来源：正文，Section 2.2）。

作者强调，既有方法主要在 CIFAR-10/100 等 object-classification benchmarks 上评估，这些任务缺乏 face recognition 中的安全和伦理重要性；本文则重点转向 realistic eyeglass attack 下的 face-recognition fairness（来源：正文，Section 2.2）。

## 3. Threat Model

本文考虑 white-box adversaries，攻击者知道模型权重，可高效生成 worst-case perturbations。攻击目标包括 untargeted attacks 和 targeted attacks：untargeted 追求任意误分类，targeted 追求误分类到指定 target class（来源：正文，Section 3）。

主要攻击场景是 face-recognition 上的 realistic eyeglass attack；为兼容 prior work，也在 CIFAR-10/100 上评估 ℓp-norm bounded perturbations。防御者目标是同时最大化 clean inputs 上的 benign accuracy、attacked inputs 上的 robust accuracy，并提升 source-class、target-class 以及 group-level fair adversarial robustness（来源：正文，Section 3）。

## 4. Sy-FAR’s Technical Approach

Sy-FAR 基于 adversarial examples 的 confusion matrix 分析。作者认为，如果 class i 的 adversarial examples 经常被误分到 class j，而反向不成立，就表示方向性不公平；因此应通过训练显式鼓励 confusion matrix 的 off-diagonal symmetry（来源：正文，Section 4）。

### 4.1 Intuition: Why Symmetry?

Figure 2 用两个 2-class confusion matrices 说明：两个模型都可以有 60% overall robust accuracy，但 asymmetric confusion matrix 会导致 class 2 的 robust accuracy 比 class 1 低 40%，同时 adversarial examples 更可能被误分类到 class 1；symmetric confusion matrix 则同时消除 source-class 与 target-class 的方向性偏差（来源：Figure 2）。

这个例子说明，若能保持或提高 robust accuracy，同时让 misclassification pattern 更对称，就能改善 fair adversarial robustness（来源：正文，Section 4.1）。

### 4.2 Symmetry Regularization

作者定义 soft confusion matrix C，使 Cij 表示 true class i 的 adversarial examples 被模型预测为 class j 的期望概率，即基于 softmax probabilities 的可微估计。相比 hard predictions，soft confusion matrix 可直接用于 gradient-based optimization（来源：正文，Section 4.2）。

对任意 class pair (i, j)，令 a = Cij、b = Cji，Sy-FAR 的 pairwise penalty 为 `|a-b|/(a+b+ε) * (a+b)`。第一项衡量相对方向不平衡，第二项按总混淆质量加权，使频繁混淆的 class pairs 比偶发噪声更受关注。总 symmetry loss 是所有 unordered class pairs 的 penalty 之和（来源：Eq. (1), Eq. (2)）。

### 4.3 Training With Symmetry Regularization

Sy-FAR 的总训练损失由 clean cross-entropy、adversarial cross-entropy 和 symmetry loss 组成：`L = λclean LCE(x,y) + λadv LCE(xadv,y) + λsym Lsym(C)`。每个 minibatch 中先做 clean pass，再生成 adversarial examples，计算 adversarial softmax、构造 soft confusion matrix、计算 symmetry loss，并反向传播更新模型（来源：Algorithm 1）。

复杂度方面，symmetry loss 对 K 个类别的 unordered pairs 做比较，复杂度为 O(K²)，但只是 confusion matrix 上的简单 GPU tensor operations；作者认为该开销相对 forward/backward passes 和 adversarial example generation 可忽略（来源：正文，Section 4.3）。

## 5. Experimental Setup

本节定义 baselines、datasets、models、attacks 与 metrics。总体配置见 Table 1：face-recognition 实验使用 PubFig、PubFigSIB、PubFigViT，攻击为 eyeglass untargeted/targeted；object-recognition 实验使用 CIFAR-10/100、PreAct-ResNet18、PGD-ℓ∞ training 和 AutoAttack evaluation（来源：Table 1）。

数据集方面，PubFig 使用 10 个 celebrity identities，男女各 5 个，每个 identity 约 300 张图像；PubFigSIB 将两个女性 identity 替换为 Dakota Fanning 和 Elle Fanning，以构造 visually similar siblings，同时保持 gender balance 和数据规模；PubFigViT 用于测试 ViT 上的泛化。face images 使用 FaceX-Zoo 做 alignment 和 cropping，训练/验证/测试划分为 80/10/10，所有实验进行 10 次 independent repetitions 并报告平均值（来源：正文，Section 5）。

face-recognition defenses 采用 FACESEC 中的 Rectangular Occlusion Attack (ROA) defense，默认参数包括 rectangle size 70×70、stride (10,10)、step size α=20、100 attack iterations、初始 occlusion color 为 255/2。CIFAR-10/100 使用 PGD-ℓ∞ adversarial training，ε=8/255、α=2/255、10 iterations（来源：正文，Section 5；Table 1）。

主要 baselines 是 vanilla adversarial training、FAAL、SpecNorm。face-recognition 任务以 adversarially trained models 为基础进行 fine-tuning：PubFigSIB 和 PubFigViT 使用 5 epochs，PubFig 使用 10 epochs；CIFAR-10/100 从头 adversarially train 200 epochs（来源：正文，Section 5；Table 1）。

evaluation metrics 包括 Benign Accuracy、Robust Accuracy、Source-class Fairness 的 worst-class accuracy 和 accuracy gap、Symmetry Metrics 的 Max Asymmetry Gap 和 Symmetry Loss，以及 Target-class Fairness 的 MinTgt、MaxTgt、Std（来源：正文，Section 5）。

## 6. Class-Level Fairness: Experiment Results

本节主结果集中在 face-recognition models 上的 untargeted eyeglass attack。作者指出 CIFAR-10/100、targeted eyeglass attack 和 face-mask attack 的结果与主结论一致，分别放在 Appendix A、B、E（来源：正文，Section 6）。

### 6.1 Symmetry Loss

Table 2 显示，Sy-FAR 在三个 face-recognition setups 上都取得最低 Asym. Gap 和 Sym. Loss。例如 PubFig 上 Sy-FAR 的 Asym. Gap/Sym. Loss 为 0.1704/0.4162，低于 SpecNorm 的 0.1864/0.4854 和 FAAL 的 0.2728/1.0803；PubFigSIB 上 Sy-FAR 为 0.2320/0.7214，而 FAAL 为 0.8159/1.8245，SpecNorm 为 0.6641/1.2933（来源：Table 2）。

Figure 4 进一步展示 PubFigSIB 的 asymmetry heatmaps：FAAL 和 SpecNorm 在 Dakota/Elle Fanning、Jennifer Lopez/Reese Witherspoon、Jennifer Lopez/Beyoncé 等 class pairs 上存在明显方向性混淆，而 Sy-FAR 的 pairwise asymmetry 更弱（来源：Figure 4）。

### 6.2 Source-Class Robustness and Fairness

Table 3 表明 Sy-FAR 通常保持或提升 benign accuracy，并在 robust accuracy 与 source-class fairness 上优于 baselines。PubFig 上 Sy-FAR 的 Benign/Robust/Min/Gap 为 98.53/89.44/70.72/29.28，优于 SpecNorm 的 98.26/86.41/66.25/33.75 和 FAAL 的 96.91/71.27/40.16/53.02（来源：Table 3）。

在更难的 PubFigSIB 上，Sy-FAR 的 Robust accuracy 为 78.23%，高于 FAAL 的 70.65% 和 SpecNorm 的 73.46%；Worst-class accuracy 为 48.85%，高于 FAAL 的 0.78% 和 SpecNorm 的 14.06%；Gap 为 48.37，低于 FAAL 的 99.22 和 SpecNorm 的 81.84（来源：Table 3）。

PubFigViT 上，Sy-FAR 也取得最高 Robust accuracy 67.82、最高 Min 33.66 和最低 Gap 58.57，说明该方法不仅适用于 VGG-16，也能迁移到 ViT（来源：Table 3）。

### 6.3 Target-Class Fairness

作者指出 target-class unfairness 表现为某些 class 更容易成为 adversarial misclassifications 的输出目标。Figure 5 在 PubFig 上展示 FAAL 和 SpecNorm 存在集中误分类到 Hugh Grant、Colin Powell、Will Smith 等 target classes 的现象，而 Sy-FAR 的 off-diagonal concentration 更弱（来源：Figure 5）。

Table 4 显示 Sy-FAR 在 target-class fairness 上最稳定。PubFigSIB 上，Sy-FAR 的 MaxTgt 为 0.2008，低于 Adv. Training 的 0.2353、FAAL 的 0.5254、SpecNorm 的 0.4543；Std 为 0.0505，也低于 FAAL 的 0.1480 和 SpecNorm 的 0.1226（来源：Table 4）。PubFig 上 Sy-FAR 的 MaxTgt 为 0.2563，低于 Adv. Training 的 0.3174、FAAL 的 0.3145、SpecNorm 的 0.3120（来源：Table 4）。

### 6.4 Run-Time Comparison

Figure 6 比较了 PubFig/VGG-16 上不同方法的训练时间。标准 adversarial training 约为 30 minutes/epoch；Sy-FAR 只增加 negligible overhead；FAAL 因 bilevel optimization 接近 Sy-FAR 的 5 倍慢，SpecNorm 因每 epoch 计算 confusion matrix spectral norm 也超过 Sy-FAR 的 2 倍慢（来源：Figure 6；正文，Section 6.4）。

### 6.5 Stability Across Runs

作者用 10 次 independent runs 的 robust accuracy、worst-class accuracy、accuracy gap 方差衡量 stability。Figures 8-10 显示 Sy-FAR 的 variance 低于替代方法，因此在 robustness 和 fairness 上更稳定。作者推测 FAAL 的 bilevel optimization 和 SpecNorm 的 global spectral constraints 可能带来更强的 non-convexity 与训练敏感性，而 Sy-FAR 的 symmetry regularization 更平滑（来源：Figures 8-10；正文，Section 6.5）。

## 7. Fairness for Subgroup

作者指出 subgroup fairness 的难点在于可能 subgroup 数量组合爆炸。对于 K=10，possible partitions 的 Bell number 已超过 100,000；即使只考虑 disjoint subgroup pairs，也超过 28,000。因此，显式枚举并优化所有 subgroups 不现实（来源：正文，Section 7）。

Sy-FAR 的优势是无需 subgroup labels 或 domain knowledge，仅通过 class-pair symmetry regularization，就能诱导任意 subgroup partition 的 symmetry，从而间接改善 subgroup-level fair adversarial robustness（来源：正文，Section 7）。

### 7.1 Defining (Sub)group Symmetry

作者基于 soft confusion matrix 定义 subgroup misclassification rate：对两个 subgroups Ga 和 Gb，计算 Ga 中真实类别被预测到 Gb 中类别的平均概率。若从 Ga 到 Gb 的 misclassification rate 与从 Gb 到 Ga 的 rate 近似相等，则称二者满足 subgroup symmetry（来源：正文，Section 7.1）。

### 7.2 From Individual to Subgroup Symmetry

Theorem 1 证明：如果 normalized confusion matrix C 在 class level 上 symmetric，即所有 i≠j 满足 Cij=Cji，则任意 partition P 中任意两个 subgroups 都满足 subgroup symmetry；反过来，如果所有 partitions 上 subgroup symmetry 都成立，则 C 必然 class-level symmetric（来源：Theorem 1）。

这个结论说明，Sy-FAR 不需要显式优化指数级 subgroup fairness constraints；只要控制 class-level off-diagonal symmetry，就能在任意 class grouping 上聚合出 symmetry（来源：正文，Section 7.2）。

### 7.3 Empirically Assessing Subgroup Fairness

作者在三个 face-recognition setups 上用 PubFig annotations 的 gender 和 ethnicity 分组评估 subgroup fairness。Figure 7 展示 PubFigSIB 上 gender subgroup robust accuracy：Adv. Training 的 male/female gap 为 0.08，但总体 robust accuracy 较低；FAAL 和 SpecNorm 的 overall robustness 更高，但 gender gap 分别达到 0.36 和 0.32；Sy-FAR 同时取得最高 overall robust accuracy，并将 gap 降到 0.04（来源：Figure 7；正文，Section 7.3）。

作者还说明，在所有 settings 和 subgroups 中，benign accuracy 的 subgroup gap 都较小，不超过 0.04，说明主要差异来自 adversarial robustness 而非 clean accuracy（来源：正文，Section 7.3）。

## 8. Limitations and Future Work

作者承认 Sy-FAR 的实验主要在 controlled and balanced conditions 下进行。虽然 PubFigSIB 引入 siblings similarity 使问题更难，但未来仍需研究 highly imbalanced 或 noisy datasets 下的效果，尤其是真实部署中的 label uncertainty 和 ambiguity（来源：正文，Section 8）。

理论方面，class-level symmetry 推出 subgroup-level fairness 的证明假设 finite and correctly labeled class space；在 open-world 或 continuous-class settings 中，新类别或未知类别可能破坏这些保证。作者建议未来可通过 embedding-based 或 probabilistic formulations 扩展 symmetry 概念（来源：正文，Section 8）。

此外，本文主要研究 classification 和 vision tasks，尤其是 face recognition；作者认为 symmetry 思想可能扩展到 NLP、audio、generative models 和 multimodal models，但这些领域需要重新定义什么是 symmetric behavior 和 fairness（来源：正文，Section 8）。

## 9. Conclusion

论文总结称，Sy-FAR 通过 symmetry 改善 fair source- and target-class adversarial robustness。核心观点是 class resemblance 通常是 symmetric relationship，因此 adversarial examples 的 class-pair misclassification patterns 也应尽量 symmetric（来源：正文，Section 9）。

实验表明，Sy-FAR 在 realistic eyeglass attacks、standard object-classification benchmarks 以及更强 face-mask attack 下，都能在保持或提升 benign/robust accuracy 的同时显著改善 source-class、target-class 和 subgroup fairness；它还具有较低训练开销和更好的 run-to-run stability（来源：正文，Section 9）。

## Ethical Considerations

作者强调 Sy-FAR 旨在揭示和缓解 face-recognition 等 ML security systems 中的 unfair robustness，而不是鼓励部署 surveillance systems。实验仅使用 existing public datasets，没有收集新 biometric data，没有涉及 live systems、human subjects 或 deception，也没有引入新的 attack vectors（来源：正文，Ethical Considerations）。

正面影响是帮助识别并缓解 disproportionately harmful robustness gaps；潜在负面影响是更鲁棒、更公平的 face-recognition systems 仍可能被滥用于 surveillance 或 monitoring。作者明确不 endorses face-recognition 或 surveillance systems 的部署，尤其是在高风险场景中（来源：正文，Ethical Considerations）。

## Open Science

作者提供代码、README、training/evaluation instructions，以及 pretrained model checkpoints，以复现 adversarial training、FAAL、SpecNorm 和 Sy-FAR 的结果。代码仓库链接包括 Zenodo 和 GitHub（来源：正文，Open Science）。

## A. Evaluation on CIFAR-10 and CIFAR-100

Appendix A 在 CIFAR-10/100 上评估 Sy-FAR，以便与 prior fair adversarial robustness work 对齐。Sy-FAR 在 symmetry 上最好：CIFAR-10 的 Asym. Gap/Sym. Loss 为 6.7/0.63，低于 SpecNorm 的 8.5/0.71；CIFAR-100 为 12.2/37.66，低于 SpecNorm 的 14.4/39.84（来源：Table 5）。

在 accuracy/source-class fairness 上，CIFAR-10 中 Sy-FAR 的 Robust accuracy 为 52.60，高于 Adv. Train 的 47.12、FAAL 的 49.80、SpecNorm 的 49.94；CIFAR-100 中 Sy-FAR 的 Robust accuracy 为 25.77，高于 SpecNorm 的 25.17、FAAL 的 21.96、Adv. Train 的 22.15（来源：Table 6）。target-class fairness 上，Sy-FAR 也有最低 MaxTgt 和 Std：CIFAR-10 为 MaxTgt 0.18、Std 0.052，CIFAR-100 为 MaxTgt 0.09、Std 0.028（来源：Table 7）。

## B. Evaluation Under Targeted Eyeglass Attack

Appendix B 评估 targeted eyeglass attack，即攻击者试图将输入强制误分类到指定错误 identity。作者报告，在 PubFig、PubFigSIB、PubFigViT 上，Sy-FAR 继续取得最低 asymmetry 和 fairness disparities，同时保持较高 robustness，说明 symmetry regularization 不仅对任意误分类有效，也能抵抗定向 impersonation 风险（来源：正文，Appendix B）。

## C. Stability

Appendix C 用 Figures 8-10 展示 PubFig untargeted glass attack 下 10 次 runs 的标准差。Sy-FAR 在 robust accuracy、worst-class accuracy 和 min-max accuracy gap 上均表现出更低 run-to-run variance，支持 Section 6.5 的稳定性结论（来源：Figures 8-10）。

## D. Scalability and Run-Time Analysis

Appendix D 分析 symmetry regularization 的扩展性。作者指出，主要训练成本来自 deep network forward/backward propagation 和 adversarial example generation；symmetry penalty 只在已有 softmax outputs 上做轻量 class-pair arithmetic。经验上，10 classes 时 symmetry term 占每 batch 总训练时间 <0.001%，100 classes 时为 0.01-0.05%，1,000 classes 时仍 <0.5%（来源：正文，Appendix D）。

## E. Extended Attack Evaluation: Face Masks

Appendix E 引入更强的 face-mask attack，遮挡 lower face，并造成 large, low-frequency, spatially coherent perturbation。Sy-FAR 在 face-mask attack 下仍表现最好。PubFig 上 Sy-FAR 的 Robust/Min/Gap 为 84.76/72.88/27.12，高于或优于 FAAL 的 79.36/57.78/39.44 和 SpecNorm 的 77.02/55.85/38.42；PubFigSIB 上 Sy-FAR 的 Robust 为 77.05、Min 为 44.12，也优于 FAAL 和 SpecNorm（来源：Table 9）。

target-class fairness 方面，Sy-FAR 在 face-mask attack 下同样降低 error concentration：PubFig 的 MaxTgt/Std 为 0.1991/0.0623，PubFigSIB 为 0.2146/0.0669，PubFigViT 为 0.1907/0.0582，均优于对应 baselines（来源：Table 10）。此外，Sy-FAR 在 PubFig、PubFigSIB、PubFigViT 上的 Sym. Loss 分别为 0.4946、0.9276、1.0920，为各自设置中的最低值（来源：Table 8）。