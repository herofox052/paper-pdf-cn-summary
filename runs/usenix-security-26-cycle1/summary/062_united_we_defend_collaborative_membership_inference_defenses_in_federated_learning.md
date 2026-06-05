## 总体概括

这篇文章的大致领域是 Federated Learning (FL) 中针对 Membership Inference Attacks (MIAs) 的防御，尤其关注利用训练全过程模型快照的 trajectory-based MIAs。

它要解决的问题是：现有防御通常假设所有客户端都统一、独立地启用防御，但现实中只有部分客户端可能有强隐私需求；在这种 partial defense scenario 下，defended clients 与 undefended clients 的训练行为差异反而会放大 member 与 non-member-IFL 的可区分性，从而削弱防御效果（来源：Figure 1）。

研究动机是：不同客户端具有异质隐私需求，强防御会牺牲 utility，因此不应强制所有客户端采用同一防御；同时，多个有共同关系的客户端可以形成 defender coalition，通过协作获得更好的隐私-效用平衡。

作者提出 CoFedMID，即 Collaborative Federated Membership Inference Defense。核心思想是减少本地训练样本在训练过程中的暴露频率，限制 local/global model 对训练样本的 memorization，并通过 defender coalition 保持整体数据分布覆盖和聚合正确性。CoFedMID 包含三个模块：class-guided partition、utility-aware compensation、aggregation-neutral perturbation（来源：Figure 2）。

重要成果包括：在 CIFAR100 + ResNet18 上，Pair 场景中 CoFedMID 将七种 MIA 的平均 AUC 降至 0.52，平均 TF01 降至 1.58，accuracy 仅下降 0.01；Half 场景中平均 AUC 为 0.51，平均 TF01 为 1.65，accuracy 下降 0.03（来源：Table 1, Table 2）。在 uniform defense scenario 中，CoFedMID 对 FMIA-II 和 SeqMIA 的 AUC 分别为 0.54 和 0.69，accuracy 仅下降 0.04，优于 DPSGD、Mixup、HAMP（来源：Table 3）。

## 1. Introduction

作者首先说明 FL 通过交换 local model updates 而非原始数据来训练 global model，但 honest-but-curious server 或 clients 仍可发动 MIAs。相比 centralized learning，FL 攻击者可能访问训练过程中的历史模型快照，因此 trajectory-based MIAs 更强。

文章指出现有防御的两个关键不足：一是通常对所有客户端统一防御，无法反映客户端隐私需求差异；二是防御独立执行，没有利用客户端之间可能存在的协作机会。作者提出 partial scenario 和 collaborative mode：只有部分客户端启用防御，这些客户端组成 defender coalition 协作防御。

文章用 Figure 1 说明 partial defense 的新风险：HAMP 等防御可能降低 member 与 non-member-OFL 的差异，却放大 member 与 non-member-IFL 的差异，使 defended clients 的成员样本更容易被区分（来源：Figure 1）。

本文贡献包括：首次研究 FL 中 partial + collaborative MIA defense；提出 CoFedMID；设计 class-guided partition、utility-aware compensation、aggregation-neutral perturbation 三个模块；在三种数据集、七种 trajectory-based MIAs 和六种 baseline defenses 上验证效果（来源：正文，Section 1）。

## 2. Problem Formulation

### 2.1 Federated Learning

论文采用典型 supervised FL 设置：一个 central server 和 K 个 clients，每个 client k 持有私有数据集 Dk。目标是学习 global model 参数，通过 FedAvg 在每轮中让客户端从 global parameters 初始化、执行本地优化，并将 local parameters 发送给 server 做加权平均（来源：正文，Section 2.1）。

### 2.2 Attack Formulation

攻击目标是判断样本 `(x, y)` 是否属于目标客户端本地训练集 `Dtar`。攻击模型 `A` 输入样本和模型参数，输出 member/non-member 二分类结果。攻击者可以是接收 global model parameters 的其他客户端，也可以是接收所有 local model parameters 的 central server。论文重点关注利用多轮模型快照演化信息的 trajectory-based MIAs（来源：正文，Section 2.2）。

### 2.3 Defense Formulation

作者区分两类防御场景：uniform scenario 中所有 clients 都防御；partial scenario 中只有部分 clients 防御。本文重点是 partial defense，因为现实中敏感数据客户端才需要强保护，统一防御可能带来不必要的 utility 损失。

