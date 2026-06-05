## 总体概括

这篇文章的大致领域是 graph privacy / privacy attacks against graph generative diffusion models。它研究 Graph Generative Diffusion Models (GGDMs) 在黑盒访问场景下是否会泄露训练图数据的信息。

它要解决的问题是：攻击者只能通过 API 或 online marketplace 调用目标 GGDM 并获得 generated graphs / synthetic graphs，是否仍能推断训练集 Φtrain 的图结构、统计属性或某个目标图的 membership。研究动机来自 GGDMs 在 social networks、biological networks、healthcare graphs、molecular/protein graphs 等场景中可能训练于敏感或专有数据；若生成图保留训练数据痕迹，则会导致隐私和 intellectual property 泄露。

作者提出三类 black-box inference attacks：Graph Reconstruction Attack (GRA)、Property Inference Attack (PIA)、Membership Inference Attack (MIA)。核心思想是直接从 generated graphs 中构造结构相似性特征：GRA 通过 graph alignment 找到 generated graph 之间的最相似对应并取重叠边；PIA 直接统计 generated graphs 的 graph density、average degree 等属性；MIA 训练 shadow GGDM，并用 Anonymous Walk Embeddings (AWEs) 与多种 similarity metrics 构造攻击特征。

重要成果包括：GRA 在 6 个真实数据集和 3 类 GGDM 上达到 0.72 到 0.99 的 F1，exact match 覆盖率 R1 最高 0.22，F1>0.75 覆盖率 R2 最高 0.36（来源：Table 2）。PIA 对 average degree 的绝对误差不超过 0.312，对 graph density 的绝对误差小于 0.049（来源：Table 3；正文，Section 6.3）。MIA 在 non-transfer setting 下最高 AUC 达 0.999（来源：Table 4），dataset transfer setting 下仍保持有效，AUC 范围约为 Ours-1 的 0.61 到 0.96、Ours-2 的 0.66 到 0.90（来源：Figure 6；正文，Section 6.4）。作者还提出两种基于 saliency map 的防御，通过翻转 least important edges / non-edges，在攻击效果和模型 utility 之间取得优于 DP-SGD 与 random flipping 的 trade-off（来源：Figure 7、Figure 8）。

## 1 Introduction

作者指出，graph generation 是 graph learning 的重要任务，可用于 recommender systems、social network analysis、drug discovery 等。Diffusion models 通过 forward process 加噪和 reverse process 去噪来学习数据分布，近年来被扩展到 graph generation，形成 GGDMs。

论文的核心安全问题是：GGDMs 通常需要大量训练图，而这些图可能包含隐私关系、专有 protein-protein interaction / gene regulatory network 信息、healthcare 图中的 patient-treatment-provider 关系等。已有 graph learning 隐私攻击多依赖 probability vectors、node/graph embeddings 或 gradients，但 GGDMs 的输出是 generated graphs，且缺少输入图与输出图之间的一一对应，因此现有攻击不能直接用于黑盒 GGDM。

作者的贡献是首次系统研究 GGDMs 的训练数据隐私泄露，并提出三类 black-box attacks。GRA 通过 generated graph 之间的 alignment 与 edge overlap 重构训练图结构；PIA 直接从 generated graphs 推断训练集统计属性；MIA 通过 shadow model training 和 similarity-based features 判断目标图是否在训练集中。实验覆盖 6 个真实数据集和 3 个 state-of-the-art GGDMs，并进一步提出两种 perturbation-based defenses（来源：Table 1；正文，Section 1）。

## 2 Related Work

本节将相关工作分为三类。

第一类是 graph generative diffusion models。作者将现有 GGDMs 分为 Score-based Generative Models (SGM)、Denoising Diffusion Probabilistic Models (DDPMs)、Stochastic Differential Equation-based Models (SDEs)。SGM 使用 score function 表示数据分布，DDPM 通过 Markov transition kernels 加噪并训练网络预测噪声，SDE 用 stochastic differential equations 建模连续扩散过程。

第二类是 generative diffusion models 上的 inference attacks。已有工作主要针对 image 或 text-to-image diffusion models，包括 data extraction / reconstruction、property inference、membership inference。论文强调这些方法难以直接迁移到 graph，因为 graph 具有 variable sizes、variable topologies、permutation invariance，并通过 higher-order structural patterns 承载敏感信息（来源：Table 1）。

