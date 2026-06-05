## 总体概括

这篇文章的大致领域是机器学习隐私攻击，具体关注 Membership Inference Attack (MIA)，即判断某个样本是否属于目标模型的训练集。它要解决的问题是：现有 SOTA MIA，尤其是 LiRA、PMIA 等 shadow-model-based attacks，通常需要训练上百个 shadow models，计算成本很高，并且这些 shadow models 是 target-agnostic，不能充分捕获目标模型自身的 member/non-member 行为差异。

作者提出 Imitative Membership Inference Attack (IMIA)。核心思想是用 target-informed imitative training 替代传统 shadow training：先训练 imitative out models 来模仿目标模型在非成员样本上的输出行为，再通过 pivot data 继续训练得到 imitative in models，从而用少量模型估计目标模型对 member 与 non-member 的行为差异。IMIA 在 non-adaptive/offline setting 和 adaptive/online setting 下都可使用。

实验覆盖 MNIST、Fashion-MNIST、CIFAR-10、CIFAR-100 四个图像数据集，以及 Purchase、Texas 两个非图像数据集；模型包括 ResNet、VGG16、DenseNet121、MobileNetV2 和 MLP。主要结论是：IMIA 在 low FPR 区间显著优于现有 MIAs，同时只使用 N=10 个 imitative models，运行时间通常比 PMIA 或 LiRA 减少约 95% 以上。例如在 ResNet non-adaptive setting 下，IMIA 在 Fashion-MNIST 的 TPR@0%FPR 为 2.52%，而最强 baseline PMIA 为 0.25%，相对提升 908%；在 CIFAR-10 上 IMIA 运行约 6.72 小时，而 PMIA 约 143.08 小时，计算减少 95.30%（来源：Table 1, Table 3）。

## 1. Introduction

论文指出，MIA 已成为评估 ML 模型训练数据隐私泄漏的重要工具，并与 Differential Privacy (DP) 等隐私概念密切相关。黑盒 MIA 通常利用目标模型对 training instances 与 non-training instances 的输出差异，例如 confidence score、loss 或 entropy。主流高性能方法依赖 shadow training：训练许多 shadow models，用它们估计某个 query instance 作为 member 或 non-member 时的 score distribution。

作者认为现有方法的关键瓶颈是 target-agnostic shadow training：shadow models 只学习数据分布上的一般 member/non-member 模式，而不是目标模型 fθ 的具体行为差异。这会导致 score distributions 方差大、in/out 分布重叠多，尤其在 hard-to-attack instances 上难以区分。Figure 1 展示了 CIFAR-100 上不同攻击难度样本的 scaled confidence score 分布：传统 shadow models 的分布更宽、尾部更长，而 imitative models 的 in/out 分布更稳定且更可分（来源：Figure 1）。

IMIA 的贡献包括：提出 target-informed imitative training；在多数据集、多模型、多威胁模型下系统评估；并分析 IMIA 的优势来自 imitative training 本身。作者特别强调，IMIA 不只是 standard model distillation，因为它使用面向 membership signal 的 weighted logits matching，并同时建模 imitative in 与 imitative out 行为。

## 2. Problem Definition and Threat Models

论文定义的任务是黑盒 membership inference：目标模型 fθ: X → Δc 是 neural network classifier，攻击者只能查询 softmax output probabilities，不能访问模型参数。Canonical Membership Inference Security Game 中，challenger 训练目标模型后，从训练集抽取 member set Da，并从数据分布抽取 disjoint nonmember set Db，构成 Dquery = Da ∪ Db；攻击者需要判断 Dquery 中哪些样本属于训练集。

论文区分两个 threat models：

Non-Adaptive Setting，也称 offline setting。攻击者必须在看到 Dquery 之前训练 shadow/imitative models，因此通常只能得到 query instance 的 out behavior。论文主要关注此设置，因为它更符合实际隐私审计场景：攻击者需要对一批 membership queries 作答，而不能为每个 query 重新训练模型。

Adaptive Setting，也称 online setting。攻击者可以在看到 Dquery 后训练模型，因此可以为每个 query instance 构造包含或不包含该样本的训练集，估计 in/out behavior。论文认为该设置计算成本高、实践性较弱，但仍展示 IMIA 可以适配并取得 SOTA 性能。

