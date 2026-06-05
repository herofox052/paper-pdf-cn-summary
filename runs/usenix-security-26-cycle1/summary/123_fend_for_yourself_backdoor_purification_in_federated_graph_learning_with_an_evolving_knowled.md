## 总体概括

这篇文章的大致领域是 Federated Graph Learning (FedGL) 中的 backdoor defense，重点面向图分类与节点分类任务中的 Graph Neural Networks (GNNs) 安全。

它要解决的问题是：现有 FedGL backdoor 防御要么难以处理图数据的复杂拓扑和 non-IID 异质性，要么依赖 trusted server 做检测、聚类或聚合，从而与 SMC、DP 等隐私保护机制存在架构冲突。

作者提出的核心方法是 **GB HINDER**，一个 trusted-server-free、client-side 的防御框架。每个 benign client 使用自己的 trusted historical model 作为 evolving knowledge anchor，对下载的 global model 做本地净化；同时通过 Adaptive Momentum Information Update 选择性吸收 global knowledge，使 anchor 不因本地数据偏置而过时。

重要成果包括：在 NCI1、PROTEINS、DD、AIDS 四个图分类数据集上，GB HINDER 在 Rand-GDBA、Motif-GDBA、NI-GDBA、Opt-GDBA 四类攻击下均将 ASR 压到 10% 以下，同时保持接近无攻击 FedAvg 的 ACC，整体优于 FoolsGold、Flame、RLR、GNNCert、FedTGE 等 baseline（来源：Table 1）。在 node classification、不同 non-IID 程度、不同 GNN backbone、trigger 类型/大小、adaptive attack 和计算开销分析中，GB HINDER 也表现出较好的泛化性与可调节的成本-安全折中（来源：Table 2, Table 10-15, Figure 7）。

## 1 Introduction

论文首先指出，GNNs 常用于包含敏感信息的图数据，例如电商交易、银行用户画像和医疗患者数据；FedGL 允许多方在不共享原始图数据的情况下联合训练 global model，但恶意 client 可通过 poisoned local models 把 backdoor function 注入聚合后的模型。

现有 FL backdoor defenses 通常依赖 server 端比较 weights、gradients 或异常指标，但图数据的复杂 topology 与 non-IID 分布会使 benign updates 天然多样，导致恶意更新与正常异质性难以区分。专门面向 FedGL 的 GNNCert 和 FedTGE 也各有不足：GNNCert 可能因 graph partitioning 损失全局上下文而降低 ACC；FedTGE 依赖 energy-based model 和 server-side aggregation，在 graph-level task 上不稳定。更关键的是，这类 server-centric defense 需要 server 检查 client updates，与 SMC、DP 等隐私保护机制冲突。

作者提出转向 client-centric defense：让每个 benign client “fend for itself”。核心挑战有两个：其一，client 只有有限 local information，如何识别 global model 中的 malicious patterns；其二，如果只依赖 local historical model，又可能因 non-IID 数据和 client dormancy 造成 anchor 偏置或过时。GB HINDER 用 Historical Channel Attention Regularization 解决第一个问题，用 Adaptive Momentum Information Update 解决第二个问题。

贡献包括：提出 trusted-server-free 的 FedGL backdoor defense paradigm；设计包含 topology-aware channel attention 的 Historical Channel Attention Regularization；提出基于 perturbation stability metric 的 Adaptive Momentum Information Update；并在多个 benchmark、attack setting、FL setting、ablation 和 overhead 场景下验证有效性（来源：正文，Section 1）。

## 2 Related Work

### 2.1 Backdoor Attacks to FedGL

本节回顾 GNN backdoor attack 从 centralized setting 发展到 FedGL setting 的过程。早期方法主要设计 subgraph triggers 和注入策略；后续方法追求 stealthiness 和 effectiveness，例如 Graph Trojan Attack (GTA)、Unnoticeable Graph Backdoor Attack (UGBA)、Distribution-Preserving Backdoor Attack (DPBA)。

