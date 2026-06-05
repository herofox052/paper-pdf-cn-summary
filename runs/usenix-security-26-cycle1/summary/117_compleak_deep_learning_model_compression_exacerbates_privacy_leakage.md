## 总体概括

这篇文章的大致领域是 deep learning model compression 的隐私安全评估，核心问题是：模型压缩在减少存储和加速推理的同时，是否会加剧 membership inference attack（MIA）下的训练数据隐私泄漏。

研究动机是现有 pruning、quantization、weight clustering 等压缩操作主要关注模型大小、推理效率和准确率之间的 trade-off，却很少研究压缩过程，特别是 fine-tuning 和多版本模型发布，会如何改变模型对训练样本的记忆。作者提出 `CompLeak`，作为首个系统性评估压缩模型隐私风险的框架，覆盖 `CompLeakNR`、`CompLeakSR` 和 `CompLeakMR` 三种攻击场景。

核心发现是：单个高压缩模型本身未必比原模型更容易被传统 MIA 攻击，但压缩会以不同方式影响 members 和 non-members；当攻击者联合使用原模型与压缩模型，或联合多个压缩版本时，隐私泄漏显著放大。尤其在 `CompLeakMR` 中，多个压缩模型能把 TPR @ 0.1% FPR、Balanced Accuracy 和 AUC 推高到远超单模型攻击的水平，例如在 Mini-ImageNet 上三类压缩操作组合时，`CompLeakMR` 在 Adversary 1 下达到 95.7% TPR @ 0.1% FPR、98.8% Balanced Accuracy、99.9% AUC（来源：Table 6）。

## 1. Introduction

文章首先说明，现代 DL 模型参数规模不断增长，部署到 IoT、mobile devices 等资源受限环境时需要 model compression。工业框架如 TensorFlow-Lite、PyTorch Mobile、Microsoft NNI 支持 pruning、quantization、weight clustering 等压缩方式，使服务商可以发布不同大小和不同价格/性能档位的模型接口。

### 1.1 Limitation

作者指出，已有工作主要研究压缩模型的效率和安全攻击，例如 backdoor attack，但没有系统分析压缩引入的 privacy risks。MIA 被用于审计模型是否记住训练样本；若模型对 members 和 non-members 的输出存在差异，攻击者就可以推断某个样本是否在训练集中。

压缩操作常伴随 fine-tuning，尤其 pruning 的 “train-prune-finetune” 流程会再次使用原训练数据，可能重新强化模型对训练样本的记忆。已有最接近工作 SAMIA 只评估单个 pruned model，未考虑同一原模型派生出的多个压缩版本之间可被关联利用的泄漏。

### 1.2 Our Work

作者提出 `CompLeak` 框架，用 MIA 视角评估 compression-induced privacy leakage。三个变体对应不同可访问模型数量和攻击知识：

`CompLeakNR` 直接采用已有 MIA，仅攻击单个原模型或单个压缩模型，不使用 reference model。实验显示高度压缩版本往往比原模型更不易受传统 MIA 攻击，例如 VGG16+Mini-ImageNet 上，90% pruned model 的某些 `CompLeakNR` 指标低于原模型（来源：Table 2）。

`CompLeakSR` 使用一个 compressed model 作为 reference，与 original model 的 posterior 一起构造 meta-data。它利用压缩前后 posterior 变化对 members 和 non-members 的差异，显著提升攻击性能。例如在 VGG16+Mini-ImageNet 的 90% pruning 场景中，最佳 `CompLeakNR` 的 TPR @ 0.1% FPR、AUC、Balanced Accuracy 分别为 2.3%、70.1%、64.6%，而 `CompLeakSR` 提升到 25.5%、88.6%、79.9%（来源：Table 2）。

`CompLeakMR` 聚合多个 compressed models 的泄漏，包括 loss concatenation 和 posterior/meta-posterior concatenation。即使没有 original model，多个压缩版本也能提升攻击效果；在 Adversary 2 下三类压缩操作组合带来 9.7% Balanced Accuracy 和 14.2% AUC 增益（来源：Table 7）。

