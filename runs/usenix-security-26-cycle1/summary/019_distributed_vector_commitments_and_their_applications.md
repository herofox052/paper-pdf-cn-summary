## 总体概括

这篇文章的大致领域是 cryptographic vector commitment (VC) 及其在 distributed systems 中的可验证数据承诺与 proof generation。它要解决的问题是：现有 VC schemes 默认单机持有完整 vector，无法在多个机器各自只持有 subvector 的情况下分布式生成 commitment 和 position proofs，也难以利用多机并行加速 all proofs generation。

研究动机来自两类场景：一是真实数据库、银行系统、stateless blockchain sharding 等系统中数据天然分布在多台机器上；二是超大 vector 的 proof generation 成本很高，例如 vector length 达到 \(2^{30}\) 时，单机 aSVC 生成所有 position proofs 约需 50 天（来源：正文，Section 1）。

作者提出新的概念 Distributed Vector Commitment (DVC)，并构造第一个 DVC scheme：HLE-DVC。核心方法是 Hybrid Lagrange Extension (HLE)：先用 Low Degree Extension (LDE) 将每个 subvector 扩展为 univariate polynomial，再用 Multilinear Extension (MLE)-like identity function 将这些 sub-polynomials 聚合成一个 multivariate HLE polynomial。随后作者设计 HLE decomposition 和 HLE-Aux trees，使每台机器只需 \(O(\log M)\) communication 即可生成其 subvector 上所有 position proofs（来源：Figure 1, Figure 2, Figure 5）。

重要成果包括：HLE-DVC 的 single proof size 为 \(O(\log M)\)，per-machine communication 为 \(O(\log M)\)，每台机器生成全部本地 proofs 的时间为 \(O(\frac{N}{M}\log N)\)，并支持 batch proving、proof aggregation、efficient updates 和 additive homomorphism（来源：Table 1, Table 2, Table 3）。实验中，在 \(M=256, N=2^{30}\) 时，生成所有 proofs 需要 17,515 秒，相比单机 Hyperproofs 快 142×，per-machine communication 为 0.768 KB（来源：Table 5, Table 6）。

## 1. Introduction

论文首先回顾 VC：prover 对 vector \(v\) 生成 commitment，之后可用短 proof 证明某个位置 \(v_i\) 的值。传统 VC 已用于 stateless blockchain、verifiable elementary databases (VEDB)、electronic auditing 等场景，但它们依赖单机持有完整 vector。

作者指出传统 VC 不能处理两类需求。第一是 distributed architecture：数据库可能因法律、隐私或规模限制分布在多台机器上，没有任何单机持有完整 vector，因此传统 VC 不能直接生成全局 commitment 或 position proofs。第二是 parallel acceleration：proof generation 代价很高，现有 VC workload 难以自然分配到多机上并行执行。

作者定义 DVC：输入 vector \(v\) 被拆成 \(M\) 个 subvectors，每台机器 \(P_k\) 持有 \(v_k\)，目标是在分布式条件下共同生成 commitment 和各自位置的 proofs。直觉上的困难是 proof 和 commitment 都依赖完整 vector，但每台机器只有局部数据；如果简单通信，可能产生至少 \(O(N)\) per-machine communication。

作者讨论三类 strawman：基于 Distributed Polynomial Commitment Schemes (DPCS)、基于 additive homomorphic VC、基于 Merkle tree。它们分别存在 communication 高、computation 高、或不支持 aggregation/homomorphism 等问题。Table 1 对比显示，HLE-DVC 在 proof size、ProveAll、UpdAll、homomorphism 和 communication size 上取得更均衡的复杂度：Commit time \(O(N/M)\)，single proof \(O(\log M)\)，ProveAll \(O(\frac{N}{M}\log N)\)，UpdAll \(O(N/M+\log M)\)，communication \(O(\log M)\)（来源：Table 1）。

### 1.1 Contributions

论文的贡献有三点。第一，提出 Distributed Vector Commitment (DVC) 概念，明确 VC 在 distributed setting 和 scalability 上的限制。第二，提出 HLE-DVC：用 HLE 结合 LDE 和 MLE，用 decomposition 方法降低 proof size 和 communication，并支持 batch proving、updates、aggregation；该 decomposition 还可将 MLE-based VC schemes 转换为 DVC schemes。第三，给出 DVC security definition、证明 HLE-DVC 的安全性，并开源实现与实验评估。

实验贡献中，作者报告在 256 machines 上为长度 \(2^{30}\) 的 vector 生成所有 proofs 需要 17,515 秒，较 HLE-DVC 单机版本获得 256× parallel speedup，较 Hyperproofs 快 142×，per-machine communication 为 0.768 KB（来源：正文，Section 1.1；Table 5, Table 6）。

