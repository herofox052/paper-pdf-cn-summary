## 总体概括

这篇文章的大致领域是 Federated Learning (FL) 中的 Gradient Inversion Attack (GIA) 与隐私泄漏评估。它要解决的问题是：现有 GIA 在 FL 早期对 model initialization 很敏感，并且 Cosine-distance-based GIA 往往只能恢复粗糙结构，缺少 fine-grained details。

研究动机来自作者的经验观察：初始化变化会改变 shared gradients 的 sparsity，而 gradient sparsity 与重建质量呈负相关；同时 magnitude-based alignment 比 directional alignment 更容易受 sparsity 变化影响。作者据此提出一个 initialization-resilient、coarse-to-fine 的 GIA：coarse stage 用 directional alignment 和 non-zero support constraint 稳定恢复整体结构，fine stage 再用带权 L1 / deformed Manhattan term 沿已对齐方向细化 gradient magnitude，从而恢复更细节的图像内容。

重要成果包括：在 ResNet-18、Kaiming-Normal initialization、Batch Size = 1 下，方法在 CIFAR-10 上达到 47.737 PSNR，而最强 baseline iDLG 为 25.495；在 CIFAR-100 上达到 45.671 PSNR，而 iDLG 为 25.860，作者称相当于最高约 200% PSNR gain（来源：Table 1）。方法在 CelebA-HQ、ImageNet、LC25000、CIFAR-100、CIFAR-10 上整体优于 FedLeak、HFGradInv、AGIC、SAPAG、InvG、iDLG 等 baseline，并显示 weak Differential Privacy 与 Gradient Pruning 仍可能残留可视化隐私泄漏（来源：Table 1；Figure 14；Figure 16）。

## 1. Introduction

论文首先说明 FL 通过共享 gradients 而非原始数据训练模型，但 gradients 仍可能编码 private data。GIA 的基本流程是从随机 dummy data 出发，反复匹配 dummy gradient 与 shared gradient，从而重建客户端输入（来源：Figure 1）。

作者指出现有 GIA 的两个核心不足。第一，GIA 在 FL lifecycle 中不稳定，尤其早期受到 initialization variations 影响；Cosine-distance-based GIA 虽能缓解后期 gradient norm 缩小造成的不稳定，但无法解决早期初始化带来的 sparsity 变化。第二，仅依赖 gradient direction 的方法容易生成 blurred/coarse reconstruction，缺少人脸、背景或医学图像边界等细节。

论文贡献包括：提出 coarse-to-fine GIA；在 realistic minimum-knowledge attacker 设置下，与六个 SOTA baselines 比较；在 CIFAR-10/100 的 sensitive initialization 下实现从 25.4 到 47.7 dB 级别的 PSNR 提升；并评估 Differential Privacy 与 Gradient Pruning，发现弱扰动防御仍不足以阻止隐私泄漏（来源：正文，Section 1；Table 1）。

## 2. Related Work

### 2.1 Gradient Inversion: Attacks

作者将 GIA 攻击按 gradient distance metric 分为两类。Euclidean-distance-based GIAs 直接最小化 gradient magnitude difference，例如 DLG、iDLG 和 GradInversion；它们能利用 magnitude 信息恢复细节，但容易受 gradient norm shrinkage 和 sparsity 变化影响。Cosine-distance-based GIAs 关注 gradient direction，例如 InvG、AGIC、HFGradInv；它们对 magnitude 变化更稳定，但常产生 coarse reconstruction，且 layer-wise weighting 需要经验调参。

本文定位为：在 minimum-knowledge、honest-but-curious attacker 下，不依赖 Batch Normalization statistics 等额外信息，通过先 direction 后 magnitude 的 coarse-to-fine 机制，同时提升 initialization resilience 与 fine-grained reconstruction（来源：正文，Section 2.1）。

### 2.2 Gradient Inversion: Defenses