## 2. Background and Related Work

### 2.1 Compression

作者聚焦三种商业框架广泛支持的压缩操作，并用 Figure 10 展示同一权重矩阵经过 pruning、quantization、weight clustering 后的表示差异（来源：Figure 10）。

**Pruning.** Pruning 删除不重要参数，常见流程是 “train-prune-finetune”。文章实验使用 Microsoft NNI 的 L1 unstructured pruning，在多数图像模型上测试 60%、70%、80%、90% sparsity；Tiny-ImageNet 因更高 sparsity 会明显损害可用性，使用 40%、50%、60%、70%（来源：Table 1，Section 4.2）。

**Quantization.** Quantization 将 32-bit floating-point 权重转换为更低精度表示。经典视觉模型实验采用 PyTorch Mobile 的 int 8-bit QAT；foundation model 实验中采用 PyTorch dynamic quantization，避免额外 fine-tuning（来源：Section 4.2，Section 7）。

**Weight Clustering.** Weight clustering 将相近权重映射到若干 centroids，只存储 cluster index 和 centroid value。主实验对 convolutional 和 linear layers 做 clustering，cluster 数量设置为 16、8、4（来源：Table 1，Section 4.2）。

### 2.2 Membership Inference Attack

MIA 的目标是判断目标样本 `x` 是否属于 victim model `M` 的训练集。文章采用 black-box setting，攻击者只能访问 posterior probability distribution。背景部分回顾了 Shokri et al. 的 shadow model 方法、Nasr et al. 的 label+posterior meta-data、metric-based MIA、SAMIA 和 RMIA 等。

## 3. Threat Model

**Adversary Knowledge.** 攻击者有 black-box access，可查询 original model 及其 compressed models 的 posterior；在 Section 6.1 中进一步放宽为不能访问 original model。攻击者拥有与 victim training data 同分布但不重叠的 shadow dataset `Ds`，知道模型架构、compression configuration 和目标样本 ground truth label。

**Adversary Capability.** 攻击者用 `Ds` 训练 shadow original/compressed models，使其模拟 victim models 的行为。

**Adversary Goal.** 给定目标样本，攻击者判断其是否属于 victim model 的训练集。

## 4. CompLeakNR

`CompLeakNR` 是无 reference model 的基线评估：只利用单个原模型或单个压缩模型输出的信息，量化每个模型自身的 membership leakage。

### 4.1 Attack Methodology

作者纳入六类/种 MIA：training-based attacks，包括 Shokri et al. posterior meta-data、Nasr et al. posterior+label、SAMIA；metric-based attacks，包括 entropy loss 和 modified entropy；以及 state-of-the-art `RMIA`，基于 pairwise likelihood ratio test。

### 4.2 Experiment Setup

主实验使用四个图像数据集：CIFAR-10、CIFAR-100、Mini-ImageNet、Tiny-ImageNet；四个 victim architectures：ResNet18、ResNet50、VGG16、MobileNetV2。主表中对应关系为 CIFAR-10+ResNet18、CIFAR-100+ResNet50、Mini-ImageNet+VGG16、Tiny-ImageNet+MobileNetV2（来源：Table 1）。

指标包括 Balanced Accuracy、AUC 和 TPR @ low FPR，尤其强调 TPR @ 0.1% FPR，因为高 Balanced Accuracy/AUC 可能主要来自识别 non-members，而低 FPR 下的 TPR 更能反映训练成员泄漏风险。

模型准确率方面，压缩通常保持可用性：例如 Mini-ImageNet+VGG16 原模型 train/test accuracy 为 91.7%/74.1%，60% 到 90% pruning 后 test accuracy 为 73.8%、73.7%、73.6%、73.2%，int-8 quantization 为 74.1%，clustering 16/8/4 为 73.7%、72.7%、70.8%（来源：Table 1）。

### 4.3 Evaluation Results