作者还区分 independent mode 与 collaborative mode。现有防御通常是每个客户端独立执行；本文提出 defender coalition，即一组 defended clients 共同执行防御，并假设 coalition 内成员诚实遵循协议。

防御目标包括：降低 server 和 clients 发起的 MIAs；保持 global model utility；低通信和计算开销；对 adaptive adversaries 保持鲁棒性（来源：正文，Section 2.3）。

## 3. Existing Defenses and Limitations

### 3.1 Existing Defenses

论文将已有防御分为两类。Perturbation-based defenses 通过 model sparsification、noise injection、differential privacy 等方式模糊 local updates。Overfitting-based defenses 则通过 regularization、Mixup、knowledge distillation 等方式缩小 train/test 行为差距。

作者认为，这些方法要么难以覆盖整个训练轨迹，要么主要面向 centralized/black-box 场景，不能有效抵御 FL 中更强的 trajectory-based MIAs（来源：正文，Section 3.1）。

### 3.2 Limitations

第一类限制是对 trajectory-based MIAs 不足。FL 攻击已经从单轮 update 扩展到利用多轮 loss、confidence、gradient norm 等轨迹信息；只保护最终模型快照或只在每轮加扰很难同时兼顾 privacy 和 utility。

第二类限制是 partial scenario 下 non-member 分布更复杂。论文区分 non-member-OFL，即完全不在 FL 系统内的样本，以及 non-member-IFL，即属于其他客户端但不属于目标客户端的样本。防御可能让 member 与 non-member-OFL 接近，却让 member 与 non-member-IFL 差距扩大（来源：Figure 1）。

## 4. Methodology

论文提出 CoFedMID，目标是在 partial defense scenario 下让 member 与两类 non-member 的模型行为更难区分。框架包含 class-guided partition、utility-aware compensation、aggregation-neutral perturbation；其中第一和第三模块由 coalition 协作执行，第二模块由每个 client 独立执行（来源：Figure 2）。

协调者 coordinator 只负责分配类别和扰动配置，不访问任何客户端私有数据或模型参数，论文实现中随机选择一个参与客户端担任 coordinator（来源：正文，Section 4）。

### 4.1 Class-guided Partition

该模块的核心直觉是：训练样本在多轮中频繁暴露会增加 local model 对样本的 memorization，进而增加 MIA 风险。CoFedMID 让每个 defended client 每轮只使用指定类别子集中的本地样本训练。

Bounded class assignment 要求不同 clients 的类别子集尽量低重叠，同时 coalition 整体覆盖完整 label space。作者利用 Johnson-type bound 推导最小 pairwise class overlap 的下界，并设计 heuristic assignment 近似满足该约束（来源：正文，Section 4.1）。

Decay-based assignment 让每个 client 使用的类别数 `m` 从 `mmax` 线性衰减到 `mmin`。动机是训练早期需要更多样本学习整体分布，模型收敛后可减少样本暴露以降低 memorization（来源：正文，Section 4.1；Algorithm 1）。

### 4.2 Utility-aware Compensation

限制样本暴露会降低 utility，尤其 coalition 越大，每个 client 使用的数据越少。为补偿性能，作者提出 selectively recycling 一部分被排除的样本，但通过 regularization 控制这些 recycled samples 的隐私风险。

该模块包含 sample recycling 和 confidence regularization。前者选择能带来最大 utility improvement 的样本区间，后者防止 recycled samples 产生过高置信度（来源：正文，Section 4.2；Algorithm 2）。

#### 4.2.1 Sample Recycling

Sample recycling 需要决定何时回收和回收哪些样本。作者建议在中期训练后启动 recycling，例如当 assigned classes 数量低于阈值时。实验配置中 compensation module 从第 10 轮启动，`M=10`，`mu=0.005`（来源：正文，Section 5.1）。

作者按每个样本的 normalized loss 构造 M 个 sample intervals，使每个 interval 初始包含近似相同数量的样本。然后用 validation loss reduction 作为 reward，衡量回收某个 interval 对 utility 的贡献。最后将 interval selection 建模为 multi-armed bandit (MAB)，采用 EXP3 在 exploration 和 exploitation 之间平衡（来源：正文，Section 4.2.1）。

#### 4.2.2 Confidence Regularization

Recycled samples 往往是 high-loss 或靠近 decision boundary 的样本，更容易泄露 membership。作者借鉴 HAMP，对 recycled samples 构造 soft label，并引入 entropy-based constraint，鼓励 smoother output distribution，降低 overconfident predictions。