防御分为 Encryption-/Protocol-based defenses 与 Perturbation-Based Defenses。前者包括 Homomorphic Encryption (HE) 和 Secure Multiparty Computation (SMC)，能隐藏 per-client gradients，但带来计算/通信开销，也可能阻碍服务器检测 poisoned updates。后者包括 Differential Privacy (DP) 与 Gradient Pruning (GP)，通过 clipping、Gaussian noise 或 sparsification 降低梯度泄漏，但会带来 privacy-utility trade-off。

本文关注 practical FL 中 perturbation 不够强时的 residual leakage，并指出如果已有防御为了保持 utility 而弱化扰动，仍可能无法阻止 GIA（来源：正文，Section 2.2）。

## 3. Preliminaries

### 3.1 Threat Model

攻击者被设定为 minimum-knowledge-limited、honest-but-curious server，目标是重建随机选中 client 的 private data。攻击只发生在单个随机 global training round，攻击者只能观察该轮 shared gradients，不使用 multi-round observations 或刻意挑选 performance-boosting rounds。

攻击者遵守 FL protocol，不修改模型或训练流程；可知信息仅限 GIA 所需的 essentials，如 model、loss function、data dimensions、gradient 中样本数等；不可获得 Batch Normalization statistics 等 privacy-sensitive meta-information（来源：正文，Section 3.1）。

### 3.2 Problem Formulation

给定模型 `F(x; θ)`、loss `L(F(x; θ), y)` 和客户端 `n` 个 private datapoints，客户端上传平均 gradient `g`。攻击者初始化 dummy data `x̃`，利用已知或可从 gradients 推断的 label，优化 `x̃` 以最小化 dummy gradient `g̃` 与 shared gradient `g` 的距离，加上 regularization term `R(x̃)`（来源：正文，Section 3.2）。

## 4. Coarse-to-fine Gradient Inversion Attack

本节提出两阶段攻击框架。整体流程是先在 coarse stage 用更稳健的 directional objective 处理 initialization-induced sparsity shift，再在 fine stage 引入 magnitude alignment 细化图像内容（来源：Figure 2）。

### 4.1 Observation and Motivation

Observation 1 显示 gradient sparsity 与 GIA 重建质量负相关。作者在 CIFAR-10 和 CelebA-HQ 上各随机采样 20 个 datapoints，测试 Kaiming-Normal、Kaiming-Uniform、Orthogonal、Transferred initialization。CelebA-HQ 上 sparsity 从 0.203/0.213/0.240/0.344 变化时，PSNR 为 18.91/17.03/13.32/11.16，Pearson coefficient 为 -0.677；CIFAR-10 上 Pearson coefficient 为 -0.478（来源：Figure 3）。

Observation 2 比较 InvG 的 directional alignment 与 iDLG 的 magnitude alignment。随着 gradient sparsity 增加，magnitude-based objective 的 PSNR 负相关更强，Pearson coefficient 为 -0.555，而 directional objective 为 -0.478，说明 directional alignment 对 sparsity shift 更稳健（来源：Figure 4）。

作者因此认为不能简单固定权重混合 cosine loss 与 magnitude loss，而应分阶段使用：先用 directional objective 得到稳定 coarse reconstruction，再用 reweighted L1 loss 做 fine-grained magnitude alignment（来源：正文，Section 4.1）。

### 4.2 Coarse Stage: Aligns Gradient Direction for Initialization-Resilient

Coarse stage 的目标是缓解 initialization sensitivity。其 loss 包括全局 cosine distance `1 - cos(g̃, g)`，以及只在 target gradient non-zero support set `S = {i | gi ≠ 0}` 上计算的 cosine distance。后者使优化聚焦于 shared gradient 中真正带信号的坐标，减少 sparse gradient 中 off-support components 的影响（来源：Eq. (1)；Figure 2）。

该阶段的作用不是追求最终细节，而是稳定恢复图像整体结构，为 fine stage 提供更好的起点；作者在消融中用 SSIM/LPIPS 改善支持这一点（来源：Section 5.6；Table 3）。

### 4.3 Fine Stage: Aligns Magnitude along Gradient Directions