### 1.2 Technical overview

技术概览分四步。第一，Hybrid Lagrange Extension (HLE)：每个 machine \(P_k\) 将自己的 subvector \(v_k\) 用 LDE 扩展为 \(f_k(x)\)，再构造 \(F_k(s,x)=eq(s,\langle k\rangle)f_k(x)\)，最后求和得到 \(F(s,x)\)。该 polynomial 满足 \(F(\langle d\rangle,\omega_n^i)=v_{d,i}\)（来源：Figure 1, Figure 2）。

第二，HLE decomposition：证明某个 \(v_{d,i}=v^*\) 等价于给出 \(\rho+1\) 个 witness polynomials，使 HLE polynomial 满足一个 remainder-style equation。关键优化是，同一 subvector \(v_d\) 中所有位置的 proofs 共享前 \(\rho=\log M\) 个 polynomials，因此 \(n\) 个 proofs 只涉及 \(n+\rho\) 个不同 polynomials，而不是 \((\rho+1)n\) 个。

第三，distributed proof generation：每台机器生成 auxdata，master node 使用 HLE-Aux trees 生成 partial proofs，再将 partial proof 发给对应机器；之后每台机器只需本地计算 subvector position proofs。HLE-Aux trees 将生成所有 partial proofs 的 master computation 降为 \(O(M\log M)\)，per-machine communication 为 \(O(\log M)\)（来源：Figure 5）。

第四，HLE-DVC 将上述 polynomial proofs 替换成 PST polynomial commitment 中的 commitments，从而得到 sublinear proof size。commitment 是各机器 sub-commitment 的和：\(C_v=\sum_k C_{v_k}\)。

### 1.3 Applications of HLE-DVC

HLE-DVC 的应用包括两类。第一是 parallel accelerating：在单中心但计算量很大的场景中，可将 vector 拆分到 \(M\) 台机器并行生成 proofs，将 \(O(N\log N)\) 降到 \(O(\frac{N}{M}\log N)\)。作者以 proof of reserve (PoR) 为例说明其适用性。

第二是 distributed VC applications：HLE-DVC 可将传统 VC 应用扩展到 distributed setting。代表例子是 distributed verifiable elementary database (DVEDB)，多台服务器分别持有数据库分片，但仍能共同生成 database commitment、query proof 和 update 后的 proofs。作者还指出 stateless blockchain extension 等也可受益。

作者强调实用 DVC 还应支持 batch processing 和 efficient updates。HLE-DVC 通过 additive homomorphism 支持跨 commitments 的 batch verification，并在单元素更新后以 sublinear cost 更新 commitment 和 proofs。

## 2. Related works

### 2.1 Vector commitment schemes

作者回顾了 VC scheme 的发展，重点比较 aSVC、Hyperproofs、BalanceProofs 和 Merkle-based VC。aSVC 基于 LDE 和 KZG PCS，proof size 与 verification time 为 \(O(1)\)，生成所有 proofs 为 \(O(N\log N)\)，但更新所有 proofs 需要 \(O(N)\)。Hyperproofs 基于 MLE 和 PST PCS，生成所有 proofs 为 \(O(N\log N)\)，更新为 \(O(\log N)\)，但 proof size 和 verification time 为 \(O(\log N)\)。Merkle-based VC 可 \(O(N)\) 生成所有 proofs、\(O(\log N)\) 更新，但不支持 batch proving、proof aggregation 和 homomorphism。

### 2.2 Promising DVC schemes

作者指出此前没有真正的 DVC scheme，但可利用本文 Section 4 的 decomposition 方法，将一些 MLE-based VC 转换为 DVC。Hyperproofs-DVC 可达到 \(O(\log M)\) communication 和 \(O(\frac{N}{M}\log N)\) ProveAll，但 proof size 是 \(O(\log N)\)，aggregation 需要 Inner Product Arguments (IPA)，代价较高。基于 Campanelli et al. 的 DVC 也可构造，但需要 low-degree test 和 subvector commitment，verification 涉及更多 equations，因此实际 proof size、verification cost 和 aggregation performance 不如 HLE-DVC（来源：Table 1）。

## 3. Preliminaries

该节定义符号和基本工具。论文设 vector length 为 \(N\)，machine 数为 \(M\)，每个 subvector 长度 \(n=N/M\)，\(\rho=\log M\)。\(P_k\) 表示第 \(k\) 台机器，\(\langle k\rangle\) 表示 \(k\) 的 \(\rho\)-bit binary representation。

