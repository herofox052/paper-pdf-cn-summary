## 总体概括

这篇文章的大致领域是隐私保护推荐系统（private recommender system）和 secure multiparty computation（MPC）。

它要解决的问题是：现有推荐系统需要收集用户点击、观看、评分等敏感行为数据；匿名化、federated learning、trusted hardware 和已有 cryptographic recommender 都难以同时提供强隐私和百万级用户/物品规模。

研究动机是把推荐系统训练和服务过程中的用户行为矩阵 `U` 保持为 secret-shared data，使任意一个被攻破的 semi-honest server 也无法看到用户给哪些物品打了什么分，只泄露最终 aggregate recommender model 和每个用户提交的非零评分数量。

作者的核心方法是 Nudge：由三个 non-colluding servers 收集用户 secret-shared ratings，使用新的三方 private matrix factorization protocol 运行 power iteration，学习 item embeddings `B`，再向用户返回 secret-shared personalized recommendations。技术核心是把 power iteration 表达为 matrix-vector programs，用 replicated secret sharing 高效处理 secret-shared matrix-vector products，并用 function secret sharing 优化 truncation 和 normalization。

重要成果包括：在 Netflix 数据集上，Nudge 用三台 192-core 服务器在 LAN 上 50.2 分钟完成 private matrix factorization，server-to-server communication 为 38.9 GB；nDCG@20 为 0.29，与 non-private matrix factorization 相当，略低于 MultVAE 的 0.31；fetching recommendations 只需 298 KB 用户通信和 0.38 s 用户感知延迟（来源：Abstract；Table 6；Figure 5；Table 8）。

## 1. Introduction

论文指出，推荐系统驱动社交媒体、视频流、广告和本地商家推荐，但训练数据包含点击、浏览、评分等敏感行为，已有系统存在数据转售、商业滥用和数据泄露风险。私有内容获取技术如 anonymizing proxies、Tor、PIR 已有进展，但 private recommendation 仍缺少可扩展方案。

Nudge 的目标是在百万级用户或物品上提供 cryptographic privacy。三个独立 servers 收集 secret-shared logs，在 secure three-party computation 中训练 matrix factorization model，并把个性化推荐以 secret shares 返回用户。安全目标是即使 adversary compromise 一个 server 的完整 secret state，也不学习用户与物品交互关系，除非这些信息已经由 aggregate model `B` 或每个用户提交的交互数量泄露（来源：正文，Section 1）。

方法上，Nudge 不采用 prior cryptographic recommenders 常用的 general-purpose gradient descent，而是使用 power iteration 来提取矩阵 top eigenvectors。这样可把计算分解为 secret-shared matrix-vector product 与简单 non-linear functions。作者贡献新的三方 truncation 和 normalization 协议，其中 truncation 在 `λ = b = 128, t = 20` 时相对 state-of-the-art truncation 减少约 6× 通信（来源：正文，Section 1；Section 4.3）。

评估显示，Nudge 在 Netflix 上 50 min / 40 GB 完成训练，推荐质量 nDCG@20 = 0.29，接近 neural recommender MultVAE 的 0.31；在 Criteo 尺寸数据集上 1.5 h / 124 GB，在 Yelp 尺寸数据集上 8 h / 250 GB（来源：正文，Section 1）。

论文也明确限制：Nudge 需要三个 servers，只容忍一个 semi-honest compromise；它只解决从 ratings 到 recommendations 的隐私推荐，不负责私有获取原始内容；最终 recommender model 本身仍可能编码某些用户行为信息，作者用 differential privacy 作为缓解（来源：正文，Section 1）。

## 2. Background: Matrix factorization

本节介绍推荐系统的训练和服务流程。输入是 user-item interaction matrix `U ∈ R^{m×n}`，其中 `m` 是用户数，`n` 是物品数，`U[i,j]` 是用户 `i` 对物品 `j` 的评分，未评分为 0。算法由 embedding dimension `d << min(m,n)` 参数化。