Fine stage 在保持 directional constraint 的同时加入 reweighted L1 magnitude term：每个坐标的 `|g̃j - gj|` 被 `1 + |gj|` 归一化。对于大 magnitude 坐标，该项近似 relative-error matching，避免 loss 被少数大梯度主导；对于接近 0 的坐标，则退化为普通 absolute error，并通过分母中的常数 1 保持数值稳定（来源：Eq. (2)）。

这一设计使优化器在已对齐方向上关注更多 gradient coordinates，从而恢复亮度、对比度、颜色和细粒度边界等信息（来源：Figure 2；Section 4.3）。

### 4.4 Algorithm and Regularizer

Algorithm 1 给出完整流程：先从 shared gradient 推断 label，随机初始化 dummy data；执行 `T1` 次 coarse optimization；再执行 `T2` 次 fine optimization，输出 `x̃*` 和 `ỹ*`（来源：Algorithm 1）。

regularizer 使用 Total Variation (TV) loss，且作者提出 adaptive scaling：`λtv = -0.00008 log(scale(x)) + 0.0005`。实验中 `β = 4`，该 scaling 旨在避免手动调参，并适配图像 multiscale reconstruction（来源：Eq. (3)；Section 4.4）。

## 5. Experiment

论文围绕四个问题评估：initialization stability、FL lifecycle stability、batch/local-step training generality，以及不同 model architectures 与 defenses 下的 scenario generality。实验环境为 Intel Xeon Gold 5218 CPU、5 张 NVIDIA GeForce RTX 3090、PyTorch 1.13.1、CUDA 11.7（来源：正文，Section 5）。

### 5.1 Experimental settings

数据集包括 CIFAR-10、CIFAR-100、ImageNet ILSVRC 2012、CelebA-HQ、LC25000。CIFAR-10/100 分辨率为 32 × 32 × 3；ImageNet、CelebA-HQ、LC25000 为 224 × 224 × 3。CelebA-HQ 按 identity 预处理，移除少于 15 张图像的 identities，并做 4:1 train-test split（来源：正文，Section 5.1）。

模型包括 ResNet-18、ResNet-34、DenseNet-121、MobileNet-V2；主要对比使用 ResNet-18。作者还使用开源 pretrained ResNet-18：CIFAR-10 test accuracy 95.3%，CelebA-HQ test accuracy 77.3%（来源：正文，Section 5.1）。

Baselines 包括 iDLG、SAPAG、InvG、AGIC、HFGradInv、FedLeak。指标为 PSNR↑、LPIPS↓、SSIM↑。所有攻击最多优化 30,000 iterations，每个实验随机采样 private data 重复 20 次，每个 trial 重试 5 次取最佳结果（来源：正文，Section 5.1）。

实现细节中，coarse stage 与 fine stage 均设 `T1 = T2 = 30,000`；coarse stage 使用 Adam、learning rate 0.1、`λ1 = 0.05`，且在 `T ≥ 18,000` 后启用 delayed schedule；fine stage 使用 Adam、learning rate 0.01、cosine schedule from epoch 10,000；`λtv` 在 CIFAR-10/100 为 0.0002，在 ImageNet/LC25000/CelebA-HQ 为 0.005（来源：正文，Section 5.1）。

### 5.2 Evaluations across Initialization Variations

在 Kaiming-Normal initialization、Batch Size = 1 下，本文方法在五个数据集上均显著优于六个 baselines。具体来说：CelebA-HQ 为 20.593 PSNR / 0.445 LPIPS / 0.549 SSIM；ImageNet 为 20.460 / 0.418 / 0.540；LC25000 为 21.212 / 0.274 / 0.562；CIFAR-100 为 45.671 / 0.016 / 0.889；CIFAR-10 为 47.737 / 0.026 / 0.894（来源：Table 1）。

在 CIFAR-10 上，最强 baseline iDLG 为 25.495 PSNR，本文为 47.737；在 CIFAR-100 上，iDLG 为 25.860，本文为 45.671。作者据此强调在 sensitive initialization 下存在最高约 200% 的 PSNR gain（来源：Table 1）。