在 FedGL 中，Rand-GDBA 使用随机 trigger，Opt-GDBA 针对 FedGL 优化 trigger structure 和 placement；NI-GDBA 则属于 non-intrusive attack，不直接修改训练数据，而是训练 client-side perturbation generator 诱导 “natural” backdoor，因而更隐蔽，也更难防御（来源：正文，Section 2.1）。

### 2.2 Backdoor Defenses to FedGL

集中式图防御如 DShield 可直接过滤 poisoned nodes，但这与 FL 中 server 无法访问 client data 的隐私约束不兼容。通用 FL robust aggregation 方法如 FoolsGold、Flame、RLR 通过 similarity 或 directional consistency 识别异常 update，但在 FedGL 中容易被 topology 复杂性和 non-IID 异质性干扰。

FedGL 专用防御中，GNNCert 提供 certified robustness，但可能带来 ACC 下降与 inference overhead；FedTGE 使用 energy-based model 区分 benign/malicious patterns 并指导 server aggregation，但在不同图任务上不稳定。作者因此强调本文目标是只依赖 local information 的 client-deployed defense，不需要 trusted server（来源：正文，Section 2.2）。

## 3 Problem Formulation

### 3.1 Federated Graph Learning

论文将 attributed graph 定义为 `G = (V, E, X)`，其中 `V` 是节点集合，`E` 是边集合，`X` 是节点特征；主要任务是 graph classification，即模型 `F: G -> Y` 预测图标签。

FedGL 中共有 `M` 个 clients，每个 client `k` 持有 local dataset `Dk`，server 在第 `t` 轮选择 client subset `St`，广播 global model `wt`，clients 做 local training 后上传 local models，server 通过 `AGG(·)` 例如 FedAvg 聚合得到下一轮 global model（来源：正文，Section 3.1）。

### 3.2 Threat model

作者沿用已有 FedGL backdoor attack 文献的 threat model。恶意 client 可控制自己的 local training，包括修改训练数据、模型参数和优化过程；它们可访问 shared global model 和自己的 local graphs，但不能访问 benign participants 的数据、updates 或训练过程。

#### 3.2.1 Adversary’s Goal

攻击者目标是在 global graph model 中注入 neural trojan：clean inputs 上模型行为正常，但当输入包含 trigger `δ` 时，模型输出 adversary 指定的 target label `ŷ`。在 FedGL 中，malicious client 会按 poisoning ratio `r` 将本地数据的一部分构造成 backdoor dataset `Dk,b`，并优化 clean loss 与 backdoor target loss 的组合（来源：正文，Section 3.2.1）。

#### 3.2.2 Adversary’s Capability and Knowledge

攻击者控制一部分 malicious clients，可完全操控这些 clients 的 local training；但不能访问或修改 benign clients 的 private datasets、model updates 或 training procedures（来源：正文，Section 3.2.2）。

#### 3.2.3 Defender’s Capability and Goal

每个 benign participant 都是 defender。GB HINDER 部署在 client side，不假设 trusted server 或 public clean dataset。防御目标是最终 global model 同时具有 clean-data ACC 和 backdoor robustness（来源：正文，Section 3.2.3）。

## 4 Methodology

### 4.1 Defense Intuition and Overview

#### 4.1.1 Key Intuition

作者先说明 naive local fine-tuning 不足以清除 backdoor：即使攻击只发生 10 轮，随后再进行 200 轮无 malicious participants 的 FL，backdoor 仍难以被完全消除（来源：Figure 1）。原因有两点：backdoor 在 clean local data 上处于 dormant 状态，cross-entropy loss 对 backdoor neurons 缺少梯度信号；同时每个 client 的 local data 是 partial/non-IID view，难以覆盖全局分布并覆盖 backdoor patterns。

#### 4.1.2 Overview

GB HINDER 的整体流程见 Figure 2，由两个协同组件组成。