Matrix factorization 输出 user embeddings `A ∈ R^{m×d}` 和 item embeddings `B ∈ R^{d×n}`，使 `U ≈ A · B`，并最小化 Frobenius norm `||U - A·B||_F`。论文使用与 truncated singular value decomposition 接近的版本：先求 row-orthonormal 的 `B`，再计算 `A := U · B^T`。

服务推荐时，系统对用户 `i` 输出估计评分最高且用户尚未见过的物品。若 `B` orthonormal，则推荐分数等价于 `u^(i) · B^T B`。这意味着用户推荐只依赖自己的 rating vector 和学习出的 item embeddings，因此新用户或有新评分的老用户也可用已训练的 `B` 生成推荐（来源：正文，Section 2）。

## 3. System design

Nudge deployment 包含三个 infrastructure providers、许多 users 和 items。服务器可由公司、非营利组织或政府实体共同运行，类似 private telemetry 部署中的 trust splitting。

### 3.1 Goals and threat model

Nudge 的功能目标是：从每个用户接收 rating vector `u^(i) ∈ R^n`，组装为 `U ∈ R^{m×n}`；运行 `ApproxFactor(U)` 得到 `A` 和 `B`；向三个 servers 输出 learned item embeddings `B`，向用户 `i` 输出 recommendation vector `u^(i) · B^T B`。额外泄露是每个用户 rating vector 的 non-zero entries 数量，但不泄露位置和值（来源：正文，Section 3.1）。

安全目标是抵抗一个 honest-but-curious server 与任意 malicious clients collude：除 learned item embeddings `B` 和每个用户评分数量外，不泄露 secret matrix `U`。论文还提到 learned item embeddings `B` 具有 anonymous 性质：同样评分数量的两个用户交换 rating vectors 时，每个 Nudge server 的 view 不变（来源：正文，Section 3.1）。

非目标包括：不抵抗 malicious server 偏离协议，不抵抗两个或更多 servers collude，不隐藏发送时机等 metadata。与 federated learning 不同，Nudge 不向用户或服务器泄露 intermediate model versions，且训练时不需要用户参与多轮交互（来源：正文，Section 3.1）。

### 3.2 Protocol flow

Nudge 协议分三步（来源：Figure 1）。第一步 private data collection：用户把 rating vector 以 succinct secret sharing 形式发送给三个 servers，服务器可做 well-formedness checks。第二步 private matrix factorization：servers 持有 secret-shared `U` 后运行三方协议，得到 secret-shared user embeddings `A` 和 cleartext item embeddings `B`。第三步 privately fetching recommendations：servers 计算用户推荐分数 `a^(i) · B` 的 secret shares 并发给用户，由用户重构 plaintext scores。整体安全性依赖 Section 5 的三方 matrix factorization protocol，即 Theorem 5.1。

## 4. Secure computation primitives

本节定义 Nudge 使用的三方 honest-majority、honest-but-curious MPC setting。每对 parties 共享 PRF keys，使用 `3PC with PRF` 模型。底层表示是 2-out-of-3 replicated secret sharing：每个 party 持有两个 additive shares，任意单个 party 的 share 隐藏 secret。

### 4.1 Matrix-vector programs

作者定义 matrix-vector program：输入 vector `v` 和一组 matrices `M_1,...,M_l`，计算形式为交替的 matrix-vector multiplication 与 vector function `f_j`。该抽象用于表达 approximate matrix decomposition，也可能适用于 secret-shared neural network、private Markov chain steady state 和 belief propagation（来源：Figure 2；正文，Section 4.1）。

### 4.2 Synthesizing prior work: Three-party computation of matrix-vector programs

Theorem 4.2 说明，如果 non-linear functions `f_j` 有 constant-round 3PC protocol，则 matrix-vector program 可在 3PC with PRF 中安全计算。关键效率点是 replicated sharing 允许三方 non-interactively 计算 secret-shared matrix-vector products；server communication 只随最大 intermediate vector size 增长，而不随 input matrices size 增长。当矩阵足够大时，每个 party 的工作量约为 cleartext matrix-vector products 的 3×（来源：正文，Section 4.2）。