定性结果显示，CelebA-HQ 中本文方法比 HFGradInv 等 baseline 更好保持 brightness、contrast、color temperature 和 facial recognizability；LC25000 中可更清晰恢复 lesion boundaries，使医学图像中的 pathological structures 更可见（来源：Figure 5；Figure 6）。

在四种 initialization 平均结果中，CelebA-HQ 上本文为 19.468 PSNR / 0.374 LPIPS / 0.535 SSIM，CIFAR-10 上为 41.439 / 0.009 / 0.950，均优于 HFGradInv、AGIC、InvG（来源：Table 2）。Figure 7 进一步显示本文在 Uniform、Normal、Orthogonal、Transferred initialization 下重建波动较小（来源：Figure 7）。

### 5.3 Evaluations throughout FL’s Lifecycle

作者在 CIFAR-10 与 CelebA-HQ 的不同 test accuracy checkpoint 上评估 lifecycle stability：initialization、25%、50%、75%、maximum trained model。CIFAR-10 使用 Normal initialization，CelebA-HQ 使用 Transfer initialization（来源：正文，Section 5.3）。

结果显示本文在大多数训练阶段取得更高 restoration accuracy。CIFAR-10 在约 12%、44%、59%、73%、95% test accuracy 下，本文总体优于 strongest baseline；CelebA-HQ 在约 1%、23%、51%、70%、77% test accuracy 下也保持竞争力，但在某些中间阶段 PSNR 会接近或略低于 strongest baseline（来源：Figure 9；Figure 10）。

作者解释，中间阶段可能出现 spatial shifts，而 PSNR 对像素级错位惩罚较重；定性结果显示，即便存在轻微 misalignment，本文仍保留 fine-grained facial structures，并在 late training stage 继续泄漏可识别信息（来源：Figure 8；Figure 24）。

### 5.4 Evaluations across Batch Sizes and Steps

作者进一步测试 batch-averaged gradients 与 multi-step local updates。Batch size 增大时，per-sample signals 被平均，GIA 难度上升；所有方法重建质量下降（来源：正文，Section 5.4）。

在 CelebA-HQ 与 CIFAR-10 上，当 `B ≤ 8` 时，本文通常优于 prior baselines；当 `B ≥ 16` 时，优势缩小，并与 strongest baseline 接近。Figure 12 显示随着 batch size 增大，重建从 fine-grained details 退化为 coarse structure（来源：Figure 11；Figure 12）。

在 CelebA-HQ 上同时变化 batch size `B ∈ {1,2,4,8}` 与 local steps `E ∈ {1,2,4,8}` 时，本文平均 PSNR 为 15.79，高于 strongest baseline HFGradInv 的 14.02；但随着 `B` 或 `E` 增大，所有方法 PSNR 均下降（来源：Figure 13）。

Appendix 的大 batch 结果显示，在 `B = 16` 和 `B = 32` 下，本文与 HFGradInv/FedLeak 的差距变小。例如 CelebA-HQ `B = 16` 平均为 13.210 PSNR / 0.649 LPIPS / 0.355 SSIM，HFGradInv 为 13.358 / 0.663 / 0.338；`B = 32` 时本文为 10.56 / 0.71 / 0.27，HFGradInv 为 9.95 / 0.80 / 0.24（来源：Table 5；Table 6）。

### 5.5 Evaluations across Models and Defenses

在 model variations 中，作者测试 MobileNet-V2、ResNet-34、ResNet-18、DenseNet-121。本文方法能在 ResNet-18/34 上恢复 recognizable facial features，在 MobileNet-V2 上出现 clear leakage；DenseNet-121 的 PSNR 最低，但仍保留 coarse structural information，说明泄漏不局限于单一架构（来源：Figure 15）。