作者指出现有 SOTA 方法成本很高：LiRA 和 PMIA 通常建议训练 256 个 shadow models；官方 LiRA 在 CIFAR-10 上一次攻击约需 6 天 A100 GPU 时间（来源：正文，Section 2）。论文沿用 MIA 文献中的常见假设：攻击者可从同一数据分布 D 采样；adaptive setting 中 Dadv^adapt = Dquery；non-adaptive setting 中 Dadv^non-adapt 与 Dquery 不相交。

## 3. Imitative Membership Inference Attack

### 3.1 Attack Method

IMIA 使用的 membership signal 是 scaled confidence score：

φ(f(x)y) = log(f(x)y) - log(max y'≠y f(x)y')

其中 f(x)y 是 true class y 的输出概率，max y'≠y 是最高错误类别概率。该 signal 沿用 LiRA 等工作，被认为比单纯 output loss 更适合 MIA（来源：正文，Section 3.1）。

IMIA 的 imitation loss 是一种 weighted logits matching。它最小化 imitative model fψ 与 target model fθ 的 log output 差异，并对两个最关键类别赋予更高权重：ground-truth class y 和目标模型预测的最高错误类别 argmax y'≠y fθ(x)y'。该设计与 scaled confidence score 对齐，使 imitative model 更关注 membership inference 所需的 logits 结构（来源：Equation 2，Section 3.1）。

在 non-adaptive setting 中，由于 query instances 在训练 imitative models 时不可见，IMIA 使用 pivot data 近似 query 的 in behavior。pivot dataset Dpivot 从攻击者数据 Dadv^non-adapt 中选取：默认每个 class 选择目标模型 loss 最低的 k=100 个样本。作者要求 pivot data 覆盖所有 classes，并帮助 imitative models 快速收敛（来源：正文，Section 3.1）。

Algorithm 1 描述 imitative training 的两阶段流程。第一阶段先用 cross-entropy warm-up，然后用 imitation loss 在 Dimitate 上训练 imitative out model；第二阶段从 warmup checkpoint 出发，在 Dpivot 上继续用 cross-entropy 训练 T2 epochs，得到 imitative in model。默认设置中，MNIST/Fashion-MNIST 的 Twarmup=50，CIFAR-10/CIFAR-100 的 Twarmup=80，T1=100，T2=20（来源：Algorithm 1；正文，Section 4.1）。

Algorithm 2 和 Figure 2 给出 non-adaptive IMIA 工作流。Prepare phase 中，攻击者选 pivot data 并训练 N 对 imitative out/in models；Inference phase 中，攻击者对 query instance (x,y) 收集 imitative out models 的 out score distribution，再从同类 pivot samples 中找 proxies 来近似 in score distribution，最后计算：

Λ = (sobs - mean(Sout))² - (sobs - mean(Sin))²

其中 sobs 是目标模型对 query 的 scaled confidence score。Λ 可理解为 fixed-variance Gaussian likelihood ratio test 的非参数形式（来源：Algorithm 2；Figure 2）。

在 adaptive setting 中，IMIA 不需要 pivot/proxy。Algorithm 3 中，攻击者直接为 query instance 训练包含与不包含该样本的 imitative in/out models，并用两组 score means 计算同样的 Λ。论文还说明该流程可像 LiRA 一样并行到整个 Dquery：让每个 query instance 出现在 N/2 个训练子集中，从而用同一批 N 个 imitative models 推断所有 queries（来源：Algorithm 3；正文，Section 3.1）。

### 3.2 Discussion of IMIA

IMIA 采用 non-parametric modeling，是因为 LiRA、PMIA 等 parametric likelihood-ratio 方法需要大量 shadow models 才能可靠估计 distribution parameters。IMIA 直接用 target score 到 in/out mean 的 squared distance 差异，避免高成本参数估计，因此能用少于 5% 的计算成本超过 SOTA MIAs（来源：正文，Section 3.2）。