在 pruning 上，`CompLeakNR` 对高 sparsity 模型的攻击效果下降。VGG16+Mini-ImageNet 上，`RMIA` 的 TPR @ 0.1% FPR 从原模型 3.4% 降到 90% pruned model 的 2.3%，AUC 从 73.7% 降到 70.1%（来源：Table 2）。

在 quantization 上，int 8-bit QAT 后多数 `CompLeakNR` 指标与原模型接近，Balanced Accuracy 差异多在 1.5% 以内；例如 `RMIA` 对原模型和 int-8 模型的 Balanced Accuracy 分别为 66.9% 和 66.4%，AUC 分别为 73.7% 和 72.9%（来源：Table 3）。

在 weight clustering 上，cluster 数减少时 `CompLeakNR` 效果下降；4 clusters 时 clustered model 的泄漏低于原模型，16 clusters 时接近原模型（来源：Table 4）。总体结论是：单独看一个压缩模型，高压缩版本不一定比原模型更泄漏，但这掩盖了压缩引起的 members/non-members 变化差异。

## 5. CompLeakSR

`CompLeakSR` 关注 single-reference scenario：攻击者同时访问 original model 和一个 compressed model，用压缩前后 posterior 的变化构造更强的 membership signal。

### 5.1 Design Insight

作者用 KL divergence 比较同一样本在 original MobileNetV2 和 40% pruned MobileNetV2 上的 posterior 差异，发现压缩对 members 的 posterior 影响比对 non-members 更明显（来源：Figure 2）。这说明即使单个压缩模型的传统 MIA 指标不高，压缩造成的输出变化本身仍携带 membership information。

### 5.2 Attack Methodology

`CompLeakSR` 流程包括 shadow model training、posterior generation、meta-data construction、attack meta-classifier training、membership inference（来源：Figure 3）。

meta-data construction 有两种主方法：先按 original posterior 降序排序并同步重排 compressed posterior；方法 1 直接拼接排序后的 `Pos' || Pcs'`；方法 2 进一步拼接 ground truth one-hot label，即 `Pos' || Pcs' || y`。攻击 meta-classifier 使用 binary cross-entropy 训练。

### 5.3 Evaluation Results

在 pruning 上，`CompLeakSR` 全面超过 `CompLeakNR`。VGG16+Mini-ImageNet 上，60% pruned model 的 `CompLeakSR` 最佳 AUC 为 93.2%，而原模型上最佳 `CompLeakNR` AUC 为 73.7%；90% pruned model 上，最佳 TPR @ 0.1% FPR 从 `CompLeakNR` 的 2.3% 提升到 25.5%（来源：Table 2）。

在 quantization 上，`CompLeakSR` 显著放大泄漏。VGG16+Mini-ImageNet 的 int-8 模型中，`CompLeakSR` 最高 TPR @ 0.1% FPR 为 81.0%，Balanced Accuracy 为 91.1%，AUC 为 98.3%；对应 `CompLeakNR` 最佳值仅为 3.2%、66.4%、72.9%（来源：Table 3）。

在 weight clustering 上，`CompLeakSR` 同样显著优于 `CompLeakNR`。例如 VGG16+Mini-ImageNet 的 16 clusters 场景中，`CompLeakSR` 最高 TPR @ 0.1% FPR 为 67.2%，Balanced Accuracy 为 93.2%，AUC 为 98.7%；而原模型上 `RMIA` 为 3.4%、66.9%、73.7%（来源：Table 4）。

### 5.4 Discussion

作者进一步分析哪些样本在压缩后变得 vulnerable。Figure 4 显示，从原模型攻击失败转为压缩后攻击成功的样本中，大多数是 members；Mini-ImageNet 成员/非成员各 8000，CIFAR-10 成员/非成员各 13500，实验设定 pruning level 为 0.9、cluster 数为 8（来源：Figure 4）。

作者还用 KNN-Shapley 衡量样本重要性，发现 vulnerable members 在总体 member set 中更重要，说明压缩不只是增加可被识别的成员数量，还更容易暴露高价值训练样本（来源：Figure 5）。