第三类是 graph data 上的 inference attacks，包括 MIA、AIA、PIA、GRA。但这些方法通常依赖 graph classification 输出、node/graph embeddings 或 gradients，而 GGDMs 的输出和训练过程不同，因此不适用于本文的黑盒 GGDM 场景。

## 3 Generative Diffusion Models on Graphs

本节介绍 GGDMs 的基本机制。Graph diffusion models 通常包含 forward process 和 reverse process：forward process 将原始图逐步扰动为噪声，reverse process 学习从噪声逐步恢复图结构。论文中 “synthetic graphs” 和 “generated graphs” 互换使用。

SGM-based graph generation 在 forward process 中注入不同强度的 Gaussian noise，并训练 noise-conditional score network 来估计 score function；reverse process 使用 learned score model 从噪声生成图。

DDPM-based graph generation 使用 Markov transition kernels 对原始数据加 Gaussian noise，并训练 neural network 预测每一步加入的噪声，从而在 reverse process 中恢复数据。

SDE-based models 使用 forward SDE 描述状态变量随时间演化并加噪，再通过 reverse SDE 和 score function estimation 从噪声生成 synthetic graphs。

## 4 Motivation and Threat Model

### 4.1 Motivations

作者从 MLaaS 和 model marketplace 场景出发：Amazon Web Services、Google AI Hub、Modzy、Microsoft Azure Cognitive Services、IBM Watson 等平台使模型共享和 API 调用更普遍，但也带来训练数据泄露风险。GGDMs 若作为服务开放，攻击者可能只通过输出图推断训练集中的敏感结构或统计信息。

### 4.2 Threat Model

论文关注 privacy attacks on training data，而不是窃取模型结构或参数。目标模型记为 Φ，训练集为 Φtrain。攻击者的知识包括可选的 shadow graphs GS，以及对目标模型 Φ 的访问。

本文主要考虑 black-box setting：攻击者只能向 Φ 输入自己的 graphs 或 random graphs，并接收 generated graphs Ĝ。攻击目标包括三类：重构 Φtrain 中的图结构，即 Graph reconstruction；推断训练集中的 predefined properties 或 aggregate characteristics，即 Property inference；判断目标图 G 是否属于 Φtrain，即 Membership inference（来源：Figure 1）。

## 5 Inference Attacks

### 5.1 Graph Reconstruction Attacks

#### 5.1.1 Attack Overview

GRA 的目标是从目标 GGDM 生成的图 Ĝ 中恢复训练集 Φtrain 的图结构。攻击流程是先获得大量 generated graphs，然后将每个 generated graph 与 generated graph set 中最相似的 counterpart 对齐，最后从相似图对的重叠边推断训练图边集合（来源：Figure 2）。

#### 5.1.2 Attack Model

GRA 包含 graph generation、graph alignment、edge inference 三步。攻击者先调用目标模型 Φ，得到 synthetic graphs Ĝ。随后使用 REGAL 做 graph alignment：REGAL 根据 degree distributions 和 node features 提取 node identity，通过 low-rank matrix factorization 得到 node representations，再用 k-d trees 贪心匹配相似节点。

在 edge inference 阶段，作者对每个 generated graph gi 找到平均 node representation difference 最小的 counterpart ĝj，并选择 top-k% 最小差异的图对；实验中 k=10%。对每个选中图对，攻击取两个图 edge sets 的交集来构造 reconstructed graph，作者也尝试过 union，但 intersection 表现更好（来源：正文，Section 5.1.2；Algorithm 1）。

### 5.2 Property Inference Attacks

#### 5.2.1 Attack Overview

PIA 的目标是从 generated graphs 推断 Φtrain 的统计属性。论文关注两类属性：训练图的平均统计属性，例如 graph density、average node degree；以及训练图在不同 property ranges 中的分布比例（来源：Figure 3）。

#### 5.2.2 Attack Model

PIA 只有 graph generation 和 property inference 两步。攻击者调用 Φ 得到 Ĝ，然后直接在 Ĝ 上计算 property value，用 P(Ĝ) 近似 P(Φtrain)。这种方法简单，但实验显示 generated graphs 的统计属性与训练集高度接近，因此足以构成有效攻击。

### 5.3 Membership Inference Attacks

#### 5.3.1 Attack Overview

