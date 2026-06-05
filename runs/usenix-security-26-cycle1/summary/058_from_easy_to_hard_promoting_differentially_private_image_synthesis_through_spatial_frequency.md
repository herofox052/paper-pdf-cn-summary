## 总体概括

这篇文章的大致领域是 Differentially Private (DP) image synthesis，即在差分隐私约束下生成可用于共享和下游训练的合成图像。

它要解决的问题是：现有不依赖 public resources 的 DP image synthesis 方法通常只依赖 DP-SGD 或 DP-FETA 的 “central images” warm-up；后者主要捕获简单 spatial features，在复杂图像数据集上能力有限。作者希望在不使用 public datasets 或 pre-trained models 的前提下，提高 DP synthetic images 的 fidelity 和 utility。

研究动机是：frequency features 能捕获 global structures 和 textures，复杂度介于 spatial features 与 full images 之间，因此适合构成更细粒度的 curriculum learning 路径。作者提出从 “spatial features → frequency features → images” 的 easy-to-hard 顺序来辅助 DP-SGD。

核心方法是 FETA-Pro：先用带 DP noise 的 central images 做 spatial-domain warm-up；再提取带 DP noise 的 Random Fourier Features，并训练一个 one-step GAN generator 作为 auxiliary generator，生成与 noisy frequency features 对齐的图像；最后用这些 warm-up 后的 diffusion model 在 sensitive images 上通过 DP-SGD fine-tuning。该设计把 spatial 与 frequency 两类 shortcut 转换到统一的 image representation 上，并结合 GAN 与 diffusion model 的优势（来源：Figure 1，Algorithm 1，Algorithm 2）。

重要成果包括：在 MNIST、F-MNIST、CIFAR-10、CelebA、Camelyon 五个数据集上，ε = 1 时 FETA-Pro 相比 SOTA DP-FETA 平均 FID 降低 25.7%，downstream classification Acc 提高 4.1%；在 CelebA 和 Camelyon 上，FID 分别从 DP-FETA 的 60.2、52.8 改进到 48.0、31.0（来源：Table 4，正文 Section 5.1）。此外，FETA-Pro 相比 DP-FETA 在 CIFAR-10 上只增加约 0.06 小时 warm-up 时间，即约 0.3% 训练时间开销，且不增加 peak GPU memory（来源：Table 8，正文 Section 6.3）。

## 1. Introduction

作者首先指出，privacy-preserving image synthesis 旨在生成保留真实图像统计特性的人工图像，从而降低数据共享中的隐私风险。DP image synthesis 用 Differential Privacy 为这种合成过程提供形式化隐私保证。许多高性能方法依赖 public datasets、pre-trained models 或 foundation model APIs，但 public resources 可能包含隐私风险，且 public data 与 sensitive data 分布不匹配时效果会变差。

文章把 DP-FETA 视为近期范式转变：它不是只改进 DP-SGD 本身，而是用 “central images” 作为 training shortcuts 来 warm up diffusion synthesizer，然后再用 DP-SGD fine-tuning。但 DP-FETA 的 central images 只表达粗粒度 spatial characteristics，在样本差异较大的复杂数据集上受限。

FETA-Pro 的基本思路是引入 frequency features 作为额外 training shortcuts。frequency features 能表达 global structures 和 textures，与 central images 捕获的 shape/color 等 spatial features 互补；同时其复杂度位于 spatial features 与 full images 之间，适合构成 “spatial features → frequency features → images” 的 curriculum（来源：Figure 2，Table 2，正文 Section 1）。

作者列出两个主要挑战：第一，spatial features 和 frequency features 处在不同域中，难以直接联合训练；FETA-Pro 通过 auxiliary generator 把 noisy frequency features 转换成 synthetic images，使 diffusion synthesizer 在统一的 image representation 上学习。第二，diffusion models 不适合作为 auxiliary generator，因为 diffusion 的多步去噪过程中很难定义每一步的目标 frequency features；因此 FETA-Pro 使用 one-step GAN generator 作为 auxiliary generator（来源：Figure 1，正文 Section 1）。