第一，Historical Channel Attention Regularization 使用 client 自己的 historical model 作为 benign anchor，约束下载的 global model。它通过 topology-aware channel attention 放大 benign 与 malicious neuron activations 在 channel importance 上的差异，并将 current local model 的 deep-layer representations 对齐到 historical model 的 shallow-layer features。

第二，Adaptive Momentum Information Update 用 perturbation-based robustness metric 动态更新 historical anchor，使其既能保留 trusted local knowledge，又能选择性吸收 robust global knowledge，避免 anchor 因 non-IID 或长期未被选中而过时（来源：Figure 2）。

### 4.2 Historical Channel Attention Regularization

GB HINDER 在 client 被选中时，用上一轮 local model 初始化 historical anchor；如果 client 第一次被选中，则先在本地 clean data 上训练一个 clean model 作为初始 anchor。该 anchor 用于 regularize 下载的 global model。

作者认为 backdoored model 和 benign model 在 clean inputs 上的整体 representations 可能相似，但 channel-wise attention patterns 会有差异。因此提出 topology-aware channel attention：先用 normalized node degree 作为 topological weight 强调高连接节点，再按 channel activation 的 L1 norm 计算 channel weights，最后得到 `HCH(F^l)` 并做 L2 normalization。

由于 GNN message passing 中 shallow layers 更偏 local topology，deep layers 累积 global information，backdoor features 往往在深层被放大。GB HINDER 因此使用 historical anchor 的浅层 channel attention 约束 current local model 的下一层 attention，形成 deep-shallow alignment loss `Lalign`。同时，作者加入 topological consistency loss `Ltopo`，约束相邻节点的 pre-pooling representations 保持一致，以抑制由 trigger 引入的异常拓扑模式。总损失为 `Ltotal = Lce + λ1 Lalign + λ2 Ltopo`（来源：正文，Section 4.2）。

### 4.3 Adaptive Momentum Information Update

仅依赖静态 historical anchor 会导致知识隔离：local data 可能偏置，client 也可能多轮不参与训练，使 anchor 过时。AMIU 用 momentum update 动态更新 anchor：`h = a h + (1-a) w`，其中 `a` 决定保留历史知识和吸收当前 locally purified global model 的比例。

为避免 residual backdoor 污染 anchor，作者用 topological perturbation 模拟 backdoor-like connectivity changes：对 local graph 随机增删边，计算 perturbed graph 在 current model 下的 graph-level embedding 与 original graph 在 historical anchor 下 embedding 的 discrepancy `δ`，并按 graph size 加权。若 `δ` 高，说明 current model 对拓扑扰动敏感，可能仍含 backdoor contamination，于是提高 momentum、减少吸收；若 `δ` 低，则更安全地吸收 global knowledge。最终用 `a = a0(1-exp(-γδ))` 平滑映射到 momentum coefficient。Algorithm 1 总结了 server/client 的完整训练流程（来源：Algorithm 1，正文 Section 4.3）。

## 5 Experimental Evaluation

实验主要评估 graph classification，并扩展到 node classification。默认 backbone 是 GIN，另在 Appendix D 测试 GCN、GAT、GraphSAGE。图分类数据集为 NCI1、PROTEINS、DD、AIDS；节点分类数据集为 CiteSeer、PubMed、Coauthor-CS、Amazon-Photo。图分类数据按 80% train / 20% test 划分。默认 FedGL 设置为 10 个 clients、每轮选择 5 个、FedAvg 聚合、Adam optimizer、learning rate 0.01、每个 selected client 本地训练 10 epochs；GB HINDER 默认 `λ1=1`、`λ2=1`、`a0=0.9`、`γ=10`，并采样 50% edges 计算 `Ltopo`、采样 50% local data 计算 `δ`（来源：正文，Section 5）。

攻击 baseline 包括 Rand-GDBA、Motif-GDBA、Opt-GDBA、NI-GDBA；默认 malicious clients 比例为 20%，trigger size 为 3 nodes，backdoor injection ratio 为 50%。防御 baseline 包括 FoolsGold、Flame、RLR、GNNCert、FedTGE。指标为 clean ACC 和 Attack Success Rate (ASR)（来源：正文，Section 5）。