最终 local objective 包含普通训练损失和 recycled samples 上的 confidence-regularized loss，从而在恢复 utility 的同时控制回收样本的 MIA 风险（来源：正文，Section 4.2.2）。

### 4.3 Aggregation-neutral Perturbation

该模块针对 local models 更容易暴露 client-specific information 的问题。作者为 coalition 内每个 client 注入随机扰动，但要求这些扰动在 FedAvg 聚合时加权和为零，因此不改变 global aggregation 结果。

Noise assignment 首先为每个 client 采样 Gaussian noise，然后将其投影到与 aggregation weight vector 正交的方向，保证 `sum wk * delta_k = 0`。Model perturbation 只作用于最后若干层参数，因为靠近输出层的参数对预测影响更大；扰动比例记为 `rP`（来源：正文，Section 4.3；Algorithm 3）。

### 4.4 Algorithm Summary

完整 CoFedMID 在训练前由 coordinator 分配每轮类别子集和扰动配置。训练时，defended clients 使用 assigned samples 和 recycled samples 更新 local model，再注入 aggregation-neutral noise；coalition 外 clients 按标准 FL 训练。server 对所有 local parameters 执行 weighted averaging。论文也指出该设计可扩展到多个 defender coalitions（来源：正文，Section 4.4；Algorithm 4）。

## 5. Evaluation

### 5.1 Experiment Setup

实验使用 CIFAR10、CIFAR100、TinyImageNet 三个 image classification benchmark，模型包括 ResNet18 和 modified WideResNet-16-4（来源：正文，Section 5.1）。

默认 FL 设置为 K=10 clients、IID 数据分布、FedAvg、每轮每个 client 训练 1 local epoch、总共最多 100 rounds，aggregation weight 与本地数据量成比例（来源：正文，Section 5.1）。

攻击包括七种 trajectory-based MIAs：Loss-Series、Avg-Cosine、FedMIA-I、FedMIA-II、FTA-C、FTA-L、SeqMIA。Baseline defenses 包括 GradSparse、GradNoise、DPSGD、Mixup、Relaxloss、HAMP（来源：正文，Section 5.1）。

评估指标为 AUC 和 TF01，即 FPR=0.1% 时的 TPR，二者越低表示防御越好。实验报告 5 个 random seeds 的平均结果（来源：正文，Section 5.1）。

### 5.2 Defense Performance

在 partial defense scenario 的 CIFAR100 + ResNet18 上，No Defense 的七种 MIA 平均 AUC 为 0.77，平均 TF01 为 6.59。CoFedMID 在 Pair 场景中平均 AUC 为 0.52、平均 TF01 为 1.58、accuracy 下降 0.01；在 Half 场景中平均 AUC 为 0.51、平均 TF01 为 1.65、accuracy 下降 0.03（来源：Table 1, Table 2）。

相比 baseline，HAMP 虽然整体较强，但在 Avg-C 和 FMIA-I 上明显弱于 CoFedMID；Half 场景中多种 baseline 的 accuracy drop 达 0.05-0.10，而 CoFedMID 仅下降 0.03（来源：Table 1）。

在 uniform defense scenario 中，CoFedMID 对 FMIA-II 和 SeqMIA 的 AUC 分别为 0.54 和 0.69，accuracy 下降 0.04；DPSGD、Mixup、HAMP 在 SeqMIA 上 AUC 分别为 0.98、0.98、0.99，且 accuracy 下降更大（来源：Table 3）。

协作模式优于独立模式。随着 defender coalition 从 2 个 clients 扩展到 10 个 clients，collaborative mode 在 SeqMIA AUC 和 TF01 上整体优于 independent mode，尤其 TF01 更低（来源：Figure 3）。

在 total clients 从 5 到 30 变化时，CoFedMID 在 Pair 和 Half 场景下都保持可扩展性；Pair 场景中客户端数增加有助于降低 utility degradation，Half 场景中客户端总数变化对防御和 utility 影响不大（来源：Figure 4）。

在 non-IID 设置中，作者用 Dirichlet 参数 `beta` 控制异质性。CIFAR100 Pair 场景下，CoFedMID 在 `beta=∞, 10.0, 1.0, 0.5` 时均降低 FMIA-II 和 SeqMIA AUC；例如 `beta=0.5` 时 FMIA-II 从 0.96 降至 0.66，SeqMIA 从 0.99 降至 0.58（来源：Table 4）。