贡献包括：提出 spatial-frequency curriculum；把 GAN 与 diffusion model 组合进 DP image synthesis pipeline；在五个数据集上系统验证 FETA-Pro 的 fidelity、utility、convergence 和资源开销优势（来源：Table 1，Table 4，Table 8）。

## 2. Backgrounds

### 2.1 Differential Privacy

本节介绍 Differential Privacy、DP-SGD 和 DP image synthesis。DP 定义为：随机机制 Q 对任意相邻数据集 D 和 D′ 满足 `(ε, δ)-DP`，其中较小 ε 表示更强隐私保护，δ 表示隐私保证失效概率。DP 的 post-processing property 保证只依赖 DP 输出的后处理不会增加额外 privacy loss。

DP-SGD 通过 Poisson sampling、gradient clipping 和 Gaussian noise 来训练模型。每次迭代中，对 sampled mini-batch 的梯度裁剪到范数 C，再加入 Gaussian noise 后更新参数。本文使用 Rényi DP (RDP) 追踪隐私损失（来源：正文 Section 2.1）。

DP image synthesis 的目标是在保护单个样本隐私的同时生成与真实数据相似的 synthetic datasets。Table 1 总结现有方法的 synthesizer 类型：DP-MERF、DP-NTK、DP-Kernel 多为 GAN + regular SGD；DP-GAN 使用 GAN + DP-SGD；DPDM 和 DP-FETA 使用 diffusion model；FETA-Pro 同时使用 GAN 与 diffusion model，并结合 DP-SGD + Shortcut（来源：Table 1）。

### 2.2 Diffusion Model

作者采用 diffusion model 作为主 synthesizer，因为其在 DP image synthesis 中已表现出强生成能力。diffusion model 包含 forward diffusion process 和 reverse diffusion process：前者逐步向 clean image 加噪，后者从 random noise 中逐步去噪恢复 clean image。训练目标是让网络 `eθ(ht, t)` 预测每个 diffusion step 中加入的 noise（来源：正文 Section 2.2）。

### 2.3 Frequency Domain Features of Images

本节介绍 Fourier Transform。图像可从 spatial domain 转换到 frequency domain，frequency components 能表达图像中的全局结构和纹理信息。FETA-Pro 后续使用 Random Fourier Features 而非传统 Fourier Transform，以高效地把任意维度图像表示成固定长度 feature vector（来源：正文 Section 2.3，Section 3.2）。

Figure 2 展示在 ε = 1 下分别利用 frequency-domain features 和 spatial-domain features 生成的样本。作者观察到 spatial features 更强调形状与颜色，而 frequency features 更突出纹理和边缘变化（来源：Figure 2）。

### 2.4 Training Shortcuts

作者把 DP-FETA 中的 central image 抽象为 training shortcut：它是从 sensitive dataset `Ds` 中提取的更简单知识 `F(Ds)`，能帮助 synthesizer 更高效学习复杂原始图像，同时只消耗较小 privacy budget。FETA-Pro 将这种思想扩展到 spatial 和 frequency 两类 shortcut，并按复杂度排序形成 curriculum（来源：正文 Section 2.4）。

Table 2 用 entropy 和 texture complexity 说明 frequency features 的复杂度介于 spatial features 和 original images 之间。例如 CIFAR-10 上 spatial/frequency/original images 的 entropy 分别为 0.522、1.064、1.243，texture complexity 分别为 1.228、1.560、2.169；CelebA 上对应 entropy 为 0.857、1.192、1.336，texture complexity 为 1.857、1.966、2.363（来源：Table 2）。

## 3. Methodology

本节详细介绍 FETA-Pro 的动机、feature extraction、private training 和 privacy analysis。

### 3.1 Motivation

DP-FETA 使用 central images 作为 basic spatial features，但这些特征只捕获粗略特征，难以处理复杂数据集。例如 Camelyon 在 ε = 1 下 DP-FETA 的 FID 为 52.8，仍有明显提升空间（来源：Table 4，正文 Section 3.1）。