在 Differential Privacy evaluations 中，作者使用 CelebA-HQ、Batch Size = 1、ResNet-18，测试 clipping bounds 与 privacy budget `ε`。结果显示 clipping 在 early stage 明显降低重建质量，但随着训练进行、gradient norms 缩小，其影响变弱；在中间阶段加入 noise 后，`ε ≤ 10^3` 仍可观察到 facial attributes residual leakage，`ε ≤ 10^4` 范围内仍有 visually concerning leakage（来源：Figure 14；Figure 25；正文，Section 5.5）。

在 Gradient Pruning evaluations 中，作者测试 Magnitude、Soteria、OUTPOST，pruning rates 为 10%、30%、50%、70%、90%。Magnitude 在 10%/30%/50%/70%/90% 下分别约为 22.42/22.30/21.01/17.15/13.61 PSNR；Soteria 为 22.01/19.47/16.14/16.72/15.35；OUTPOST 为 22.14/22.18/22.21/17.53/13.57。中等 pruning 下仍可能有 visually recognizable leakage，尤其 70% 以内 Magnitude 与 Soteria 仍有 non-negligible leakage（来源：Figure 16）。

### 5.6 Ablation Study

消融从 InvG 开始逐步加入组件。InvG baseline 为 13.325 PSNR / 0.902 LPIPS / 0.382 SSIM；加入 adaptive scaling TV loss 后提升到 14.821 / 0.664 / 0.388，说明 TV rescale 减少噪声（来源：Table 3；Figure 17）。

只使用 coarse stage 时结果为 14.716 / 0.654 / 0.397，LPIPS 与 SSIM 继续改善，说明 non-zero support directional alignment 有助于整体结构和关键 facial features（来源：Table 3）。

完整 coarse-to-fine GIA 达到 20.593 PSNR / 0.445 LPIPS / 0.455 SSIM，fine stage 带来最大 PSNR 提升，说明 magnitude refinement 对 fine-grained recovery 至关重要（来源：Table 3；Figure 17）。

## 6. Limitations and Future Works

作者承认在 batch-averaged gradients (`B ≥ 1`) 和 multiple local steps (`E ≥ 1`) 下，本文和其他 GIA 的重建质量都会明显下降。因此最强风险集中在 computation-constrained settings，例如 personalized FL 或每轮数据较少的 mobile devices；在 large-scale enterprise FL 中，较大的 batch 和更重 local training 会限制攻击适用性（来源：正文，Section 6）。

另一个限制是 model architecture sensitivity。虽然本文在多个常见架构上显示 persistent gradient leakage，但不同 architecture 的 reconstruction quality 变化较大，部分模型上会退化或失败（来源：正文，Section 6；Figure 15）。

未来方向包括：提升 GIA 对更大 batch sizes、更多 local steps 的鲁棒性；提升对 model structure variations 的适应性；并利用这些攻击观察设计更有效的 FL privacy defenses（来源：正文，Section 6）。

## 7. Conclusion

论文总结称，coarse-to-fine GIA 通过 rescaled Total Variation、non-zero component alignment 和 fine-stage magnitude refinement，提高了 GIA 在 initialization variation 与 FL lifecycle 中的稳定性和保真度。实验显示该方法在小 batch gradient observations 下持续优于 prior approaches，并暴露了多个常见 FL models 与弱 defense settings 下的隐私风险（来源：正文，Section 7）。

同时，作者强调当 batch size 更大或 local updates 更多时，泄漏会快速减弱，因此本文不仅展示了 gradient leakage 的强风险场景，也界定了当前 GIA 的适用边界（来源：正文，Section 7）。

## 8. Acknowledgments

作者说明其单位包括 Guangdong Provincial Key Laboratory of Fire Science and Intelligent Emergency Technology，工作受 National Natural Science Foundation of China NO. 62072485 与 Guangdong Basic and Applied Basic Research Foundation No. 2025A1515010248 支持，并感谢 AGIC 作者分享实现以辅助实验评估（来源：正文，Section 8）。

## Ethical Considerations

作者表示实验仅使用公开数据集，包括 CelebA-HQ、ImageNet、CIFAR-10、CIFAR-100，没有访问 private、sensitive 或 real-world user data；所有评估都在 simulated FL environments 中进行，没有攻击生产系统（来源：正文，Ethical Considerations）。