对 DP-SGD 防御，作者用 Opacus，参数为 δ=1e-5、C=1、noise multiplier σ∈{0.2,0.5}。DP-SGD 会降低所有 MIA 效果，但 `CompLeakSR` 仍最强：在 70%-pruned ResNet18+Mini-ImageNet 上，`CompLeakSR 2` Balanced Accuracy 从无防御 86.5% 降到 σ=0.2 的 73.4% 和 σ=0.5 的 71.6%，AUC 从 93.9% 降到 81.2% 和 79.2%（来源：Table 16）。

### 5.5 Ablation Study

fine-tuning 数据量会影响泄漏。作者将 fine-tuning subset `Df` 设为原训练集的 90%、50%、10%，并比较 `Df` 与未参与 fine-tuning 的 `Dnf`。结果显示 `Df` 泄漏高于 `Dnf`，且 `Nf` 越小差距越明显；例如 `CompLeakSR 2` 在 10% fine-tuning 时对 `Df/Dnf` 的 Balanced Accuracy 为 64.2%/61.0%，AUC 为 67.9%/64.8%（来源：Table 5）。

## 6. CompLeakMR

`CompLeakMR` 研究 multiple-reference scenario：同一原模型派生多个 compressed models 时，不同压缩版本会以略有差异的方式泄漏成员信息，聚合这些差异会进一步放大 MIA。

### 6.1 Adversarial Knowledge

Adversary 1 可访问 original model 和多个 compressed models，并知道各压缩模型的 sparsity level 或 model size。

Adversary 2 更严格，只能访问多个 compressed models，不能访问 original model；其他条件与 Adversary 1 相同。

### 6.2 Attack Methodology

`CompLeakMR` 聚合两类信号（来源：Figure 6）。第一类是 posterior concatenation：Adversary 1 查询多个 `CompLeakSR` attack meta-classifiers 得到 meta-posteriors 并拼接；Adversary 2 不能训练 `CompLeakSR`，因此直接拼接多个 compressed models 的 posteriors。

第二类是 loss concatenation：将同一样本输入多个不同压缩程度的模型，计算 cross-entropy loss 并按压缩程度拼接。作者观察到随着 pruning sparsity 增加，members 的 loss 上升，而 non-members 的 loss 波动，这提供了额外区分信号（来源：Figure 8）。t-SNE 结果也显示，加入 loss 后 members 与 non-members 的分布更可分（来源：Figure 7）。

### 6.3 Evaluation

多压缩模型设置中，pruning 使用 L={60%,70%,80%,90%}，clustering 使用 N={4,8,16}。在 Adversary 1 下，`CompLeakMR` 明显优于单个 `CompLeakSR`。Mini-ImageNet 上，pruning 组合达到 61.3% TPR @ 0.1% FPR、94.8% Balanced Accuracy、98.9% AUC；三类压缩操作共 8 个模型组合达到 95.7%、98.8%、99.9%（来源：Table 6）。

在 Adversary 2 下，即使没有 original model，多个 compressed models 仍能提升攻击。Mini-ImageNet 上，三类压缩操作组合达到 8.8% TPR @ 0.1% FPR、71.4% Balanced Accuracy、80.6% AUC，相对单压缩模型 SAMIA 最优结果分别提升 7.5%、9.7%、14.2%（来源：Table 7）。

### 6.4 Ablation Study

压缩模型数量越多，`CompLeakMR` 越强。Mini-ImageNet pruning 场景中，使用 `{60%}` 一个模型时 TPR @ 0.1% FPR、Balanced Accuracy、AUC 为 40.2%、85.8%、93.9%；使用 `{60%,70%,80%,90%}` 四个模型时提升到 61.3%、94.8%、98.9%（来源：Table 8）。

## 7. Discussion