FETA-Pro 引入 frequency features 的理由有两点。第一，它们与 spatial features 互补：spatial features 更能表达 shape/color，frequency features 更能表达 texture 和 edge variation（来源：Figure 2）。第二，frequency features 的复杂度介于 spatial features 与 full images 之间，可形成更细粒度 curriculum：先学习 spatial features，再学习 frequency features，最后学习 full images（来源：Table 2，正文 Section 3.1）。

### 3.2 Feature Extraction

本节说明如何在 DP 约束下提取 spatial 和 frequency shortcuts。

对于 frequency features，FETA-Pro 使用 Random Fourier Features。对每张图像向量化后，用随机频率向量 `ωj` 构造 cosine/sine features，并对整个 sensitive dataset 求 mean frequency feature `µ`。随后加入 Gaussian noise 得到 `µ̃`，噪声尺度由 `σf` 控制，全局敏感度为 `∆f = 1/N*`。Theorem 1 证明该 frequency feature query 满足 `(α, γ)-RDP`（来源：Algorithm 1，Theorem 1，正文 Section 3.2）。

对于 spatial features，FETA-Pro 沿用 DP-FETA 的 central image 方法：从 sensitive dataset 中 Poisson subsampling 出 batch，对每张图像做 L2 clipping，然后求平均并加入 Gaussian noise 得到 noisy central image。重复该过程 `Nt` 次得到 noisy central image dataset `Dts`。Theorem 2 证明 central image query 的 sensitivity 为 `Ct/Bt*`，加入对应 Gaussian noise 后满足 RDP（来源：Algorithm 1，Theorem 2，正文 Section 3.2）。

对于 labeled data，作者按 label 把 sensitive dataset 分成 C 个 disjoint subsets，并在每个 subset 中分别提取 features。根据 DP 的 parallel composition property，对不相交子集分别处理不会增加额外 privacy cost；Theorem 3 给出 frequency features 在 labeled setting 下的 RDP 保证（来源：Theorem 3，正文 Section 3.2）。

### 3.3 Private Training

#### 3.3.1 Challenges and Solutions

第一个挑战是 spatial features 与 frequency features 的 domain discrepancy。spatial features 是原图域中的局部模式，frequency features 是变换域中的全局振荡特征。FETA-Pro 的解决办法是先在 DP 下提取 noisy frequency features，再训练 auxiliary generator 生成与这些 noisy frequency features 对齐的 synthetic images，从而把 frequency learning 转换回 image domain（来源：正文 Section 3.3.1）。

第二个挑战是 auxiliary generator 的模型选择。diffusion model 是多步生成过程，而作者只有 clean sensitive images 的目标 frequency features，无法为每个 diffusion step 定义明确的 frequency target。因此 FETA-Pro 使用 one-step GAN generator，它能一步生成图像，并通过显式 feature matching loss 对齐 `µ̃`（来源：Algorithm 2，正文 Section 3.3.1）。

#### 3.3.2 Technical Details

FETA-Pro 的训练分为三步。第一步是 spatial-domain warm-up：直接用 noisy central image dataset `Dts` 按 diffusion objective 训练主 synthesizer。第二步是 frequency-domain warm-up：训练 GAN generator `Gθ′`，使其生成的图像集合的 Random Fourier Features `µs(Gθ′)` 接近 noisy frequency features `µ̃`，目标函数为 `L(θ′)=||µ̃−µs(Gθ′)||2`。训练完成后，使用 auxiliary generator 生成 `Nf` 张 synthetic images，再用这些图像继续 warm up diffusion synthesizer。第三步是 private fine-tuning：用 DP-SGD 在原始 sensitive images 上 fine-tune warmed-up diffusion model（来源：Algorithm 2，正文 Section 3.3.2）。

作者强调，FETA-Pro 只借用 GAN 的 generator，而不是传统 GAN adversarial training。其 “critic” 是显式的 frequency feature distance，因此训练更直接，也避免传统 GAN 的 training instability（来源：正文 Section 3.3.2）。