### 5.1 Comparison with SOTA Methods

Table 1 显示 GB HINDER 在四个图分类数据集、四类攻击下均将 ASR 降至 10% 以下。例如 NCI1 上 NI-GDBA 的 No-Defense ASR 为 86.94%，GB HINDER 降至 8.64%；Opt-GDBA 从 87.11% 降至 6.51%。PROTEINS 上 Opt-GDBA 从 92.83% 降至 6.12%；AIDS 上 Opt-GDBA 从 84.62% 降至 2.35%（来源：Table 1）。

相比之下，GNNCert 虽能在部分场景降低 ASR，但 ACC 损失明显；FedTGE 在 NI-GDBA 上几乎失效，例如 NCI1 NI-GDBA 下 ASR 为 80.94%，AIDS NI-GDBA 下为 86.63%。作者认为 NI-GDBA 不显式修改模型参数，削弱了 FedTGE 这类 malicious update detection 方法的效果（来源：Table 1，正文 Section 5.1）。

### 5.2 Robust to Different Attack Settings

在 poisoning ratio 分析中，No-Defense 的 ASR 随 poisoning ratio 上升而明显升高；某些 server-side detection defense 在高 poisoning ratio 下反而更容易检测攻击，因为恶意影响更明显。GB HINDER 依靠 AMIU 在 global model 更可能被污染时更保守地更新 anchor，因此在不同 poisoning ratio 下保持稳定防御效果（来源：Figure 3）。

在 malicious participation rate 分析中，作者将 malicious client 比例从 10% 调到 50%。随着恶意比例升高，global model 的 ACC 下降、ASR 上升，因为 aggregation 中 malicious parameters 权重变大。GB HINDER 不依赖 server-side filtering，而是通过 benign clients 的 local purification 抵消恶意梯度；当恶意比例过高时 global defense 会退化，但 benign clients 在 aggregation 前的 local models 仍保持较低 ASR，说明 client-side self-preservation 有效（来源：Figure 4）。

### 5.3 Applicability Analysis

作者用 Dirichlet distribution `Dir(α)` 模拟 non-IID，`α` 越小异质性越强，`α=1000` 近似 IID。在 NCI1、PROTEINS、DD、AIDS 上，GB HINDER 在 `α ∈ {0.5,1,5,10,1000}` 下整体保持较低 ASR。例如 NCI1 上 ASR 从 No-Defense 的 72.56%-87.52% 降至 6.01%-9.13%；PROTEINS 上从 85.74%-93.56% 降至 7.68%-8.06%；DD 上从 76.73%-80.64% 降至 5.16%-6.26%；AIDS 上从 80.42%-86.39% 降至 7.98%-11.15%（来源：Table 2）。

作者强调，server-side defenses 在 non-IID 下容易把 benign drift 误判为 malicious update；GB HINDER 不比较不同 clients，而是用每个 client 自己的 trusted historical knowledge 约束 global model，因此更适合异质 FedGL（来源：正文，Section 5.3）。

### 5.4 Parameter Sensitivity and Ablation

不同 loss term 的消融显示，只有 `Lce` 时相当于常规训练，NCI1 Opt-GDBA 下 ASR 为 87.11%；完整 `Lce + Lalign + Ltopo` 达到 ACC 79.87%、ASR 6.51%。移除 `Lalign` 后 ASR 40.53%，移除 `Ltopo` 后 ASR 28.79%，说明二者互补：`Lalign` 侧重 feature/channel-level malicious pathway，`Ltopo` 侧重 topology anomaly（来源：Table 3）。

组件消融显示，在 `α=0.5` 到 `α=1000` 的不同 non-IID 设置下，完整 GB HINDER 的 ASR 为 6.01%-9.13%；去掉 HCAR 后 ASR 升至 29.93%-51.37%，去掉 AMIU 后 ASR 升至 12.72%-41.72%，去掉两者则为 72.56%-87.52%。AMIU 在强 non-IID 下尤其重要，因为它缓解 local anchor 偏置并吸收 robust global knowledge（来源：Table 4）。

