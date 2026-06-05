## 总体概括

这篇文章的大致领域是 graph adversarial defense，目标是在 graph topology 与 node feature 被 adversarial attacks 同时扰动时，寻找图的内在 adversarial resilience critical state。它要解决的问题是：现有 preprocessing-based defenses 往往依赖预设删除比例或 similarity threshold，无法解释为什么删除有效，也难以避免误删原始有效边；同时，现有方法通常把 topology 与 feature 分开约束，而不是进行真正的 topology-feature joint learning。

研究动机来自作者对 Metattack 的观察：攻击会提高 adjacency matrix rank 和 singular values，并使 connected nodes 的 feature difference density 右移，说明攻击倾向于在 feature-dissimilar nodes 之间建立连接，从而破坏 topology 与 feature 的共同语义结构（来源：Figure 1）。作者提出 TopFeaRe，将 adversarial perturbations 映射为 complex dynamic system (CDS) 的 oscillations，用 equilibrium-point theory 寻找 asymptotically-stable equilibrium point (ASEP)，并据此删除低 topology-feature similarity 且满足关键参数约束的边。

重要成果包括：在 Cora_ML 上，TopFeaRe 在 Metattack、CE-PGD、DICE 下相对 preprocessing baselines 的最高提升分别达到 16.41%、1.77%、3.26%（来源：Table 2）；结合 GCN/GAT/HANG/Mid-GCN 后，在多个数据集和 RAP=5%-25% 下普遍提升 robustness（来源：Table 3, Tables 12-15）；在 targeted attack Nettack 上，TopFeaRe 在 Citeseer 的 perturbation count 0-5 下均优于 baselines，提升约 0.91%-2.32%（来源：Table 7）。

## 1. Introduction

论文首先说明 graph 同时包含 linkage/connectivity 与 node attributes/features，GNN、GCN、GAT 等模型依赖这两类信息完成 node classification、link prediction、graph alignment 等任务。Graph adversarial attacks (GAAs) 可以通过 edge addition/removal、node injection 或 feature modification 产生难以察觉的扰动，使模型输出错误结果；在 loan-networked systems、eCommerce 等安全关键场景中，这可能让恶意节点伪装成高信誉用户。

作者将现有防御分为两类：adversarial purification/preprocessing，例如 GCN-SVD、GCN-Jaccard、GNNGuard；以及 robustness enhancement on GNNs，例如 GAT、RGCN、HANG。TopFeaRe 属于前者，但试图从 topology-feature entanglement 的角度解释并定位图的内在 attack-resilient state。论文贡献包括：分析 GAA 影响的 topology/feature 性质；设计 topology-feature-entangled function 来建模扰动动态图；并在五个真实图数据集、三种 non-targeted attacks 与一种 targeted attack 上验证效果（来源：正文，Section 1）。

## 2. Problem Statement and Our Solution

### 2.1 Affections of Adversarial Attack

作者用 Metattack 观察 Cora、Cora_ML、Citeseer 上的变化：随着 perturbation rate 增大，adjacency matrix rank 明显上升；singular values 也上升，尤其是中段 singular values；connected nodes 的 feature difference density 出现 right-transfer，说明被连接的节点特征差异增大（来源：Figure 1）。这些现象支持作者的核心判断：GAA 不只是改边，也通过 topology-feature mismatch 误导 GNN 的 representation learning。

### 2.2 Problem Definition

作者提出三个问题。第一，preprocessing-based methods 为什么有效、删除多少边才合适，以及是否会误删原始有效结构；GCN-SVD 和 GCN-Jaccard 依赖 low-rank 或 feature similarity threshold，但阈值缺乏内在依据。第二，现有方法是否真正实现 topology 与 feature 的 jointly-learning；例如 Pro-GNN 使用多个 loss 分别约束 sparsity/low-rank、feature difference 和 downstream task，并非统一 entangled modeling。第三，graph data 的 equilibrium-point state 是否能进一步增强 neural-network learning 的 robustness。

### 2.3 Solution Overview