### 3.4 Privacy Analysis

FETA-Pro 的 privacy budget 消耗来自三个过程：frequency feature query、spatial central image query、以及用 DP-SGD 在 sensitive dataset 上 fine-tuning。作者用 RDP composition theorem 汇总三部分 privacy loss：若三部分分别满足 `(α, γt)`、`(α, γf)`、`(α, γd)-RDP`，则整体满足 `(α, γt + γf + γd)-RDP`（来源：正文 Section 3.4）。

为了满足给定 `(ε, δ)-DP`，作者先设定 central images 数量、sampling ratio、`σt`、`σf` 来确定 feature extraction 的 RDP cost；再固定 DP-SGD 的 fine-tuning iterations 和 sampling ratio，并搜索 `σd` 直到整体 privacy budget 满足目标 ε、δ（来源：正文 Section 3.4）。

## 4. Experimental Setup

实验选择不依赖 public resources 的 baselines，包括 DP-MERF、DP-NTK、DP-Kernel、GS-WGAN、DP-GAN、DPDM 和 DP-FETA。实现基于 DPImageBench（来源：正文 Section 4）。

实验环境为 Python 3.8，服务器含 4 张 NVIDIA GeForce A6000 Ada 和 512GB memory。所有任务为 conditional generation，即每张生成图像带 class label。隐私参数设置为 `δ = 1/(Npriv × log Npriv)`，ε 取 `{1, 10}`（来源：正文 Section 4）。

数据集包括 MNIST、F-MNIST、CIFAR-10、CelebA 和 Camelyon。训练/验证/测试划分分别为：MNIST 55,000/5,000/10,000，F-MNIST 55,000/5,000/10,000，CIFAR-10 45,000/5,000/10,000，CelebA 162,770/19,867/19,962，Camelyon 302,436/34,904/85,054；类别数分别为 10、10、10、2、2（来源：Table 3）。

评价指标为 Fréchet Inception Distance (FID) 和 downstream classification accuracy (Acc)。FID 衡量 synthetic images 与真实图像分布的距离，越低越好；Acc 衡量 synthetic dataset 在下游分类任务中的 utility，越高越好。每次评估生成 60,000 synthetic images（来源：正文 Section 4）。

## 5. EMPIRICAL EVALUATIONS

本节围绕三个 Research Questions 展开：RQ1 比较 FETA-Pro 与七个 baselines；RQ2 分析 frequency features 与 auxiliary generator 的作用；RQ3 分析 hyper-parameters 与 privacy budget allocation 的影响。

### 5.1 Performance of Synthetic Datasets (RQ1)

RQ1 评估 FETA-Pro synthetic images 的 fidelity 和 utility。在 ε = 1 和 ε = 10 下，FETA-Pro 在五个数据集上总体优于七个 baselines（来源：Table 4）。

ε = 1 时，FETA-Pro 的 FID/Acc 分别为：MNIST 8.0/97.3，F-MNIST 27.8/83.4，CIFAR-10 120.4/37.9，CelebA 48.0/90.0，Camelyon 31.0/84.0。对应 DP-FETA 为：MNIST 13.7/95.6，F-MNIST 31.4/81.7，CIFAR-10 139.8/35.1，CelebA 60.2/82.3，Camelyon 52.8/77.3（来源：Table 4）。

ε = 10 时，FETA-Pro 的 FID/Acc 分别为：MNIST 2.5/98.6，F-MNIST 11.6/88.1，CIFAR-10 69.0/47.0，CelebA 20.0/95.2，Camelyon 20.3/84.3；其中 CIFAR-10 相比 DP-FETA 的 95.3/43.3 有明显提升（来源：Table 4）。

Figure 3 展示 ε = 10 下的合成样本，比较 DP-Kernel、DP-GAN、DPDM、DP-FETA、FETA-Pro 和 real images，用于定性说明 FETA-Pro 的图像质量（来源：Figure 3）。Figure 4 跟踪 ε = 1 下 fine-tuning 过程中的 FID，显示 FETA-Pro 的 FID 收敛更快，并且相比 GAN-based DP-GAN 更稳定（来源：Figure 4）。