MIA 的目标是判断目标图 G 是否在 Φtrain 中。攻击者拥有 shadow graphs GS，并能用同类服务训练 shadow model ΦS。流程是：用 GS 的一部分训练 ΦS，将 member 和 non-member shadow graphs 输入 ΦS 生成 synthetic graphs，再基于 graph similarity 构造 attack features 并训练 attack classifier；推理时对目标图 G 执行同样的特征构造并输出 membership label（来源：Figure 4）。

#### 5.3.2 Attack Model

MIA 包含四步：shadow model training and graph generation、attack feature construction、attack model training、membership inference。

作者设计两种 attack features。Atrain-1 基于 generated graphs 与对应 shadow graph 之间的相似度：若输入图是 member，生成图应更接近该输入图。Atrain-2 基于 generated graphs 内部的 pairwise similarity：若输入图是 member，生成图之间应更相似。两者都使用 Anonymous Walk Embeddings (AWEs) 将图转为 embedding，并计算 Dot product、Cosine similarity、Euclidean distance-based difference、Jensen-Shannon Diversity (JSD) 四类 similarity metrics。Atrain-1 的特征维度为 N×4，Atrain-2 的特征维度为 N(N-1)/2×4，其中 N 是每个输入图生成的图数量（来源：正文，Section 5.3.2；Algorithm 3）。

## 6 Evaluation

### 6.1 Experimental Setup

实验使用 Python 和 PyTorch 实现，在 NVIDIA A100-PCIE-40GB 上运行。数据集包括 6 个真实图数据集，覆盖 molecule、protein、citation network、social network 四类 domain：MUTAG、QM9、ENZYMES、Ego-small、IMDB-BINARY、IMDB-MULTI。数据集规模从 MUTAG 的 188 个 graphs 到 QM9 的 133,855 个 graphs；IMDB-BINARY 有 1,000 个 graphs，IMDB-MULTI 有 1,500 个 graphs（来源：Table 5）。

目标模型包括 3 个 state-of-the-art GGDMs：EDP-GNN 代表 SGM，GDSS 代表 SDE-based model，Digress 代表 DDPM。数据按 0.7/0.1/0.2 划分为 training / validation / testing sets，target 和 shadow models 都使用 early stopping，当 loss 连续 50 个 epochs 不改善时停止（来源：正文，Section 6.1）。

### 6.2 Graph Reconstruction Performance

GRA 的评估指标包括 edge-level Precision、Recall、F1，以及 global metrics：R1 表示 exact-matched training graphs 的比例，R2 表示攻击 F1 score 超过 0.75 的训练图比例。每个 dataset 和 target model 生成 1,000 个 graphs 后执行 GRA（来源：正文，Section 6.2）。

实验结果显示，作者方法在所有 GGDMs 上 F1 为 0.72 到 0.99。最高 F1 为 0.99，出现在 GDSS / IMDB-M；R1 最高为 0.22，出现在 GDSS / MUTAG；R2 最高为 0.36，出现在 EDP-GNN / ENZYMES（来源：Table 2）。相比 Baseline-1 和 Baseline-2，作者方法整体 F1 和 coverage 更高；例如 EDP-GNN / IMDB-B 上 Baseline-2 precision 为 0.96，但 recall 仅 0.31，F1 只有 0.47，而作者方法 F1 为 0.92（来源：Table 2；正文，Section 6.2）。

### 6.3 Property Inference Performance

PIA 评估目标是比较真实 Φtrain 属性与从 generated graphs 推断属性之间的 absolute difference。实验每个 dataset 和 target model 生成 1,000 个 graphs，考察 graph density、average node degree、average number of triangles per node、graph arboricity，并对 property ranges 做 k={5,10} 的 bucketization（来源：正文，Section 6.3）。

对 average degree 和 density，PIA 的误差很小：average node degree 绝对误差不超过 0.312，density 绝对误差小于 0.049；对应相对误差分别低于 7.5% 和 18.8%（来源：Table 3；正文，Section 6.3）。例如 IMDB-M 上 EDP-GNN 的 average degree 差异仅 0.005，原始 average degree 为 5.266（来源：Table 3）。

对分布型属性，k=5、IMDB-B 设置下，inferred distributions 与 Φtrain 的分布高度一致；density 各 range class 的 absolute ratio difference 为 0.001 到 0.028，average degree 为 0 到 0.014（来源：Figure 5；正文，Section 6.3）。附录中 k=10、IMDB-M 的结果也显示类似趋势，density、degree、triangles、arboricity 的 range distribution 都接近真实训练集（来源：Figure 9）。