### 5.3 Detailed Analysis of CoFedMID

模块消融显示，class-guided partition 单独即可显著降低 MIA AUC，但带来 utility loss；utility-aware compensation 能缓解 utility loss；aggregation-neutral perturbation 进一步降低主要针对 local models 的 SeqMIA。CIFAR100 上，FMIA-II 从 0.82 降至 0.51，SeqMIA 从 0.89 降至 0.59，最终 accuracy drop 为 0.02（来源：Table 5）。

Bounded class assignment 相比 random assignment 在 CIFAR100 上将 SeqMIA AUC 从 0.66 降至 0.59，并将 accuracy drop 从 0.06 缩小到 0.04；在 CIFAR10 上也降低 utility loss（来源：Table 6）。

Decay-based class assignment 避免固定 class 数量带来的 privacy-utility dilemma。CIFAR100 上 decay 策略在 FMIA-II 和 SeqMIA 上分别达到 0.49 和 0.59，accuracy drop 为 0.03；相比固定较少类别的 `lambda1`，它 utility 更好，相比固定较多类别的 `lambda3`，它防御更强（来源：Table 7）。

Recycling strategy 比较中，MAB 在 CIFAR10 上取得更低 SeqMIA AUC 0.62，并将 accuracy drop 控制在 0.04，而 Rand 和 Seq 的 accuracy drop 分别为 0.08 和 0.09（来源：Table 8）。Figure 5 显示 Dynamic/MAB 策略在早期和后期能自适应减少不必要的高贡献样本回收，降低额外暴露（来源：Figure 5）。

Confidence Regularization 明显降低 recycled samples 的泄露风险。CIFAR100 上加入 CR 后，FMIA-II AUC 从 0.55 降至 0.52，SeqMIA 从 0.80 降至 0.59；CIFAR10 上 SeqMIA 从 0.73 降至 0.61（来源：Table 9）。

Aggregation-neutral perturbation 的超参数分析显示，perturbation strength 对防御影响更大：CIFAR100 上 strength 从 0.05 增至 0.10 时，SeqMIA AUC 约下降 0.05；perturbation ratio 从 0.10 增至 0.25 时，AUC 约变化 0.03（来源：Figure 6）。

### 5.4 Adaptive Attacks

作者设计 adaptive attack：假设攻击者知道 defender coalition，改为攻击 coalition aggregated model，而不是单个 local/global model。实验使用 Loss-S、FMIA-II、FTA-C、SeqMIA，并在 CIFAR10 和 CIFAR100 上评估（来源：正文，Section 5.4）。

CIFAR100 上，CoFedMID Pair 场景对 Loss-S、FMIA-II、FTA-C、SeqMIA 的 AUC 分别为 0.46、0.56、0.49、0.52；Half 场景分别为 0.50、0.55、0.45、0.66。CIFAR10 上，Pair 场景分别为 0.54、0.52、0.53、0.63，Half 场景分别为 0.54、0.55、0.50、0.64（来源：Table 10）。作者认为 SeqMIA 在 adaptive setting 下会绕过 aggregation-level perturbation，AUC 有所升高，但 TF01 仍低于 2%（来源：正文，Section 5.4）。

### 5.5 Overhead of CoFedMID

通信开销主要发生在训练前，coordinator 向每个 client 发送类别分配和扰动配置。默认设置下，若 `T=100`、TinyImageNet `N=200`，额外通信约为 20 KB，相比每轮 tens of MB 的模型更新很小（来源：正文，Section 5.5）。

计算开销方面，class-guided partition 因减少训练样本而降低 runtime；utility-aware compensation 增加训练成本；perturbation overhead 很小。整体平均 runtime 为 undefended FL 的 1.41x。具体而言，CIFAR100 为 1.52x，CIFAR10 为 1.69x，TinyImageNet 为 1.03x（来源：Table 11）。

## 6. Discussion

作者进一步解释 CoFedMID 有效的原因：它提升整体 sample loss，并显著缩小 member 与 non-member-OFL/non-member-IFL 的 loss gap，从而降低 trajectory-based MIAs 的可区分性（来源：Figure 7(a)）。

Figure 7(b) 显示，大多数训练样本在 defended local training 中只被使用约为 undefended setting 的一半；部分样本还会受到 confidence regularization 保护。CoFedMID 对高 loss 样本给予更强保护，对低 loss 样本减少额外防护，从而形成差异化防御（来源：Figure 7(b)）。