作者对 RQ1 的结论是：ε = 1 下 FETA-Pro 相比 DP-FETA 平均 FID 降低 25.7%，Acc 提高 4.1%，并且 fine-tuning 过程中收敛更快（来源：正文 Section 5.1，Table 4，Figure 4）。

### 5.2 Benefits of Frequency Features and Auxiliary Generator (RQ2)

RQ2 比较 FETA-Pro 的多个 variants：`FETA-Prof` 只使用 frequency features warm-up；`FETA-Promix` 同时学习 spatial 和 frequency features；`FETA-Proft` 先学习 frequency 再学习 spatial；完整 FETA-Pro 则先 spatial 后 frequency；DPDM 表示 no warm-up，DP-FETA 表示只用 spatial features（来源：Figure 5）。

Figure 5 显示 training shortcuts 是必要的。相对于无 warm-up 的 DPDM，FETA-Pro 在 MNIST、F-MNIST、CelebA、Camelyon 上均显著降低 FID，例如 MNIST 从 36.1 降至 8.0，CelebA 从 153.9 降至 48.0，Camelyon 从 111.9 降至 31.0（来源：Figure 5）。

frequency-only warm-up 通常强于 spatial-only warm-up。`FETA-Prof` 在 MNIST、F-MNIST、CelebA、Camelyon 上的 FID 分别为 9.8、31.1、58.0、45.2，而 DP-FETA 的对应 FID 为 13.7、31.4、60.2、52.8（来源：Figure 5）。但完整 FETA-Pro 进一步优于 frequency-only，说明 spatial 与 frequency features 互补。

顺序也很重要。`FETA-Promix` 同时学习两类 features，通常差于按顺序学习；`FETA-Proft` 先 frequency 后 spatial，性能也不如完整 FETA-Pro。以 Camelyon 为例，`FETA-Proft` 的 FID/Acc 为 37.7/83.3，而完整 FETA-Pro 为 31.0/84.0（来源：Figure 5）。这支持 “from easy to hard” 顺序，即先 spatial 再 frequency。

Table 5 分析 auxiliary generator 的作用。`FETA-Pro-No-Auxiliary` 直接用 diffusion synthesizer 学 frequency features，表现最差；`FETA-Pro-DM-Auxiliary` 用 diffusion model 作 auxiliary generator，优于 no-auxiliary 但仍差于 GAN auxiliary。以 CelebA 为例，FETA-Pro 为 FID 48.0、Acc 90.0、Time 54.4H；No-Auxiliary 为 FID 260.1、Acc 67.0、Time 68.3H；DM-Auxiliary 为 FID 92.7、Acc 78.4、Time 68.4H（来源：Table 5）。

作者对 RQ2 的结论是：frequency features 比单独 spatial features 更有效；结合两类 features 比只用 frequency features 平均 Acc 提升 3.6%，FID 改进 10.1；并且应先学习 spatial features，再学习 frequency features（来源：正文 Section 5.2，Figure 5）。

### 5.3 The Impact of Hyper-Parameters (RQ3)

RQ3 分析两个方面：privacy allocation strategy 和 total privacy budget。作者在 ε = 1 下探索 spatial noise scale `σt ∈ {2, 5, 10, 20, 30}` 与 frequency noise scale `σf ∈ {20, 26, 42, 61, 115}` 的组合；较低 noise scale 表示分配更多 privacy budget（来源：Figure 6，正文 Section 5.3）。

Figure 6 显示 privacy allocation 对质量非常敏感。在 F-MNIST 上，当 `σt = 2` 时，`σf` 从 20 增加到 115，Acc 从 81.1 降至 76.9。MNIST 和 F-MNIST 上最佳与最差 Acc 差距分别为 6.6% 和 9.7%；FID 差距分别为 23.1 和 34.1（来源：Figure 6，正文 Section 5.3）。