论文的伦理立场是：通过展示更强 GIA 来推动更强防御，而不是部署实际攻击。作者特别提醒 developers 不应依赖 early training initialization instability 作为安全假设；policymakers 和 users 也应认识到 FL 减少数据集中化风险，但不等于严格保证隐私（来源：正文，Ethical Considerations）。

## Open Science

作者将实现归档到 Zenodo，包含 artifact instructions、dependencies、datasets、models、initialization schemes、attacks 和 defenses，以支持透明性和可复现性（来源：正文，Open Science）。

## A. Implementations Details

Appendix A 说明所有可用 baseline implementations 被适配或集成到 Breaching framework 中。HFGradInv 与 InvG 使用 Breaching 内置实现；AGIC 从 InverseFed 适配；iDLG 从公开实现集成，并将原 L-BFGS 替换为 Adam；SAPAG 根据论文算法自行实现（来源：Appendix A）。

FedLeak 因为是 GAN-based attack，优化 generator `G(ẑ; θ̂)` 而不是直接优化 `x̂`，所以作者保留其原始实现并做最小接口适配。由于 FedLeak 原始分辨率设置与本文 224 × 224 × 3 数据集不完全一致，作者比较 resize 与 center-crop；在 FedLeak release images、Batch Size = 16、best-of-5 下，Resize average PSNR 为 12.357，Center-crop 为 12.201，因此默认使用 Resize（来源：Table 4；Figure 18）。

## B. FedLeak Released-setup Reproduction

Appendix B 复现实验表明，在 FedLeak 原始 released setup 下，FedLeak 表现显著强于其在主文 Breaching setup 中的结果；本文方法弱于 FedLeak，但仍恢复 recognizable semantic content（来源：Figure 19）。

作者进一步在 LC25000 与 ImageNet 上随机采样 10 个 batches，Batch Size = 16、每 batch 单次运行。Figure 20 报告本文 worst-case reconstructions：ImageNet 上 FedLeak LPIPS 为 0.5910，本文为 0.6569；LC25000 上 FedLeak 为 0.5978，本文为 0.8000（来源：Figure 20）。

作者将 setup 差异归因于两点：FedLeak setup 将 ReLU activations 替换为 Sigmoid，并在 train mode 评估 gradients；Breaching-based setup 通常在 eval mode 下运行。这些 layer-level 与 execution-level 差异会改变 gradient computation，从而造成 GIA performance 的 setup sensitivity（来源：Appendix B）。

## C. Experiment Results

Appendix C 补充了大 batch 结果。Batch Size = 16 时，CIFAR-10 上本文平均 10.93 PSNR / 0.21 LPIPS / 0.36 SSIM，HFGradInv 为 11.81 / 0.24 / 0.32，FedLeak 为 12.35 / 0.40 / 0.15；CelebA-HQ 上本文为 13.21 / 0.65 / 0.36，HFGradInv 为 13.36 / 0.66 / 0.34，FedLeak 为 11.10 / 0.76 / 0.19（来源：Table 5）。

Batch Size = 32 时，CIFAR-10 上本文平均 10.44 / 0.20 / 0.35，HFGradInv 为 11.48 / 0.24 / 0.31，FedLeak 为 12.22 / 0.39 / 0.15；CelebA-HQ 上本文为 10.56 / 0.71 / 0.27，HFGradInv 为 9.95 / 0.80 / 0.24，FedLeak 为 11.10 / 0.77 / 0.19（来源：Table 6）。

附录图还补充了 ImageNet 在 Kaiming-Normal initialization 下的 qualitative comparison，以及 CelebA-HQ trained model test accuracy 77.3% 下的 late-stage leakage。ImageNet 上本文 LPIPS 为 0.418，优于 FedLeak 0.772、HFGradInv 0.597、AGIC 1.076、SAPAG 1.182、InvG 0.771、iDLG 0.838；CelebA-HQ trained model 上本文 LPIPS 为 0.292，优于多数 baseline（来源：Figure 23；Figure 24）。