基础工具包括：univariate polynomial remainder lemma、binary prefix tree、bilinear pairing、PST polynomial commitment scheme (PCS)、Inner Product Arguments (IPA)、Low Degree Extension (LDE)、identity function \(eq\)、Multilinear Extension (MLE)。Binary prefix tree 用于定义 d-partition 和 HLE-Aux trees（来源：Figure 3）。

## 4. Core techniques

该节给出 HLE-DVC 的核心技术，但此处的 proof 仍直接由 polynomials 构成；正式方案在 Section 5 中将 polynomials 替换为 PST commitments。

### 4.1 Hybrid Lagrange Extension

HLE 将 LDE 和 MLE 结合。每台机器 \(P_k\) 对自己的 \(v_k\) 做 LDE，得到 \(f_k(x)\)，满足 \(f_k(\omega_n^i)=v_{k,i}\)。然后定义 HLE sub-polynomial：
\(F_k(s,x)=eq(s,\langle k\rangle)f_k(x)\)。

全局 HLE polynomial 为：
\(F(s,x)=\sum_{k=0}^{M-1}F_k(s,x)\)。

它的关键性质是：对任意 \(d,i\)，\(F(\langle d\rangle,\omega_n^i)=v_{d,i}\)。这使得证明 vector 中某个元素的值，转化为证明 HLE polynomial 在特定点的 evaluation（来源：Figure 1, Figure 2）。

### 4.2 HLE decomposition

作者提出 HLE polynomial remainder lemma：若 \(F(\langle d\rangle,\omega_n^i)=v^*\)，则存在 \(\rho+1\) 个 witness polynomials，使 \(F(s,x)\) 可分解为关于 \((s_c-\langle d\rangle_c)\)、\((x-\omega_n^i)\) 和 \(v^*eq(s,\langle d\rangle)\) 的等式。

随后定义 d-partition：对固定 \(d\)，将 \([0,M)\) 分成 \(\{d\}\) 和 \([Q_{d,c}]_{c\in[0,\rho)}\)。该 partition 可用 binary prefix tree 理解：每个 \(Q_{d,c}\) 是路径上对应 sibling subtree 的 leaves（来源：Figure 4）。

HLE decomposition lemma 说明：对于同一个 subvector \(v_d\)，所有 \(n\) 个 position proofs 共享同一组 partial proof \([q_{d,c}]_{c\in[0,\rho)}\)，只需为每个位置额外计算一个 \(q_{d,\rho,i}\)。因此 proofs 的 distinct polynomial 数量从 \((\rho+1)n\) 降到 \(\rho+n\)。

### 4.3 Generating position proofs distributedly

分布式生成 proofs 被拆成三步：生成 auxdata、生成 partial proofs、生成所有 position proofs。

#### 4.3.1 Generating auxdata

每台机器 \(P_k\) 基于自己的 HLE sub-polynomial \(F_k(s,x)\) 计算 \(\rho\) 个 auxdata polynomials \(\eta_{k,c}\)，并公开输出。该步骤每台机器计算 \(O(\log M)\) 个 polynomials，communication 也是 \(O(\log M)\) 个 polynomials（来源：正文，Section 4.3.1）。

#### 4.3.2 Generating partial proofs

若单独为某台 \(P_d\) 生成 partial proof，需对对应 \(Q_{d,c}\) 中的 auxdata 求和，成本 \(O(M)\)。作者进一步提出 HLE-Aux trees：为每个 \(c\) 建一棵 binary prefix tree，leaf 存 \(\eta_{k,c}\)，internal node 存两个 child 之和。这样 master node 可在 \(O(M\log M)\) 时间生成所有 machines 的 partial proofs，每台机器接收 \(O(\log M)\) 大小的 partial proof（来源：Figure 5）。

有了 partial proof 后，\(P_d\) 对本地 subvector 中每个元素独立生成 position proof；该过程不再需要通信，并可用 FFT-like 方法加速。

## 5. HLE-DVC, a distributed vector commitment scheme

### 5.1 Definitions of the general DVC schemes and HLE-DVC

作者形式化定义 DVC scheme，包含 Setup、DistCommit、Prove、Verify、BatchProve、BatchVerify、UpdComProof、AggProve、AggVerify 等算法。HLE-DVC 进一步加入 GenAux、GenPartialProof、GenAllPartialProof、ProveAll 等算法，以表达分布式 proof generation 流程。

DistCommit 中，每台机器用 PST PCS 生成自己的 sub-commitment \(C_{v_k}=PST(F_k(s,x))\)，master node 求和得到全局 commitment \(C_v\)。Prove 中，position proof 由 partial proof \(\psi_d\) 与本地 position component \(\pi_{d,\rho,i}\) 组成；Verify 通过 pairing equation 检查该 proof 是否匹配 commitment 和 claimed value。