### 6.4 Membership Inference Performance

MIA 使用 Accuracy、AUC、TPR@0.1FPR 三个指标。每个 dataset 和 target GGDM 中，原始数据先分为 50% target training member graphs 和 50% non-member graphs；再从两类中各采样 50% 构造 MIA training set，剩余构造 MIA testing set。每个输入图生成 100 个 graphs 来构造 attack features（来源：正文，Section 6.4）。

在 Setting 1，即 shadow 和 target graphs 来自同一 dataset 的 non-transfer setting 中，Ours-1 的 Accuracy 为 0.650 到 0.955，AUC 为 0.763 到 0.992；Ours-2 的 Accuracy 为 0.698 到 0.999，AUC 为 0.750 到 0.999，TPR@FPR 最高为 0.985（来源：Table 4；正文，Section 6.4）。Ours-2 通常优于 Ours-1，说明 generated graphs 内部相似度特征 Atrain-2 更有效。虽然 white-box gradient-based Baseline-2 在部分设置中接近作者方法，但它需要访问模型结构和参数，现实适用性较弱（来源：Table 4；正文，Section 6.4）。

在 Setting 2，即 dataset transfer setting 中，攻击仍然有效。对于 EDP-GNN target model，Ours-1 的 AUC 约为 0.61 到 0.96，Ours-2 的 AUC 约为 0.66 到 0.90；当 shadow 和 target graphs 来自同一 dataset 时通常最高，但跨 dataset 也能迁移（来源：Figure 6；正文，Section 6.4）。

## 7 Two Possible Defenses

作者提出两种 defense：在 training graphs 上做 pre-processing perturbation，或在 generated graphs 上做 post-processing perturbation。核心思想是不要随机加噪，而是用 saliency map 找出 least important edges / non-edges 并翻转，以降低攻击效果同时尽量保持模型 utility。

### 7.1 Saliency Map-based Importance Measurement

作者将 gradient saliency map 方法用于衡量 graph 中 edges 和 non-edges 的重要性。具体做法是把 graph 输入 GCN 做 node classification，通过 cross-entropy loss 对 adjacency matrix 中每个 entry 求梯度，取梯度绝对值作为 saliency。梯度越大，说明该 edge 或 non-edge 对模型性能越重要；防御优先翻转 saliency 小的 entries（来源：正文，Section 7.1）。

如果图缺少 node features，作者使用 identity matrix；如果缺少 node labels，则使用 one-hot encoded node degrees（来源：正文，Section 7.1）。

### 7.2 Details of the Defenses

Defense-1 是 Noisy training graphs，即 pre-processing。对每个训练图，先计算所有 edges 和 non-edges 的 importance，再按 importance 升序排序，逐个翻转 least important entry，直到达到预算 ⌊r×|E|⌋，其中 r 是 perturbation ratio，|E| 是边数。随后用扰动后的训练图训练目标 GGDM。

Defense-2 是 Noisy generated graphs，即 post-processing。它不改变训练过程，而是在目标 GGDM 输出 generated graphs 后，对每个生成图执行同样的 saliency-based least-important flipping，形成最终返回给攻击者的 perturbed generated graphs（来源：正文，Section 7.2；Algorithm 4）。

### 7.3 Performance of Defense

实验设置 perturbation ratio r={0,0.1,0.3,0.5,0.7,0.9}。模型 utility 通过 generated graphs 在 downstream graph classification task 上的 AUC 衡量。baseline 包括 DP-SGD，ε={0.001,0.01,0.1,1,5,10}，以及 randomly-flipped generated graphs，p={0.1,0.2,0.3,0.4,0.5,0.6}（来源：正文，Section 7.3）。

Defense effectiveness 结果显示，两种 defense 都能显著降低 GRA、MIA、PIA 效果，且 r 越大防御越强。在 EDP-GNN / IMDB-B 上，即使 r=0.1，Defense-2 也能把 MIA-1 的 AUC 降到约 0.6、MIA-2 的 AUC 降到约 0.53（来源：Figure 7；正文，Section 7.3）。

Defense-utility curve 表明，当 GRA、MIA-1、MIA-2 的攻击性能低于 0.6、即攻击基本失效时，作者 defense 的 utility degradation 小于 0.05，并且在相同 utility 水平下提供比 DP-SGD 和 random flipping 更强的防护（来源：Figure 8；正文，Section 7.3）。