TopFeaRe 的方案是把 adversarial perturbations 映射为 CDS oscillations，把 graph topology 与 node feature 投影为两个 characteristic spaces，构造 2D topology-feature-entangled perturbation functions，并用 ASEP 定义图的 critical attack-resilient state。实现上，作者利用 ASEP 指导 contaminated graph reconstruction，推断需要删除的边，从而增强 attack resilience（来源：正文，Section 2.3）。

## 3. Adversarial Attack Modeling

### 3.1 Graph-Dynamics Metric

作者把 GAA 中连续修改 edges/nodes、连接 feature-dissimilar nodes 的过程称为 adversarial learning，并用 differential-form dynamic equation 表示节点状态随时间变化。每个节点的 dynamics 包含自身 linear dynamics 与邻居带来的 nonlinear influence，累计 adverseness 通过时间积分刻画（来源：正文，Section 3.1）。

### 3.2 1D Condensed Perturbation Metric

由于给每个节点建立高维 dynamic function 难以保证 ASEP，作者使用 dimension reduction，把整图 dynamics 压缩为 1D metric。节点状态被定义为 degree centrality，整图状态 `xGra` 是按 out-degree 加权的节点状态平均；控制参数 `βGra` 则结合 in-degree 与 out-degree。作者用 Michaelis-Menten Equation 形式建模 nonlinear perturbation，得到一维状态变化方程，并说明 `xGra` 越高表示 graph attack resilience 越强，`xGra -> 0` 表示图被完全破坏（来源：正文，Section 3.2）。

### 3.3 2D Entangled Perturbation Metric

作者认为 topology 与 feature 在 GAA 中相互纠缠：攻击边通常连接 feature-dissimilar nodes，而 topology 又影响 feature aggregation。因此将 pairwise function 扩展为 `H(ri, rj, qj)`，其中 `ri` 表示 topology dynamics，`qi` 表示 feature dynamics。进一步定义 degree centrality、feature distinction、connectivity/correlation strength 等量，推导出整图层面的两个 entangled dynamic variables：`rGra` 和 `qGra`，分别表示 topology adversarial resilience 与 feature adversarial resilience（来源：正文，Section 3.3）。

### 3.4 Generalizability

作者承认寻找合适的 ASEP-reserved function 仍然困难，因此 TopFeaRe 用 heterogeneous mean field (HMF) theory 将整图 adversarial perturbations 压缩为 1D/2D condensed expression。只要图包含 nodes 和 edges，HMF 就可用于近似整图信息；Michaelis-Menten Equation 只是一个满足 ASEP 存在条件的选择，理论框架可替换为其他满足条件的 dynamic function（来源：正文，Section 3.4）。

## 4. Theoretical Analytics

### 4.1 Critical Attack-Resilient State Prerequisite

作者用 CDS stability theory 解释 graph resilience：non-stability 对应扰动后走向 chaotic state，stability 对应在有限范围内变化，asymptotic stability 对应最终收敛到 equilibrium point。Theorem 4.1 给出动态系统存在 ASEP 的广义条件；Theorem 4.2 推导 perturbation-domain boundary，即 nonlinear perturbation 与状态变量的比值需满足不等式；Theorem 4.3 证明 2D dynamic-variation mapping equation 在分解为 topology 与 feature 两个 1D function 后可具有 asymptotic stability（来源：正文，Section 4.1；Appendix A；Appendix B）。

### 4.2 Surface of Asymptotic Stability

作者用 Cora_ML 在 Metattack、CE-PGD、DICE 下验证理论 surface。实验中 perturbation rate 从 3% 增加到 30%，步长为 3%；Algorithm 1 根据 adjacency matrix 与 feature matrix 输出 `rGra`、`qGra`、`<γr>`、`γq`（来源：Algorithm 1；正文，Section 4.2）。结果显示实际网络的 topology state 与 feature state 会落到推导出的 2D theoretical surface 附近，且随着 adversarial perturbation rate 上升，两个 entangled variables 呈下降趋势，表示 attack resilience 逐渐减弱（来源：Figure 2；Figure 3）。