### 5.2 Security definition

DVC 的安全性包括 computational binding、correctness 和 soundness。computational binding 要求 adversary 不能为同一个 commitment 找到两个不同 vectors。correctness 要求正确生成的 proof 一定通过 verification。soundness 分为 individual soundness 和 batch soundness：adversary 不能对同一位置或同一 batch 中重叠位置给出相互矛盾且都能通过验证的 proofs。

### 5.3 Construction of distributed vector commitment scheme

HLE-DVC 的 Setup 基于 PST.Setup 生成 proving keys、verification keys、update keys 和 batch verification key。每台机器只需存储自己的 proving key 和 update key，大小为 \(O(N/M\log M)\)；验证与第 \(k\) 个 subvector 相关的 proof 时，只需对应 verification key。

DistCommit 中，每台机器先把 \(v_k\) 扩展为 \(f_k(x)\)，再构造 \(F_k(s,x)\)，计算 PST commitment 并发送 sub-commitment。GenAux 将 auxdata 从 polynomials 替换为 PST commitments。GenAllPartialProof 使用 HLE-Aux trees 在 commitment 层面生成 all partial proofs。ProveAll 中，每台机器可用 Feist-Khovratovich 技术在 \(O(n\log n)\) 时间内生成本地所有 \(\pi_{d,\rho,i}\)（来源：正文，Section 5.3）。

BatchProve 支持同一 subvector 内的 batch proof：对 index set \(I\) 构造 \(A_I(x)\)，将 claimed values 插值成 \(r(x)\)，再提交 quotient polynomial。BatchVerify 检查对应 pairing equation。

### 5.4 Update the commitment and all proofs

当 \(P_u\) 将某个元素 \(v_{u,j}\) 更新为 \(v_{u,j}+\delta\) 时，commitment、auxdata、partial proofs 和 position proofs 都需更新。正文将具体构造放入 Appendix F。复杂度分析给出 UpdComProof 时间为 \(O(N/M+\log M)\)，per-machine communication 为常数级（来源：Table 2, Table 3）。

### 5.5 Aggregate proofs

作者支持两类 aggregation。single-subvector aggregation 中，所有 indices 来自同一 subvector，可用 partial fraction decomposition 聚合，proof size 为 \(O(\log M)\)。cross-subvectors aggregation 中，先在每个 subvector 内聚合，再用 IPA-based method 将多个 batch proofs 聚合为一个 proof，proof size 为 \(O(\log(|I|\log M))\)（来源：Table 1, Table 3）。

### 5.6 Security analysis

Theorem 5.1 说明 HLE-DVC 满足 Section 5.2 的安全定义。其 binding 依赖 PST PCS binding；individual proof、batch proof 和 aggregation proof 的 correctness 与 soundness 依赖 PST PCS 的 computational binding 和 knowledge soundness、q-SDH、q-BSDH，以及 IPA scheme 的安全性（来源：正文，Section 5.6）。

### 5.7 Complexity analysis

Table 2 汇总算法时间复杂度：Setup 为 \(O(N)\)，DistCommit 为 \(O(N/M+M)\)，GenAux 为 \(O(N/M\log M)\)，GenAllPartialProof 为 \(O(M\log M)\)，ProveAll 为 \(O(N/M\log N)\)，Verify 为 \(O(\log M)\)，BatchProve 为 \(O(N/M+|I|\log^2|I|)\)，UpdComProof 为 \(O(N/M+\log M)\)（来源：Table 2）。

Table 3 汇总存储与通信：proving key 和 update key 大小为 \(O(N/M\log M)\)，verification key、auxdata、partial proof 和 single proof 大小为 \(O(\log M)\)，所有 proofs 总大小为 \(O(M+N)\)。通信涉及 DistCommit、GenAux、GenAllPartialProof 和 UpdComProof，其中 GenAux 与 GenAllPartialProof per-machine 为 \(O(\log M)\)，DistCommit 与 UpdComProof 为常数级（来源：Table 3）。

## 6. Experiments

实验使用 Go 语言 mcl library，在 Tencent cloud server 上运行，配置为 16-core CPU、64 GB memory、5 Mbps bandwidth。pairing group 使用 BLS12-381；\(G_1/G_2/G_T\) 元素分别存储为 48/96/576 bytes，field element 为 32 bytes。实现采用 non-hiding PST PCS，因此 HLE-DVC 实例也是 non-hiding（来源：正文，Section 6）。