## 8 Conclusion

论文总结称，GGDMs 会通过 generated graphs 泄露训练数据的多类信息。作者提出了三种 black-box attacks：GRA 可推断训练图结构，PIA 可从 generated graphs 中提取接近训练集的统计属性，MIA 可判断目标图是否在训练集中。实验在 EDP-GNN、GDSS、Digress 和 6 个真实数据集上证明这些攻击有效。作者进一步提出两种基于 least important edges / non-edges flipping 的防御，并展示其防御效果和 utility trade-off。

作者未来计划研究 GGDMs 对 model inversion 和 substructure inference attacks 的脆弱性，包括 strongly connected components、stars 和 specialized substructures（来源：正文，Section 8）。

## 9 Acknowledgments

作者感谢匿名审稿人的反馈，并声明工作受到 Hong Kong RGC Grants C2003-23Y 和 C1043-24GF 支持。

## 10 Ethical Considerations

作者讨论了 stakeholder impact。GGDM deployers 可能面临合同、声誉和披露义务风险；data owners 可能遭遇 re-identification 和 IP leakage；users 可能在 downstream products 中传播敏感先验。作者声称同步发布防御方法，并建议 API-level safeguards，例如 rate limiting、authentication、anomaly detection、auditing，以及本文的 structure-aware output sanitization（来源：正文，Section 10）。

研究过程中使用 public datasets 和 public models，不涉及 human subjects / PII，并以 aggregated results 报告，避免定位单个可识别图。作者还承诺维护 public repository 并更新 defense recommendations（来源：正文，Section 10）。

## 11 Open Science

作者公开代码以支持 reproducibility，但为降低误用风险，攻击代码与防御一起发布，并保留部分 high-risk components，包括 MIA 中的 AWE module 和 GRA 中的 graph match module。代码地址在论文中给出为 Zenodo DOI，所有数据集均来自 PyTorch Geometric / TUDataset 等公开来源（来源：正文，Section 11）。

## Appendix A Pseudo code of our attacks

Appendix A 给出 GRA、PIA、MIA 的伪代码。Algorithm 1 对应 graph reconstruction attack，Algorithm 2 对应 property inference attack，Algorithm 3 对应 membership inference attack。伪代码补充说明了三类攻击的输入输出、generated graphs 获取、feature construction 和 classifier inference 流程（来源：Appendix A）。

## Appendix B Dataset Description

Appendix B 给出数据集统计。MUTAG 有 188 个 graphs、平均 17.93 nodes、19.79 edges；Ego-small 有 200 个 graphs、平均 6.41 nodes、8.69 edges；ENZYMES 有 600 个 graphs、平均 32.60 nodes、124.3 edges；IMDB-BINARY 有 1,000 个 graphs、平均 19.77 nodes、96.53 edges；IMDB-MULTI 有 1,500 个 graphs、平均 13.00 nodes、65.94 edges；QM9 有 133,855 个 graphs、平均 18.03 nodes、37.30 edges（来源：Table 5）。对于没有 node features 的 IMDB-BINARY 和 IMDB-MULTI，作者使用 one-hot degree features（来源：Appendix B）。

## Appendix C More results on property inference attack

Appendix C 补充 PIA 对 average number of triangles per node 和 graph arboricity 的结果。Table 6 显示，average number of triangles per node 的绝对误差最高为 1.005，低于原始值的 3.92%；average graph arboricity 的绝对误差低于 0.476，低于原始值的 9.05%（来源：Table 6；Appendix C）。在 k=10、IMDB-M 设置下，属性分布推断同样接近真实训练集：density 的 range ratio difference 为 0.0003 到 0.0235，degree 为 0 到 0.0401，triangles 为 0 到 0.0589，arboricity 为 0.0003 到 0.0202（来源：Figure 9；Appendix C）。

## Appendix D Pseudo code of our defense mechanism

Appendix D 给出 graph perturbation 的伪代码。Algorithm 4 说明 Defense-1 和 Defense-2 共用的核心过程：对每个待扰动图计算预算 b=⌊r×|E|⌋，重复执行 GCN forward、loss backpropagation、saliency map construction、least-important adjacency entry flipping，直到达到预算；只扰动 graph structure，不改变 node features 等与结构无关的属性（来源：Algorithm 4）。