Table 3 汇总 Nudge 需要的 constant-round 3PC functions，包括 zero-test、integer compare、truncation 和 approximate L2 normalization。新的协议是 Section 4.3 的 truncation 与 normalization（来源：Table 3）。

### 4.3 3PC protocols for non-linear functions

由于 MPC 在 ring `Z_{2^b}` 上计算，而推荐算法在 real numbers 上计算，Nudge 使用 fixed-point arithmetic：以 `t < b` 个 fractional bits 表示实数。乘法后必须 truncation，power iteration 中还必须 normalization 防止 overflow/underflow。

Truncation 协议执行 deterministic arithmetic right shift `Trunc_t(v)`，带 sign extension、无泄露，并假设 one bit of slack。通信为 `2dt(λ+4)+10db` bits、3 rounds、`O(db log t)` operations；在 Nudge 参数 `λ = b = 128, t = 20` 下，相比 prior state-of-the-art truncation 约有 `b/t = 6×` 通信改进（来源：Lemma 4.3；正文，Section 4.3）。

Approximate normalization 协议先用 function secret sharing 找到 `||v||^2` 的 most significant non-zero bit，以获得 `1/||v||` 的初始近似，再用 Newton-Raphson iteration 细化。协议为 `O(1)` rounds，通信 `O(dbλ + λb^2 + b^3)`，计算 `O(db + b^2)`（来源：Lemma 4.4；Table 3）。

## 5. Private matrix factorization

本节把 Section 4 的 3PC framework 应用于 private matrix factorization。Theorem 5.1 表明，三方持有 secret-shared `U ∈ R^{m×n}` 时，可安全运行 power iteration，输出 secret-shared `A ∈ R^{m×d}` 和 cleartext `B ∈ R^{d×n}`；复杂度为 `O(dℓ)` rounds，通信随 `λdℓb(m+n)` 等项增长，计算主项为 `O(dℓmn)`（来源：Theorem 5.1）。

### 5.1 Background: power iteration

Nudge 使用 classic power iteration，也称 power method，用于求 `U^T U` 最大 eigenvalues 对应的 top-`d` eigenvectors。算法逐个提取 eigenvectors：随机初始化 `v`，反复计算 `v := U^T(Uv)`，然后 orthogonalize 与 normalize；每得到一个 eigenvector，就作为 `B` 的一行。最后计算 `A := U · B^T`（来源：Figure 4）。

选择 power iteration 的原因是超参数少、数值相对稳定、对噪声鲁棒、可扩展到 differential privacy，并有收敛保证：若 `γ` 是最大和次大 eigenvalues 的 ratio，则达到 `ε` L2-distance 的迭代数为 `O(log(n/ε)/γ)`（来源：正文，Section 5.1）。

### 5.2 Power iteration as a matrix-vector program

作者把 power iteration inner loop 写成 matrix-vector program：交替执行 secret-shared `U` 和 `U^T` 的 matrix-vector products，以及 `truncate_t(v)`、`orthogonalize_B(v)`、`normalize(v)`。每次计算出 `B` 的一行后，servers 公开学习这一行；这不增加额外泄露，因为 `B` 本来就是最终 learned model。

实现上，real numbers 通过 fixed-point 嵌入 `Z_{2^b}`；truncation 采用 lazy truncation，把 “truncate-then-add” 替换为 “add-then-truncate”，并在两次乘法后 truncate `2t` bits，因此只需 truncating vectors 而不需要 truncating matrices。`orthogonalize_B` 因为 `B` 已 cleartext，是 share-linear operation，可本地计算、无需通信（来源：正文，Section 5.2）。

## 6. Implementation

Nudge prototype 包含 7,296 行 Go code，用 C 实现 matrix-multiplication core，另有 2,736 行实现 function-secret-sharing tools。系统使用 AES 作为 cryptographic PRF，并开源实现（来源：正文，Section 6）。