局限性包括：第一，privacy-utility trade-off 无法完全避免，尤其 coalition 较大时需要隐藏更多训练数据；第二，本文未处理 poisoning MIAs，假设 coordinator 和 coalition members 诚实；第三，class-guided module 依赖显式 label information，因此自然适合 classification tasks，不直接适用于 unsupervised learning，未来可探索 pseudo-labeling 和其他数据模态（来源：正文，Section 6）。

## 7. Related Works

### 7.1 Membership Inference Attacks

论文回顾了 centralized learning 中由 Shokri et al. 引入的 MIA，以及后续在不同模型和设置下的扩展。FL 中，Nasr et al. 首先利用 per-sample gradients、intermediate features 和 loss values 发起攻击；Li et al. 利用 per-sample gradients across rounds 的 cosine similarity。

作者强调 trajectory-based MIAs 更强，因为它们利用 loss、confidence、gradient norm 等统计量随训练轮次变化的轨迹。FedMIA 和 SeqMIA 是本文重点覆盖的代表性攻击（来源：正文，Section 7.1）。

### 7.2 Membership Inference Defenses

论文将 centralized defenses 总结为 output perturbation、regularization、knowledge distillation、differential privacy 等，它们主要通过降低 overfitting 缩小 member/non-member 差异。

FL defenses 则更多依赖 partial sharing、differential privacy、cryptographic techniques 等。作者指出 Secure Aggregation 等方法能保护传输中的 updates，但无法阻止基于 decrypted global model 的 MIAs；DP 类方法常带来显著 utility loss（来源：正文，Section 7.2）。

## 8. Conclusion

论文提出一个新的现实场景：部分 FL clients 基于自身隐私需求形成 defender coalition，协作抵御 MIAs。CoFedMID 通过减少训练样本暴露、选择性回收高贡献样本、注入聚合中性扰动，在 partial、uniform、independent/collaborative 等多种设置下均优于已有 federated 和 centralized defenses。

作者的核心结论是：client collaboration 不仅能增强 membership privacy protection，还能缓解单独防御带来的 utility loss，是 FL 中 MIA defense 的重要方向（来源：正文，Section 8）。

## Ethical Considerations

实验仅使用公开 benchmark datasets，并在模拟 FL 环境中进行，不涉及真实用户、设备或组织，也不包含 personally identifiable information（来源：正文，Ethical Considerations）。

正面影响是可保护 FL clients 的本地数据，降低 honest-but-curious server 或 coalition 外 clients 的 membership inference 风险。潜在负面影响包括：用户可能高估 coalition 成员诚实时的防御强度；coalition 外 clients 仍不受保护；攻击者可能适配防御；客户端行为变化可能改变整体风险分布（来源：正文，Ethical Considerations）。

## Open Science

作者表示将提供 CoFedMID 的 artifacts，包括 CIFAR10、CIFAR100、TinyImageNet 下载说明，防御和 baseline 源码，运行 CIFAR100 + ResNet18 实验的 scripts，以及用于统计分析和可视化的 Jupyter notebook；工件可通过 Zenodo 和 GitHub 获取（来源：正文，Open Science）。

## Appendix A. Algorithms

Appendix A 给出四个伪代码：Algorithm 1 是 Class-guided Partition；Algorithm 2 是 Utility-Aware Compensation；Algorithm 3 是 Aggregation-Neutral Perturbation；Algorithm 4 是整合三者的 Federated Learning with CoFedMID（来源：Appendix A）。

## Appendix B. Additional Experimental Results

Appendix B.1 的 micro-level MIA analysis 显示，CoFedMID 对训练样本、类别和 protected clients 统一处理，CIFAR10 上 SeqMIA 的 TF01 在不同 clients/classes 间最高差异为 1.27%（来源：Table 12）。

Appendix B.2 显示 non-linear decay functions 可能进一步降低攻击表现。CIFAR100 上 exponential decay 的平均 TF01 为 1.16，test accuracy 为 0.43；linear decay 平均 TF01 为 1.74，test accuracy 为 0.43（来源：Table 13）。

Recycling threshold 分析显示，更低 recycling ratio 通常改善防御且对 utility 影响较小。例如 CIFAR100 Pair 场景中 `rl=0.05` 时 SeqMIA AUC 为 0.53，`rl=0.30` 时为 0.62；test accuracy 均约 0.46-0.47（来源：Table 14）。