Storage overhead 方面，当 \(M=256,N=2^{30}\) 时，每台机器 proving key 为 1,811.9 MB，verification key 为 816 bytes，single proof 和 batch proof 都是 432 bytes，所有 single proofs 总大小为 51.5 GB，cross-aggregation proof 为 47.5 KB；auxdata 与 partial proof 各为 384 bytes（来源：Table 4）。

Time overhead 方面，在 \(M=256,N=2^{30},|I|=1024\) 设置下，Setup 为 665,911 秒，DistCommit 为 364 秒，ProveAll 为 17,515 秒，Verify 为 0.005 秒，UpdComProof 为 648 秒，BatchProve 为 324 秒，BatchVerify 为 0.006 秒，single aggregation proving 为 0.123 秒，cross aggregation proving 为 9.49 秒，cross aggregation verification 为 0.044 秒（来源：Table 5）。

Comparison 方面，HLE-DVC 与 Hyperproofs、Hyperproofs-DVC、KZG-DPCS-DVC 对比。HLE-DVC 在 \(M=256,N=2^{30}\) 时 proof size 为 432 bytes，而 Hyperproofs-DVC 和 Hyperproofs 为 1,440 bytes；ProveAll 为 17,515 秒，而 Hyperproofs 为 2,493,084 秒，因此实现 142× speedup；per-machine communication 为 0.768 KB，而 KZG-DPCS-DVC 为 \(5.15\times10^7\) KB（来源：Table 6）。

## Ethical Considerations

作者说明该工作主要是 theoretical cryptographic foundations，不使用 real-world datasets，不涉及 human participants 或 private entities，因此没有直接的数据伦理风险。作者也承认 cryptographic primitives 具有 dual-use 可能性，DVC 可被整合进处理敏感数据的系统中，因此实际部署仍需 system-level governance、auditing 和 responsible design。

## Open Science

作者开源 HLE-DVC 实现，并提供 GitHub 与 Zenodo 链接。论文不使用数据集，committed vector 中的值是 randomly generated（来源：正文，Open Science）。

## Appendix A. Application: distributed verifiable elementary databases (DVEDB)

Appendix A 给出 DVEDB 构造。传统 VEDB 假设单个 server 持有完整 database vector，而 DVEDB 中多个 servers 分别持有 subdatabase \(DB_k\)，每个 server \(P_k\) 负责至多 \(n=N/M\) 个 clients。DVEDB 包含 Setup、Commit、QueryProve、Verify、Update：Commit 调用 DVC.DistCommit，QueryProve 由对应机器返回 queried value 和 position proof，Verify 调用 DVC.Verify，Update 调用 DVC.UpdComProof。

## Appendix F. Update the commitment and all proofs

Appendix F 展开 UpdComProof。更新分三阶段：第一，更新 \(F_u(s,x)\)、global HLE polynomial 和 commitment，并更新 machine \(P_u\) 的 auxdata；第二，更新 HLE-Aux trees 和所有 partial proofs；第三，更新所有 position proofs。最终 commitment 可 \(O(1)\) 更新，所有 proofs 可在 \(O(N/M+\log M)\) 时间更新，per-machine communication 为 \(O(1)\)（来源：Appendix F）。

## Appendix G. Aggregating proof

Appendix G 详细说明 aggregation。G.1 回顾 partial fraction decomposition。G.2 说明 single-subvector proof aggregation：多个同一 subvector 内的 individual proofs 可聚合成与 BatchProve 等价的 aggregated proof，并用 BatchVerify 验证。G.3 说明 cross-subvectors aggregation：先按 subvector 分组做 single aggregation，再用 IPA 将 \(M\) 个 batch proofs 聚合成单个 proof；其 Agg.Prove 时间为 \(O(|I|\log^2|I|+M\log M)\)，Agg.Verify 时间为 \(O(|I|\log^2|I|+\log(M\log M))\)，proof size 为 \(O(\log(M\log M))\)（来源：Appendix G.3）。

## Appendix H. Extensions

Appendix H 给出扩展。H.1 讨论 “LDE+LDE” version HLE-DVC，可获得 \(O(1)\) proof size 和 \(O(1)\) verification time，但更新所有 proofs 的成本变为 \(O(\log N)\)。H.2 讨论 maintainability 和 hiding/zero-knowledge：可用 “MLE+MLE” paradigm 获得 \(O(\log N)\) update cost，或使用 BalanceProofs compiler 获得 maintainability；若采用 hiding version PST PCS，HLE-DVC 也可获得 hiding/zero-knowledge。H.3 讨论 Key-value-DVC (KDVC) 的两种设计思路：基于 Verkle-tree-like extension，或利用 256-bit finite field element 同时编码 key 和 value。