layer alignment 策略中，默认 `<l, l+1>` 最优，在 NCI1 + Opt-GDBA 下 ACC 79.88%、ASR 6.51%；same-layer `<l,l>` ASR 为 17.39%，更大跨度 `<l,l+2>` 和 `<l,l+3>` 分别导致 ASR 15.24% 和 47.71%，且后者 ACC 降至 57.56%（来源：Table 5）。

`λ1` 和 `λ2` 的敏感性分析表明，二者过低会导致 regularization 不足、ASR 较高；过高会损害 clean ACC。较好的配置需要较强的 `Lalign` 权重配合较小的 `Ltopo` 权重（来源：Figure 5）。`a0` 过低会使 anchor 过多吸收可能污染的 global knowledge，ASR 升高；`a0` 过高会使 anchor 过时。`γ` 过低会忽视 perturbation signal，过高则会对 benign fluctuation 过度反应（来源：Figure 6）。

## 6 Summary and Future Work

论文总结称，GB HINDER 是一个 trusted-server-free 的 FedGL backdoor defense framework，通过 Historical Channel Attention Regularization 和 Adaptive Momentum Information Update 形成 “purification and evolution” 循环。实验表明其能把 ASR 降到 10% 以下并保持高 ACC，在多种 attack、FL settings、non-IID distributions、ablation 和 overhead 分析中均有效（来源：正文，Section 6）。

作者也承认 GB HINDER 带来 moderate computational and storage costs，因为每个 benign client 需要保存 historical model，并计算 `Ltopo` 与 stability score `δ`。未来方向是探索更 lightweight 的防御架构（来源：正文，Section 6）。

## Ethical Considerations

作者声明 GB HINDER 是防御性研究，目标是提升 FedGL 在金融、医疗等安全关键应用中的可信性。实验只使用 public open-source benchmark datasets，不处理私人或可识别个人信息。潜在风险是防御机制的公开可能帮助攻击者设计 adaptive attacks，但作者认为透明发布有助于社区评估局限并发展更强防御（来源：正文，Ethical Considerations）。

## Open Science

作者提供 artifact package，包括 GB HINDER source code、复现实验所需配置、baseline comparisons 和 ablation studies。材料发布在 Zenodo，DOI 为 `10.5281/zenodo.17898578`（来源：正文，Open Science）。

## A Details on Datasets

Appendix A 给出数据集统计。graph-level datasets 包括 NCI1、PROTEINS、DD、AIDS，图数量分别为 4,110、1,113、1,178、2,000；平均节点数分别为 29.87、39.06、284.32、15.69；类别数均为 2（来源：Table 6）。

node-level datasets 包括 CiteSeer、PubMed、Coauthor-CS、Amazon-Photo，节点数分别为 3,327、19,717、18,333、7,650；边数分别为 4,732、44,338、81,894、119,081；类别数分别为 6、3、15、8（来源：Table 7）。

## B Impact of Different Server Settings

无攻击环境下，GB HINDER 的 ACC 与 FedAvg 基本接近：NCI1 为 79.87 vs 80.42，PROTEINS 为 73.26 vs 75.95，DD 为 72.08 vs 71.46，AIDS 为 99.02 vs 99.74（来源：Table 8）。

不同 client 总数和参与率下，GB HINDER 仍有效。例如 20 clients、50% participation 时，Opt-GDBA ASR 为 86.53%，GB HINDER 降至 6.98%；40 clients、100% participation 时，Opt-GDBA ASR 为 59.72%，GB HINDER 为 8.17%（来源：Table 9）。

## C Applicability to Node Classification Tasks