数据收集使用 distributed point functions 生成 replicated shares；这会向 servers 泄露每个用户 rated items 数量。服务器实现简单 well-formedness check，保证 secret-shared ratings 属于 `{0,1}`；该检查一次性处理所有 submissions，仅交换 `O(λ)` bits，如果失败再 binary search 定位 malformed submissions（来源：正文，Section 6）。

具体参数为 ring bit length `b = 128`，fractional bits `t = 20`，PRF seed length `λ = 128`。Normalization 时精度提高到 40 fractional bits，并执行 5 次 Newton-Raphson approximation。embedding dimension `d` 在评估中取 8-50；默认 power iteration 次数 `ℓ = 10`，验证集上 `ℓ ∈ [5,100]` 表现相近（来源：正文，Section 6）。

## 7. Evaluation

评估回答四个问题：推荐质量、private matrix factorization 成本、在更大数据集上的扩展性，以及端到端 private recommendation serving 性能。

实验环境中，大规模 Nudge servers 运行在 AWS r7a.48xlarge，每台 192 cores、1,536 GB RAM、每小时 $14.6064；Netflix secret-shared matrix 超过 200 GB，Yelp 超过 1.3 TB。LAN 模拟为 50 GBps、0.25 ms RTT，WAN 为 5 GBps、10 ms RTT；用户链路模拟为 100 Mbps、50 ms RTT（来源：正文，Section 7）。

数据集主要是 Netflix prize data，预处理保留至少 rated 5 items 的用户，并把 1-5 ratings 二值化：4 分及以上映射为 1，否则为 0。还使用 MovieLens 评估 prior work 对比，并用 Criteo、Yelp、Steam、Pinterest、Microsoft-News 的矩阵尺寸评估扩展性（来源：正文，Section 7）。

### 7.1 Nudge’s recommendation quality

质量评估在 Netflix 上进行，baseline 包括 textbook approaches `TopPopular`、`ItemKNN`、`GraphWalk`，matrix-factorization methods `ALS`、`SVD`，以及 neural-network-based `MultVAE`。实验把 10,000 users 作为 validation、10,000 users 作为 test；对这些用户 80% ratings 用于 training，20% 作为 ground truth；指标为 Recall@k 和 nDCG@k，`k ∈ {20,50,100}`（来源：正文，Section 7.1）。

结果显示，Nudge 推荐质量与 cleartext matrix factorization baselines 相当，并在 nDCG@20 上距 MultVAE 约 12%。具体地，textbook algorithms 的 nDCG@20 为 0.11-0.26，matrix-factorization algorithms 为 0.24-0.29，MultVAE 为 0.31，Nudge 为 0.29；Nudge Recall@20 为 0.23，即平均 23% held-out ground-truth items 出现在 top-20 recommendations 中（来源：Figure 5；正文，Section 7.1）。10-fold cross-validation 中，Nudge 在 `k ∈ {20,50,100}` 的 nDCG 和 recall 与 Figure 5 保持一致（来源：正文，Section 7.1）。

### 7.2 Nudge’s private matrix factorization

Nudge 的 private matrix factorization 对固定 `d`，compute 规模为 `O(mn)`，communication 为 `O(m+n)`。在完整 Netflix 数据集上，包含 463,435 users、17,769 movies、56M ratings，Nudge 使用 `d = 50`、75,750 rounds、576 total cores，在 LAN 上 50.2 min、WAN 上 1h 13 min，server-to-server communication 为 38.9 GB（来源：Table 6）。

与 prior private recommender systems 相比，Nudge 通信和计算显著更低。Subset MovieLens100K 上，Nikolaenko et al. 需要 29 hr 和 1,330 GB，Nudge 需要 2.8 sec LAN / 34.1 sec WAN 和 0.1 GB。MovieLens1M 上，GraphSC 估计 11 days 和 78,125 GB，Nudge 需要 32.8 sec LAN / 1.8 min WAN 和 1.4 GB。MovieLens100K 上，PIRSONA 需要 11.7 min WAN 和 4.6 GB，Nudge 需要 51.8 sec WAN 和 0.5 GB，并少一个 non-colluding party（来源：Table 6）。