作者观察到，过低的 `σt` 会导致给 spatial/frequency feature extraction 分配过多 privacy budget，从而留给 DP-SGD fine-tuning 的 budget 过少，反而降低最终质量。例如 MNIST 上 `(σt = 2, σf = 20)` 的 Acc 为 93.5%，低于 `(σt = 20, σf = 26)` 的 97.3%（来源：Figure 6，正文 Section 5.3）。

在不同 total privacy budget 下，Figure 7 显示 ε 越大，FID 和 Acc 越好。MNIST 在 ε ≥ 10 时 Acc 接近 100%、FID 接近 0；F-MNIST 也在 ε ≥ 10 后性能趋于稳定。因此作者认为 ε = 10 在实践中较好地平衡 synthetic quality 与 privacy preservation（来源：Figure 7，正文 Section 5.3）。

RQ3 的总体结论是：FETA-Pro 中更好的 privacy budget ratio 通常满足 `spatial features < frequency features < DP-SGD`，即给 DP-SGD 留最多预算，frequency features 次之，spatial features 最少（来源：正文 Section 5.3）。

## 6. Discussions

本节讨论 DP 对性能的影响、使用 public images 的情形，以及计算资源开销。

### 6.1 FETA-Pro without Privacy Protection

作者比较 ε = 10、ε = ∞ 和 No DP classifier。ε = ∞ 表示 FETA-Pro 框架中不加 Gaussian noise；No DP 表示直接在 sensitive dataset 上训练下游 classifier（来源：Table 6）。

在 ε = 10 时，FETA-Pro 相比 ε = ∞ 的 Acc 降幅较小：MNIST 从 99.3 到 98.6，F-MNIST 从 91.0 到 88.1，CelebA 从 95.3 到 95.2，Camelyon 从 86.3 到 84.3。FID 方面，ε = 10 相比 ε = ∞ 分别变差 1.4、5.9、13.0、13.7（来源：Table 6，正文 Section 6.1）。

与直接使用 sensitive dataset 训练 classifier 的 No DP 上限相比，ε = 10 的 FETA-Pro 平均 Acc 降低 3.4%，说明仍存在改进空间，但在隐私保护下已能生成较有用的 synthetic images（来源：Table 6，正文 Section 6.1）。

### 6.2 FETA-Pro Leveraging Public Images

本节评估 public pre-training 是否能进一步帮助 FETA-Pro。作者使用 ImageNet 作为 public pre-training dataset，并与 PDP-Diffusion、PrivImage、Private Evolution (PE) 以及加入 FETA-Pro warm-up 的 `PDP-Diffusion-Pro`、`PrivImage-Pro` 比较（来源：正文 Section 6.2）。

结果显示 public pre-training 的作用不稳定。MNIST 上 FETA-Pro 的 FID/Acc 为 8.0/97.3，优于 PDP-Diffusion 的 8.9/94.5 和 PE 的 48.0/27.9；虽然 FID 略差于 PrivImage 的 7.6，但 Acc 高 3.3 个百分点（来源：Table 7）。将 FETA-Pro warm-up 加入 PDP-Diffusion 后，MNIST 性能从 FETA-Pro 的 8.0/97.3 变为 PDP-Diffusion-Pro 的 10.9/95.3，说明 public pre-training 可能干扰 warm-up 过程（来源：Table 7，正文 Section 6.2）。

在 CelebA 和 Camelyon 上，public pre-training 对部分指标有帮助。例如 PrivImage 在 CelebA 上达到 FID 12.3、Acc 90.8，PDP-Diffusion 在 Camelyon 上达到 FID 15.0、Acc 85.2，均优于不使用 public resources 的 FETA-Pro 的 48.0/90.0 和 31.0/84.0（来源：Table 7）。但作者总体建议谨慎组合 pre-training 与 warm-up，因为两者可能产生负面交互（来源：正文 Section 6.2）。

### 6.3 Comparison of Computational Resources

Table 8 比较 CIFAR-10 上各方法的 GPU memory 和 runtime。FETA-Pro 的 peak GPU memory 为 96.3GB，与 DPDM 和 DP-FETA 相同；warm-up 时间为 0.1H，fine-tune 时间为 20.5H，synthesis 时间为 0.17H（来源：Table 8）。