## 5. Implementation

TopFeaRe 的 defense implementation 基于这样一个判断：GAA 会引入连接 feature-dissimilar nodes 的恶意边，因此防御应识别并删除这些边。作者用 2-hop neighbors 的 Jaccard similarity 衡量 topology similarity，用 cosine similarity 衡量 feature similarity，并用 `S(nodei,nodej)=WJ*J+WC*C` 融合两者（来源：正文，Section 5）。

Algorithm 2 输入 graph `G=(A,X)`、权重 `WJ/WC` 与 adversarial perturbation rate `α`，按 similarity 升序尝试删除低相似度边；每次删除后检查关键参数 `γr` 与 `γq` 的变化，如果不满足约束则恢复该边，以降低误删有效边的风险。`α` 控制优化比例（来源：Algorithm 2）。

## 6. Experiment Evaluation

### 6.1 Configuration

实验使用五个真实图数据集：Cora_ML、Cora、Citeseer、Amazon Photo、PubMed。它们的规模分别为：Cora_ML 2810 nodes/7981 edges/2879 features/7 classes；Cora 2485/5069/1433/7；Citeseer 2110/3668/3703/6；Photo 7487/119043/745/8；PubMed 19717/44325/500/3。五个数据集的 degree correlation 都接近 0，从 -0.0855 到 0.0438（来源：Table 1）。

攻击包括 non-targeted Metattack、CE-PGD、DICE，以及 targeted Nettack。Baselines 包括 GCN、GAT、HANG、GCN-SVD、GCN-Jaccard、Mid-GCN。Non-targeted attacks 的 RAP 从 0% 到 25%，步长 5%；targeted attack 选择 test set 中 degree > 10 的节点，perturbation count 从 1 到 5；训练/验证/测试节点比例为 10%/10%/80%，结果取 10 次实验平均。TopFeaRe 的 `α` 从 `{0.75,0.8,0.85,0.9,0.95,0.99}` 选择，`WJ=0.3`、`WC=0.7`，硬件为 NVIDIA A800 80GB PCIe（来源：Appendix C）。

### 6.2 Performance

与 preprocessing-based baselines 相比，TopFeaRe 在 Cora_ML 上整体优于 GCN-SVD 与 GCN-Jaccard。RAP=25% 时，在 Metattack、CE-PGD、DICE 下分别比 second-best baseline 高 16.41%、1.77%、3.26%；即使 RAP=0%，TopFeaRe 也能通过删除少量 dissimilar edges 提升 clean graph 上的表现（来源：Table 2）。在 Cora、Citeseer、Amazon Photo、PubMed 上，TopFeaRe 也总体取得更高 node classification accuracy（来源：Tables 8-11）。

与 neural network-optimized baselines 结合时，TopFeaRe 先按 ASEP 修改 adjacency matrix，再运行 GCN/GAT/HANG/Mid-GCN。作者报告在 RAP=5%-25% 下，GCN、GAT、HANG、Mid-GCN 的平均提升分别为：Cora_ML 上 13.095%、8.67%、1.06%、0.43%；Cora 上 18.75%、7.78%、4.04%、1.81%；Citeseer 上 13.26%、5.71%、2.77%、0.38%；Amazon Photo 上 4.54%、9.39%、1.01%、1.23%；PubMed 上 7.30%、14.86%、7.29%、2.26%（来源：正文，Section 6.2；Table 3；Tables 12-15）。

### 6.3 Ablation Studies

Topology 与 feature 的 ablation 显示，单独使用 topology 或 feature 均有一定效果，但两者结合最强。在 Metattack 下，combined version 相比单一因素的 accuracy 提升范围为：Cora_ML 1.33%-10.75%，Cora 1.39%-16.41%，Citeseer 3.02%-8.92%（来源：Table 4）。进一步去除 degree centrality 与 feature distinction 后性能下降；在 Citeseer、Metattack、RAP=5%-25% 下，使用这些参数的 accuracy 从 0.7159 到 0.6647，均高于不使用时的 0.6831 到 0.5870（来源：Table 5）。针对 HMF 假设，作者在 Citeseer 上改变 degree correlations，结果显示 DC 对 accuracy 影响较小（来源：Table 6）。