作者也讨论了与 model distillation 的关系。IMIA 与 distillation 相关，但不同点包括：使用 tailored imitation loss，而不是标准 KL divergence；同时建模 member 与 non-member 行为，而非只构造 shadow out models；实验中 Attack-D、SeqMIA、GLiRA 等 distillation-based MIAs 明显弱于 IMIA（来源：正文，Section 3.2）。

## 4. Evaluation

### 4.1 Experimental Setup

主实验使用四个图像数据集：MNIST、Fashion-MNIST、CIFAR-10、CIFAR-100；额外实验使用 Purchase 和 Texas 两个非图像数据集。图像模型包括 ResNet、VGG16、DenseNet121、MobileNetV2；Purchase/Texas 使用 MLP。训练使用 SGD，learning rate=0.1，momentum=0.9，weight decay=5×10^-4，cosine learning rate schedule，并使用 data augmentation（来源：正文，Section 4.1）。

攻击 baselines 包括 LOSS、Entropy、Calibration、Attack-R、Attack-D、SeqMIA、LiRA、Canary、GLiRA、RMIA、RAPID、PMIA。评估指标为 TPR@0%FPR、TPR@0.1%FPR 和 Balanced Accuracy，其中论文强调 low-FPR TPR 是当前 MIA 文献更重视的指标（来源：正文，Section 4.1）。

IMIA 默认只训练 N=10 个 imitative models；CIFAR-10 和 CIFAR-100 上按照 prior work 对每个 instance 用 18 random augmentations 平均 membership score。结果报告为 10 次 runs 的平均值（来源：正文，Section 4.1）。

### 4.2 Evaluation of IMIA

在 ResNet non-adaptive setting 下，IMIA 在四个图像数据集上均超过所有 baselines。TPR@0%FPR 分别为 MNIST 1.01%、Fashion-MNIST 2.52%、CIFAR-10 1.45%、CIFAR-100 2.10%；最强 baseline PMIA 分别为 0.30%、0.25%、0.62%、0.89%。相对提升分别为 236.67%、908.00%、133.87%、135.96%。TPR@0.1%FPR 上，IMIA 也从 PMIA 的 0.77%、3.51%、1.84%、5.01% 提升到 1.86%、5.08%、3.42%、7.32%（来源：Table 1）。

在 ResNet adaptive setting 下，IMIA 同样优于 LiRA、Canary 等强 baselines。TPR@0%FPR 分别为 MNIST 1.33%、Fashion-MNIST 4.62%、CIFAR-10 2.33%、CIFAR-100 8.52%；对应最强 baseline 约为 0.80%、3.85%、1.31%、5.48%。TPR@0.1%FPR 也提升到 2.35%、7.10%、3.61%、19.82%（来源：Table 2）。

效率方面，IMIA 的运行时间显著更低。在 non-adaptive setting，CIFAR-10 上 IMIA 用 6.72 小时，而 PMIA 用 143.08 小时；CIFAR-100 上 IMIA 用 13.43 小时，而 PMIA 用 287.14 小时，计算减少约 95%。在 adaptive setting，CIFAR-10 上 IMIA 为 6.96 小时，LiRA 为 142.43 小时；CIFAR-100 上 IMIA 为 14.08 小时，LiRA 为 287.85 小时（来源：Table 3）。

MNIST runtime breakdown 显示，训练阶段是主要瓶颈。non-adaptive 下 PMIA preparation 为 14.22 小时、inference 为 0.09 小时，而 IMIA preparation 为 0.62 小时、inference 为 0.02 小时；adaptive 下 LiRA preparation 为 14.26 小时，而 IMIA 为 0.71 小时（来源：Table 4）。

在不同计算预算下，IMIA 在低资源场景尤其强；IMIAGaussian 在模型数量较少时弱于 IMIA，但在计算资源充足时可超过 IMIA，说明 imitative training 可与 parametric modeling 结合，在高预算下进一步提升攻击能力（来源：Figure 3）。

稳定性实验中，MNIST non-adaptive setting 下 IMIA 的 TPR@0%FPR 为 1.01±0.04，TPR@0.1%FPR 为 1.86±0.06，Balanced Accuracy 为 54.14±0.07；PMIA 对应为 0.30±0.11、0.77±0.18、53.23±0.17，说明 IMIA 相对方差更小、更稳定（来源：Table 5）。