与 MP-SPDZ 的三方 arithmetic computation baseline 相比，MovieLens1M 上通信接近，但 MP-SPDZ 需要约三个数量级更多 interaction rounds，导致 LAN 慢 95×、WAN 慢 1040×。与无隐私 SVD 相比，Dacrema et al. 在 Netflix 上约 50.53 s、AWS 成本约 $0.05，而 Nudge 约 50 min、AWS 成本 $37（来源：正文，Section 7.2）。

### 7.3 Scaling Nudge to larger data sets

扩展性实验显示 Nudge 可 private factor matrices with millions of users or items。Figure 7 中每次生成 `d = 50` embeddings、75,750 rounds、三台 192-core machines；最大测试到 secret sharing 后 1 TB，即 `mn ≤ 3.4×10^10`（来源：Figure 7）。

按公开推荐数据集尺寸，Nudge 在 LAN 上：Criteo ads dataset `m = 6.1M, n = 700` 用 1.5 h / 125 GB；Yelp `m = 279K, n = 148K` 用 8 h / 248 GB；Steam `m = 2.5M, n = 15K` 用 4.7 hr / 78 GB；Pinterest `m = 55K, n = 10K` 用 under 10 mins / 20 GB；Microsoft-News `m = 50K, n = 160K` 用 3 hr / 263 GB（来源：正文，Section 7.3；Figure 7）。

### 7.4 Nudge’s end-to-end performance

端到端 serving 成本包括 logging rating、well-formedness check 和 fetching recommendations。Logging a rating 使用 distributed point functions，用户通信为 694 bytes，server work 为 0.03 s，server throughput 超过 270 queries/s。检查 rating matrix well-formed 只需 server-to-server 64 bytes 和 7.7 min server work。Fetching recommendations 用户通信为 298 KB，用户感知延迟 0.38 s，server work 为 0.04 s，server throughput 超过 110 queries/s（来源：Table 8）。

## 8. Extension: Scaling up Nudge with dimensionality reduction

Nudge 的 compute 主项 `dmn` 在极大规模数据集上会成为瓶颈，因为 servers 只看到 secret shares，不能像 cleartext matrix factorization 那样利用 `U` 的 sparsity。作者提出使用 dimensionality reduction via random projection：采样 sketch matrix `S ∈ R^{n×s}`，先计算 `Û := U · S`，再 factor `Û`。

根据 Papadimitriou et al. 的结果，对 `0 < ε < 0.5`，当 `s = Ω(log n / ε^2)` 时，先 sketch 再 factor 可给出原始 `U` 的 `(1+ε)` Frobenius norm approximation。该过程是 data-oblivious linear computation，适合 MPC，并且右乘 `S` 对所有用户对称，不破坏 Nudge 的 anonymity property（来源：正文，Section 8）。

采用该技术后，compute 可从 `O(dmn)` 改为 `O(mn + dm log n/ε^2)`，更激进 sparse sketching 可到 `O(m√n + dm log n/ε^2)`。例如 Common Crawl 有 364M web pages，standard parameters 可把 `n = 364M` 降到 `s ≤ 17,000`；此时 bottleneck 变为对原始矩阵做两次 pass，而不是在约 20,000× smaller matrix `Û` 上运行 private power iteration（来源：正文，Section 8）。

## 9. Extension: Enhancing Nudge’s privacy protections

为缓解 learned item embeddings `B` 本身泄露单个用户 rating vector 的风险，作者说明可加入 differential privacy。根据 Dwork et al.，对 `U^T U` 每个 entry 加 gaussian noise 即可实现 differential privacy。Nudge 中做法是：先按每个用户提交的 ratings 数量 normalize `U` 的每一行；再由每对 servers 用 PRFs 本地采样 i.i.d. gaussian matrix 并 secret-share，得到 noise matrix `E`，在每次 power iteration 计算 `U^T(Uv)` 时加入 `Ev`，无需额外通信（来源：正文，Section 9）。