### 6.4 Properties Variation

作者验证 TopFeaRe 是否能反向修复 Figure 1 中观察到的攻击现象。Rank variation 结果显示，三种 GAAs 会随 RAP 从 5% 增至 25% 提高 adjacency matrix rank，而 TopFeaRe 能显著降低 rank，说明它通过删除 dissimilar-node edges 缓解了攻击引入的复杂拓扑结构（来源：Figure 4；Figure 5）。Singular-value variation 显示，Metattack、CE-PGD、DICE 都会提高 Cora_ML 与 Citeseer 的 singular values，而 TopFeaRe 能降低这些 singular values（来源：Figure 6；Figure 7）。Feature-smoothness variation 显示，在 RAP=25% 时，攻击后 feature difference 从低差异区域转向高差异区域，而 TopFeaRe purified graph 使边重新集中到低 feature-distinction 区域（来源：Figure 8；Figure 9）。

### 6.5 Against Targeted Adversarial Attack

针对 Nettack，作者在 Citeseer 上比较 TopFeaRe 与 GCN、GAT、HANG、GCN-SVD、GCN-Jaccard。TopFeaRe 在 perturbation count 0-5 均取得最高 accuracy：0.8617、0.8544、0.8573、0.8588、0.8466、0.8491；相对 second-best baseline 的提升为 2.27%、1.73%、2.01%、2.32%、0.91%、1.29%（来源：Table 7）。这说明 TopFeaRe 不仅能抵抗 non-targeted attacks，也能缓解 targeted attack。

### 6.6 Computational Complexity

作者设 `E(n)` 为随 node number `n` 变化的 edge function，TopFeaRe 的计算复杂度主要由 edges 数量决定，为 `O(E(n))`；考虑 RAP 后，总复杂度写为 `O(E(n+n*RAP))`。在 Citeseer 上，作者展示了 RAP=5% 与 15% 时 graph size 增大带来的 time overhead（来源：Figure 10；正文，Section 6.6）。

## 7. Related Work

论文回顾了 graph adversarial attacks 与 defenses。攻击方面包括 Metattack、CE-PGD/CW-PGD、DICE，以及 Property Inference Attacks (PIA)、Structural Member Inference Attacks (SMIA)、link stealing attacks 等。防御方面，一类修改 graph topology/node features，例如 GCN-Jaccard 基于 Jaccard threshold 删除 dissimilar edges，GCN-SVD 用 low-rank approximation 清理 perturbed graph；另一类增强 GNN model robustness，例如 ProGNN、graph neural ODEs、Graph-Coupled Oscillator Networks 等（来源：正文，Section 7）。

## 8. Conclusion

论文总结认为，GAAs 会同时破坏 node connections 与 feature relationships，因此 1D simplified model 不足以描述完整变化。TopFeaRe 构造包含 topology adversarial resilience 与 feature adversarial resilience 的 2D model，并用 ASEP 理论解释 critical resilient state。实验表明，该模型能捕获三种 non-targeted attacks 和一种 targeted attack 下 disrupted graphs 的关键特征，并能指导 graph purification 策略，在多个 datasets 与 models 上提升 adversarial robustness（来源：正文，Section 8）。

## Ethical Considerations

作者说明 TopFeaRe 主要是 defense-oriented framework，但实验中使用 GAAs 可能带来误用风险。论文使用的 Cora_ML、Cora、Citeseer、Amazon Photo、PubMed 均为 open-sourced datasets，且不直接涉及个人敏感信息；研究团队强调攻击与防御实验在受限环境下进行，并讨论了对 data owner、attacker、defender 和 broader public 的潜在影响（来源：Ethical Considerations）。

## Open Science

作者表示所有实验基于 open-source benchmark，五个数据集仅用于实验评估与性能分析。代码和数据集开源于 Zenodo：`https://doi.org/10.5281/zenodo.17920431`（来源：Open Science）。