### 4.3 Effectiveness of Imitative Training

作者首先验证 imitative models 是否更好地模仿 target model。方法是在 adaptive setting 下训练 256 个 shadow models 和 256 个 imitative models，收集 members/non-members 的 scaled confidence score distributions，并假设分布近似 Gaussian。若模型分布能真实拟合 target behavior，则 target score 的 normalized residual r=(s-μ)/σ 应接近 N(0,1)。

CIFAR-100 结果显示，imitative models 的 residual distributions 比 target-agnostic shadow models 更接近 standard normal distribution。成员样本中，shadow residual 的 std=2.82，而 imitative residual 的 std=1.02；非成员样本中，shadow residual 的 std=2.50，而 imitative residual 的 std=0.94（来源：Figure 4）。

作者还用 Wasserstein distance 衡量 in/out distributions 的可分性。imitative models 在所有数据集上均显著大于 shadow models：例如 CIFAR-10 从 0.06 提升到 0.47，CIFAR-100 从 0.21 提升到 0.82，Purchase 从 0.13 提升到 0.73，Texas 从 0.25 提升到 0.85。这说明 imitative training 更能放大 target model 对 members 与 non-members 的行为差异（来源：Table 6）。

### 4.4 Ablation Study

关于 imitative training 本身，作者比较 IMIAdistill 和 IMIAshadow。IMIAdistill 用标准 KL divergence model distillation 替代 imitation loss；IMIAshadow 用 target-agnostic shadow training 替代 imitative training。MNIST non-adaptive 下，IMIA 的 TPR@0%FPR 为 1.01%，IMIAdistill 为 0.83%，IMIAshadow 为 0.28%；CIFAR-10 non-adaptive 下分别为 1.45%、0.96%、0.54%。adaptive setting 下也有类似下降（来源：Table 7）。这说明 IMIA 的优势不是简单来自 distillation，而是来自针对 membership signal 的 imitative training。

softmax temperature 实验显示，从 hard labels 转向 soft labels 会提升性能。temperature=0 时，MNIST/CIFAR-10 的 TPR@0%FPR 为 0.72%/0.84%；temperature=1 时为 1.01%/1.45%；temperature=2 时 MNIST 略高到 1.04%，CIFAR-10 为 1.43%。作者认为标准 temperature=1 通常最好或接近最好（来源：Table 8）。

pivot selection 实验显示，在 MNIST 上按 target loss 最低样本选 pivot 始终优于 random selection。例如 k=100 时，loss-based selection 的 TPR@0%FPR/TPR@0.1%FPR 为 1.01%/1.86%，random selection 为 0.91%/1.79%。k 从 50 到 1,000 时性能较稳定（来源：Table 9）。

imitation loss weighting 策略中，square root weighting 是默认且整体最优。MNIST/CIFAR-10 non-adaptive 下，uniform 的 TPR@0%FPR 为 0.85%/1.07%，square root 为 1.01%/1.45%；adaptive 下 uniform 为 1.01%/1.98%，square root 为 1.33%/2.33%。linear weighting 过强时可能使训练不稳定（来源：Table 10）。

训练 epoch 消融显示，T2=20 是较好折中。non-adaptive CIFAR-10 上 T2=10、20、50、100 的 TPR@0%FPR 分别为 1.34%、1.45%、1.38%、1.42%；adaptive CIFAR-10 上分别为 1.96%、2.33%、2.32%、2.30%。作者认为 T2 太小不足以学习 target-informed behavior，太大可能逐渐遗忘 imitation 阶段学到的目标行为（来源：Table 11）。

membership signal 消融显示，loss 明显弱于 probability 和 pre-softmax。CIFAR-10 non-adaptive 下，loss/probability/pre-softmax 的 TPR@0%FPR 分别为 0.51%、1.45%、1.57%；adaptive 下分别为 0.48%、2.33%、2.35%。作者建议在可用时使用 pre-softmax activation，因为数值更稳定且计算更简单（来源：Table 12）。

### 4.5 Additional Investigations