在 node classification 上，作者移除不适合 graph-level certification 的 GNNCert，并加入 GTA-GDBA、UGBA-GDBA。GB HINDER 在四个节点数据集上整体保持低 ASR。例如 CiteSeer 上 Rand-GDBA/GTA-GDBA/UGBA-GDBA 的 GB HINDER ASR 为 7.53%、11.58%、5.67%；PubMed 上为 13.74%、8.92%、9.51%；Amazon-Photo 上为 7.24%、2.11%、8.39%（来源：Table 10）。这说明 GB HINDER 的机制不局限于 graph classification。

## D Impact of Different Model Architectures

作者在 GCN、GIN、GraphSAGE、GAT 上测试 backdoor attack 有效性和 GB HINDER 的防御能力。Table 11 显示不同 backbone 下攻击本身普遍有效，例如 NCI1 Opt-GDBA 的 ASR 在 GIN/GCN/GAT/GraphSAGE 上分别为 87.11%、81.76%、87.98%、96.68%（来源：Table 11）。Figure 7 显示 GB HINDER 在不同 GNN architectures 上均能缓解 backdoor，作者解释其原因是 `Lalign` 和 `Ltopo` 作用于中间层 activations 与 pre-pooling node representations，这些是多数 GNN backbone 的通用结构（来源：Figure 7，正文 Appendix D）。

## E Impact of Trigger Types and Sizes

不同 trigger type 下，GB HINDER 对 EXPBA、GTA、UGBA、DPBA 均有效：No-Defense ASR 分别为 78.19%、92.67%、89.12%、93.54%，GB HINDER 分别降至 6.11%、12.39%、2.65%、9.50%（来源：Table 12）。作者指出，即使 UGBA/DPBA 尝试保持 feature 或 structural distribution，攻击仍需形成 malicious neural pathway，因而可被 channel attention alignment 捕获。

不同 trigger size 下，GB HINDER 对 Rand-GDBA、Motif-GDBA、NI-GDBA、Opt-GDBA 均保持较低 ASR。例如 Opt-GDBA trigger size 2/3/4 时，No-Defense ASR 为 42.71%、87.11%、82.20%，GB HINDER ASR 为 6.71%、6.51%、1.98%（来源：Table 13）。作者认为较大 trigger 造成更明显 topology 与 feature anomaly，反而更容易被 regularization 惩罚。

## F Adaptive Attacks

作者构造 UGBA+，在 UGBA 已包含 `Ltopo` 的基础上进一步把 `Lalign` 加入攻击优化目标，用于测试 adaptive attack。结果显示 GB HINDER 仍能降低 ASR：NCI1 上 UGBA+ ASR 为 69.11%，GB HINDER 后为 12.31%；PROTEINS 为 44.62% 降至 6.71%；DD 为 68.43% 降至 18.62%；AIDS 为 38.45% 降至 3.57%（来源：Table 14）。作者认为攻击者需要同时绕过 inter-layer attention regularization 和 topological consistency，形成冲突的多目标优化，削弱 backdoor effectiveness。

## G Computational Overhead

GB HINDER 的额外成本主要来自 client 端保存上一轮 local model，以及计算 `Ltopo` 和 stability score `δ`。实验在 GTA-GDBA、30% malicious clients、50% poisoning ratio 下比较 FedAvg、FedTGE、GNNCert 和不同采样率的 GB HINDER。

Table 15 显示 GB HINDER 不增加 server-side overhead，而 FedTGE 和 GNNCert 有额外 server time；但 GB HINDER 增加 client-side computation。例如 NCI1 上 FedAvg client time 为 0.5012s，GB HINDER 5%/25%/50% sampling 分别为 1.8686s、2.2751s、3.8260s，对应 ASR 为 21.80%、17.57%、12.39%。AIDS 上 FedAvg 为 0.2067s，GB HINDER 5%/25%/50% sampling 为 0.6932s、1.6507s、2.0160s，对应 ASR 为 18.13%、11.59%、6.96%（来源：Table 15）。作者认为可通过降低 sampling rate 或在接近 IID 场景中弱化部分模块，在安全性和计算效率之间调节。