作者通过 Compression vs Duplication 排除“只是多个模型聚合导致攻击变强”的解释。使用同架构但不同 training hyperparameters 的 duplicated models 时，`CompLeakSR` 和 `CompLeakMR` 只带来较小提升；而真实 compression 场景中增益显著。例如 duplication 下 `CompLeakMR` Balanced Accuracy 为 73.1%、AUC 为 83.0%，而 pruning 多版本下为 94.8%、98.9%（来源：Table 17）。

作者也解释为何 RMIA 在 `CompLeakSR` 中不够有效：RMIA 主要依赖 true-class confidence，而本文方法使用 full softmax information，能捕获更细粒度的 compression-induced membership signal。70%-pruned VGG16+Mini-ImageNet 上，`CompLeakSR (RMIA)` accuracy 为 67.1%，低于本文 full softmax 方法的 84.2%（来源：正文，Section 7）。

在 mid-sized foundation models 上，作者 fine-tune BERT-base 和 GPT-2 进行 SST-5 classification，训练 30 epochs；BERT-base 删除 6 个不重要层，GPT-2 删除 1 个不重要层，并使用 dynamic quantization 转 int 8-bit（来源：Section 7）。结果显示 pruning 有时削弱 `CompLeakNR`，但 `CompLeakSR` 仍可达到最高表现；dynamic quantization 因无 retraining，会降低 MIA 能力，尤其 BERT 成员预测准确率下降约 33%（来源：Table 9，Figure 9，正文 Section 7）。

作者还讨论其他隐私威胁：compression-induced leakage 可能增强 white-box MIA、property inference attack 和 model inversion attack，因为压缩会改变 gradients、activations、memorization-related properties 和 decision boundaries。

潜在缓解包括：使用 auxiliary dataset fine-tune 压缩模型，避免再次记忆原训练集；优先采用无需 fine-tuning 的 post-training quantization；只暴露 hard label 而非 full posterior vector，以减少攻击者可利用的输出信息。

## 8. Limitation

主要限制是 large-scale generative models。作者认为 `CompLeak` 依赖底层任务本身可被 MIA 攻击；对于大规模 LLM generative tasks，已有研究显示 MIA 往往接近随机猜测，因为训练语料巨大、训练轮次相对少、overfitting 较低。此外，LLM 压缩常用 post-training quantization，不额外 fine-tuning，因此进一步记忆训练样本的空间有限（来源：Section 8）。

## 9. Conclusion

文章总结称，`CompLeak` 是首个针对 pruning、quantization、weight clustering 三类常用商业压缩操作的系统性隐私评估框架。`CompLeakSR` 证明压缩操作会增加 membership leakage，`CompLeakMR` 进一步证明多个压缩模型会聚合并放大泄漏。大量实验覆盖不同 architectures、datasets 和压缩设置，支持“model compression exacerbates privacy leakage”的核心结论。

## Ethical Considerations

作者认为利益相关方包括 model providers、训练数据用户和 malicious actors。虽然使用 TensorFlow Lite 等商业工具，但泄漏来自通用 compression techniques，而非特定实现。作者强调 `CompLeak` 目标是帮助服务商审计压缩模型隐私风险，同时承认该技术可能被滥用，因此建议结合 differential privacy、限制 full posterior 输出、使用 auxiliary dataset fine-tuning、降低 overfitting 等措施后再发布 query APIs（来源：Ethical Considerations）。

## Open Science

作者声明所用 CIFAR-10、CIFAR-100、Mini-ImageNet、Tiny-ImageNet 均为开源数据集；`CompLeak` 源代码通过 Figshare DOI 公开：`https://doi.org/10.6084/m9.figshare.30904289`（来源：Open Science）。

## Appendix A. Datasets Description

CIFAR-10 包含 60,000 张 32×32 彩色图像，10 类，50,000 train / 10,000 test；CIFAR-100 同为 60,000 张 32×32 图像，100 类；Mini-ImageNet 是 ImageNet 子集，100 类，每类 600 张 84×84 彩色图像；Tiny-ImageNet 包含 100,000 张 64×64 图像，200 类，每类 500 张（来源：Appendix A）。