相比 DP-FETA，FETA-Pro 只增加约 0.06H warm-up 时间，约为 0.3% 额外 training-time cost，同时不增加 peak GPU memory。考虑到 Table 4 中 fidelity 和 utility 的提升，作者认为 FETA-Pro 的额外计算成本很小（来源：Table 8，正文 Section 6.3）。

## 7. Related Work

作者按是否使用 public resources 讨论相关工作。

不使用 public resources 的方法直接在 sensitive images 上训练 synthesizer，或对 high-level features 加噪后训练生成器。例如 DP-MERF 使用 random feature representations 和 MMD；DP-NTK 使用 Neural Tangent Kernels；DP-Kernel 使用 functional RDP；DP-GAN、GS-WGAN、DPDM 等方法则将 DP-SGD 或噪声机制用于 GAN/diffusion training（来源：正文 Section 7）。

使用 public datasets 的方法通常采用 “public pre-training + private fine-tuning” 范式，如 PDP-Diffusion、DP-LDM、DP-LoRA、PrivImage 等。PrivImage 进一步选择与 sensitive data 语义分布更接近的 public subset，以缩小 distribution gap（来源：正文 Section 7）。

使用 pretrained models 的方法包括 PE 和 Sim-PE。PE 通过 foundation model APIs 生成与 sensitive data feature space 对齐的图像，不需要 fine-tuning；但当 pretrained model 生成分布与 sensitive data 差异较大时，效果会下降。Sim-PE 则用非神经网络 simulators 替代 foundation models（来源：正文 Section 7）。

## 8. Conclusions

论文总结认为，FETA-Pro 通过把 frequency features 作为新的 training shortcut，并与 spatial features 组成 “spatial features → frequency features → images” 的 fine-grained curriculum，有效增强了 DP-SGD 在 image synthesis 中的训练效率和最终效果。

在结合两类 shortcut 时，作者没有让单个模型同时学习多个 domain/objective，而是利用 generative models 的 pipeline generation property：auxiliary GAN generator 负责把 noisy frequency features 转换成 synthetic images，主 diffusion model 再在这些 synthetic images、spatial features 和 DP-SGD fine-tuning 上学习。这样既统一了表示，也结合了 GAN 与 diffusion model 的优势（来源：Figure 1，Algorithm 2，正文 Section 8）。

实验表明，FETA-Pro 在五个 sensitive image datasets 上相较现有 SOTA 方法生成更高 fidelity 和更高 utility 的 synthetic images，并为未来 DP image synthesis 提供了一种多 synthesizer、多 shortcut 的设计方向（来源：Table 4，正文 Section 8）。

## Ethical Considerations

作者从 Data Subjects、Data Owners 和 Researchers/Practitioners 三类 stakeholders 讨论影响。正面影响包括：FETA-Pro 提高 DP synthetic images 的 fidelity，有助于 data owners 在合规前提下共享更有用的数据，也有助于 researchers 获取此前难以访问的数据资源；开源代码和详细说明也支持 reproducibility 和 open science（来源：正文 Ethical Considerations）。

潜在负面影响包括：synthetic images 可能继承或放大原始数据中的 gender/racial biases；高保真生成方法也可能被恶意用于 fake content、identity forgery 或 surveillance。作者的缓解措施包括避免使用 public datasets pretraining 以减少外部 bias 引入，进行 rigorous validation，并开源代码供社区审计。作者还建议未来部署中加入 fairness audits 和 DP watermarking（来源：正文 Ethical Considerations）。

## Open Science

作者发布 replication package，并说明 README 中将每个 table/figure 映射到对应代码。artifact 支持环境安装、数据准备，以及复现实验中的主要表格和图。论文列出的可复现对象包括 Table 4、Table 5、Table 6、Table 7、Table 8，以及 Figure 3、Figure 4、Figure 5、Figure 6、Figure 7 等（来源：正文 Open Science）。