在 Netflix 上，加入该扩展以提供 `(ε,δ)-differential privacy`，其中 `ε = 1`、`δ = 2^{-40}`，nDCG@20 降为 0.24，相比非 DP Nudge 的 0.29 有一定但不灾难性的质量损失（来源：正文，Section 9；Figure 5）。

作者还提出 aggregate data recommendations：先按 zip code 等类别聚合用户，再生成 “users in area X often click on Y” 形式的推荐。这可减少矩阵用户维度 `m`，但 servers 必须知道聚合映射，因此不适合基于高度敏感属性聚合（来源：正文，Section 9）。

## 10. Discussion: Nudge applications

Nudge 可用于 collaborative recommendations：多个服务共同训练推荐模型而不共享明文用户数据，例如 Netflix/Hulu/Disney+ 联合视频推荐，LinkedIn/Facebook 联合好友推荐，Amazon/Instagram 联合购买与观看历史推荐。此类场景天然存在多个 non-colluding parties，可分别运行 Nudge servers。

Nudge 也可扩展到推荐以外的任务，因为其核心是对 secret-shared matrix 做 low-rank approximation。潜在应用包括 principal component analysis、learning low-dimensional embeddings、autoencoders、PageRank、spectral clustering、matrix denoising 和 data compression。论文的核心意义之一是证明这些依赖 top eigenvectors 或 low-rank approximation 的数据挖掘任务可以在大规模 secret-shared matrices 上运行（来源：正文，Section 10）。

## 11. Related Work

相关工作分为几类。第一类是 trusted execution environments，但会受到底层硬件攻击影响。第二类是 federated learning，它避免上传原始数据，但可能泄露用户 ratings 或 intermediate model parameters；结合 secure aggregation 可缓解服务器侧泄露，但需要用户参与多轮训练并向用户/服务器暴露 intermediate model versions。第三类是 cryptographic recommenders，依赖两个或更多 non-colluding parties；Nudge 在 cost 和 scale 上优于这些系统（来源：正文，Section 11；Section 7.2）。

Nudge 也与 privacy-preserving PCA 和 MPC for ML inference/training 相关。与部分 private PCA 工作不同，Nudge 面对的是来自潜在百万用户的数据矩阵，而不是少数机构横向分片的数据；相对最 performant private PCA system，Nudge 可处理大两个数量级的矩阵。与通用 MPC training 不同，Nudge 不使用 general-purpose gradient descent，而是利用 numerical linear algebra 中的 power iteration，并贡献新的三方 truncation 和 normalization protocols（来源：正文，Section 11）。

## 12. Conclusion

论文总结 Nudge 是一个通过三服务器 trust splitting 提供强隐私的 recommender system。它表明 matrix factorization 特别适合 three-party computation，并给出高效、可扩展的设计和实现。

作者留下三个开放问题：提供 malicious security；扩展到更多 parties 并容忍多个 compromised parties；在不降低性能的情况下，只用两个 non-colluding parties 服务 private recommendations（来源：正文，Section 12）。

## Ethical Considerations

作者认为，相比部署中的 cleartext recommender，Nudge 对用户提供更强隐私，因为服务方无法看到明文 ratings；但潜在风险是最终 matrix-factorization model 仍会泄露一些用户行为信息，Section 9 的 differential privacy 是缓解手段。对部署方而言，Nudge 推荐质量略低于 neural-network-based approach，训练成本高于 cleartext，并要求三个 non-colluding servers，但也降低了持有明文用户数据的责任风险（来源：Ethical Considerations；Figure 5）。

## Open Science

论文开源完整 Nudge system code，并在 released Netflix prize 和 MovieLens 数据集上评估。扩展性实验还使用 Criteo、Yelp、Pinterest、Steam、Microsoft-News 等公开推荐数据集的矩阵尺寸来报告性能（来源：Open Science）。