在非图像数据集上，IMIA 仍优于 baselines。non-adaptive setting 下，Purchase/Texas 的 TPR@0%FPR 分别为 0.51%/0.82%，而 PMIA 为 0.05%/0.42%；TPR@0.1%FPR 分别为 9.54%/10.61%，而 PMIA 为 2.28%/5.72%（来源：Table 13）。adaptive setting 下，IMIA 在 Purchase/Texas 的 TPR@0%FPR 为 1.98%/10.98%，TPR@0.1%FPR 为 16.57%/24.88%，均超过 LiRA/Canary 等 baselines（来源：Table 14）。

作者指出非图像数据集上的攻击整体弱于 CIFAR-100，原因可能是 overfitting 更小。例如 Purchase 模型 train/validation accuracy 为 97.7%/79.5%，而 CIFAR-100 ResNet 为 99.4%/68.9%，后者 generalization gap 更大，更容易被 MIA 利用（来源：Table 17；正文，Section 4.5）。

DP-SGD 防御实验显示，DP-SGD 会显著降低 IMIA 成功率，同时也降低模型准确率。CIFAR-10 non-adaptive 下，无防御模型 accuracy 为 90.41%，IMIA TPR@0.1%FPR 为 3.42%；只做 gradient clipping、σ=0 时 accuracy 降为 81.46%，TPR 降为 1.57%；σ=1.0、ε=4 时 accuracy 为 32.10%，TPR 为 0.12%（来源：Table 15）。adaptive setting 中，σ=0.2 时 IMIA TPR@0.1%FPR 为 0.34%，仍高于其他攻击；σ=0.5 时为 0.18%，攻击差距缩小（来源：Table 16）。

## 5. Related Work

论文将相关工作分为 MIA 基础、non-adaptive MIAs、adaptive MIAs、model distillation in MIAs 和 evaluation of MIAs。早期 MIA 由 Shokri et al. 提出，并引入 shadow training；后续扩展到 white-box、black-box、label-only access、knowledge distillation 等场景。

Non-adaptive MIAs 包括基于 score functions、difficulty calibration、loss trajectory、model distillation、quantile regression 和 hypothesis testing 的方法，但它们通常依赖 target-agnostic shadow training，并且需要大量 shadow models。Adaptive MIAs 能对 query instance 做更强的行为分析，如 LiRA/Canary 的 parametric hypothesis testing，但实践成本高。

对于 model distillation in MIAs，作者指出已有方法主要用于训练 shadow out models 或模拟 target learning dynamics，通常只建模 non-member behavior。IMIA 的区别是用 tailored imitation loss 同时建模 in/out behavior，从而提升攻击效率和效果。评估上，论文遵循当前共识，重视 TPR at very low FPR，而不只看 balanced accuracy。

## 6. Conclusion

论文提出 IMIA，一种基于 imitative training 的 Membership Inference Attack。它通过 target-informed imitative models 替代传统 target-agnostic shadow models，降低 score variance，并更有效捕获 target model 的 member/non-member behavioral discrepancy。大量实验表明，IMIA 在 non-adaptive 和 adaptive settings 中都超过现有 SOTA MIAs，并且计算成本低得多。

论文的主要限制是实验集中在 classification models，对 generative models、LLMs 或 diffusion models 的泛化尚未探索。作者认为 IMIA 为更高效、实际的隐私审计提供了新方向，同时也提示现有 ML 模型可能面临更强的 membership privacy 风险。

## Ethical Considerations

作者强调，IMIA 揭示的是 ML 模型隐私漏洞，应被用于安全审计和隐私保护，而不应被恶意利用。论文认为此类攻击方法的负责任使用可以帮助研究者和系统部署者更准确评估数据泄漏风险，并推动更强的防御机制。

## Open Science

论文提供了开源 artifact：代码仓库位于 `https://github.com/zealscott/IMIA`，并归档在 Zenodo `https://doi.org/10.5281/zenodo.17885393`（来源：Open Science）。

## Appendix A. Experimental Setups

### A.1 Dataset Description

MNIST 包含 60,000 张训练图像和 10,000 张测试图像，10 类 28×28 grayscale digits；Fashion-MNIST 同样为 60,000/10,000 图像，10 类 fashion items；CIFAR-10 为 60,000 张 32×32 color images、10 类；CIFAR-100 为 60,000 张 32×32 color images、100 类；Purchase 有 197,324 个 600-dimensional shopping records，并聚类为 100 类；Texas 有 67,330 个 patient records、6,170 binary features，使用最常见的 100 个 procedures 作为 labels（来源：Appendix A.1）。