## Appendix B. Other Meta-data Construction Methods and Performance

附录测试了 direct concatenation `Pos || Pcs || y` 和 L2 distance `||Pos-Pcs||2 || y`。在 clustered MobileNetV2+Tiny-ImageNet、8 clusters 上，L2 distance with RF 的 TPR @ 0.1% FPR、Balanced Accuracy、AUC 为 36.7%、69.5%、76.1%，direct concatenation with RF 为 18.1%、80.5%、89.5%（来源：Table 10）。

## Appendix C. Evaluation of CompLeakNR and CompLeakSR for Other Datasets

附录在 Tiny-ImageNet、CIFAR-10、CIFAR-100 上补充验证。Tiny-ImageNet+MobileNetV2 pruning 中，`CompLeakSR` 明显强于 `CompLeakNR`，例如 40% pruning 下 `CompLeakSR 1 (RF)` 达到 54.4% TPR @ 0.1% FPR、91.9% Balanced Accuracy、97.7% AUC（来源：Table 11）。

CIFAR-10+ResNet18 pruning 中，整体攻击效果较低，但 `CompLeakSR` 仍多优于 `CompLeakNR`；80% pruning 下 `CompLeakSR 2 (RF)` Balanced Accuracy/AUC 为 72.2%/77.2%（来源：Table 12）。

Quantization 其他数据集结果显示，CIFAR-100+ResNet50 上 `CompLeakSR` 提升有限，但 Tiny-ImageNet+MobileNetV2 上提升显著，`CompLeakSR 2 (RF)` 达到 62.9% TPR @ 0.1% FPR、97.0% Balanced Accuracy、99.5% AUC（来源：Table 13）。

Weight clustering 其他数据集也支持压缩诱发额外泄漏，但低 overfitting 的 CIFAR-10+ResNet18 上提升更温和；作者指出该模型 train/test accuracy 为 96%/85%，对 MIA 更具挑战（来源：Table 14，Section C.3）。

## Appendix D. Attack Against DP-SGD

DP-SGD 防御能降低攻击性能，但不能消除 compression-induced leakage。70%-pruned ResNet18+Mini-ImageNet 上，`CompLeakSR 2` 的 TPR @ 0.1% FPR 从无防御 40.4% 降到 σ=0.2 的 13.2% 和 σ=0.5 的 10.2%，但仍高于 `CompLeakNR`（来源：Table 16）。

## Appendix E. Ablation Study

overfitting 越高，所有 MIA 越强。CIFAR-10+ResNet18 的 80% pruning 中，overfitting level `Lo=29%` 时 `CompLeakSR 2` Balanced Accuracy/AUC 为 72.2%/77.2%；`Lo=10%` 时降为 61.7%/65.4%（来源：Table 18）。

数据集复杂度也影响泄漏。相同 VGG16 架构下，`CompLeakSR` 在 Mini-ImageNet 上明显强于 CIFAR-10；作者推测复杂数据集使 compression-induced variation 在 members 和 non-members 间更明显（来源：Table 19，Appendix E）。

## Appendix F. Performance of Individual Component

`CompLeakMR` 的 posterior concatenation 是主要贡献，loss concatenation 单独较弱，但二者结合最强。Adversary 1 下，Loss-only 的 TPR @ 0.1% FPR、Balanced Accuracy、AUC 为 1.0%、72.0%、73.7%；Posterior-only 为 55.6%、93.6%、98.3%；Loss & Posterior 为 61.3%、94.8%、98.9%（来源：Table 20）。

## Appendix G. Other Results

附录给出 Compression vs Duplication、BERT/GPT-2 prediction accuracy 和三类压缩操作的权重矩阵示意。Figure 9 显示 BERT/GPT-2 在 SST-5 上经过 pruning 和 quantization 后的 train/test accuracy 变化；Figure 10 展示 pruning、quantization、weight clustering 对同一权重矩阵的具体表示变化（来源：Figure 9，Figure 10）。