### A.2 Accuracy of the Trained Target Model

作者设置 validation accuracy thresholds 来决定是否重训目标模型：MNIST/FMNIST 至少 0.8，CIFAR-10 至少 0.6，CIFAR-100 至少 0.4。ResNet 的 train/validation accuracy 分别为 MNIST 100.0%/99.5%、FMNIST 100.0%/94.8%、CIFAR-10 99.7%/90.4%、CIFAR-100 99.4%/68.9%；MLP 在 Purchase/Texas 上分别为 97.7%/79.5%、96.5%/78.7%（来源：Table 17）。

### A.3 Number of Shadow Models of Baselines

baseline shadow model 数量遵循原论文或性能饱和设置：Calibration 和 SeqMIA 使用 10 个 shadow models；Canary、GLiRA、RMIA、RAPID 使用 128 个；Attack-R、Attack-D、LiRA、PMIA 使用 256 个。IMIA 使用 N=10 个 imitative models（来源：Appendix A.3；正文，Section 4.1）。

## Appendix B. Additional Experimental Results

### B.1 Additional Ablation Studies

query budget 实验显示，多次 augmented queries 可显著提高攻击效果，且约 18 次后趋于稳定。CIFAR-10 non-adaptive TPR@0%FPR 从 1 query 的 0.73% 提升到 18 queries 的 1.45%；CIFAR-100 adaptive 从 5.54% 提升到 8.52%（来源：Table 19）。

architecture mismatch 实验显示，当 imitative model architecture 与 target model 不同时，攻击性能会下降但幅度有限；作者认为 imitative training 迫使不同架构模型学习相似预测模式，因此具有一定鲁棒性（来源：Figure 5）。

distribution shift 实验中，target model 训练于 CIFAR-10，而 imitative models 使用 CINIC-10 中 ImageNet 部分时，TPR@0.1%FPR 明显下降，但 balanced accuracy 仍保持较强表现。作者将下降归因于 adversary data 与 target data 分布差异导致 imitative models 和 proxies 的近似误差累积（来源：Figure 6）。

### B.2 Incorporating with CMIA

CMIA 是一种 attack-agnostic framework，可通过 cascading iterations 提升 shadow-based MIA。IMIA 与 CMIA 结合后性能继续提升，但提升幅度小于 LiRA，因为 IMIA 本身已经通过 imitative training 训练 target-informed models。9 次 cascading iterations 后，CIFAR-100 上 LiRA/IMIA 的 TPR@0%FPR 分别为 10.62%/11.45%，但 LiRA 运行 2562.3 小时，IMIA 为 120.9 小时，IMIA 仍约低 20 倍计算成本（来源：Table 20）。

### B.3 Impact of Relaxing Assumptions

关于 equal-size assumption，作者说明 IMIA 不依赖 query set 中 member/non-member 数量相等，因为 imitative model 训练独立于 query composition，TPR@0%FPR 也不受类别平衡影响。关于 disjoint assumption，如果 query instance 也出现在 adversary dataset 中，IMIA 可丢弃包含该样本的 imitative out models，仅使用未包含该样本的模型。

overlap ratio 实验显示性能稳定。MNIST/CIFAR-10 在 overlap ratio=0 时 TPR@0%FPR 为 1.01%/1.45%；overlap ratio=1/3 时为 1.08%/1.57%，没有性能崩溃（来源：Table 21）。

### B.4 Experiments on Other Models

除 ResNet 外，IMIA 在 VGG16、DenseNet121、MobileNetV2 上也保持优势。VGG16 non-adaptive 下，CIFAR-100 的 IMIA TPR@0%FPR 为 5.18%，PMIA 为 2.55%；DenseNet121 下，CIFAR-10 的 IMIA 为 4.51%，PMIA 为 1.44%；MobileNetV2 下，Fashion-MNIST 的 IMIA 为 2.80%，PMIA 为 0.15%（来源：Table 22, Table 23, Table 24）。