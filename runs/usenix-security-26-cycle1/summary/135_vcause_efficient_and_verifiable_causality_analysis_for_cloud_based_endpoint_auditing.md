## 总体概括

这篇文章的大致领域是 cloud-based endpoint auditing 中基于 provenance graph 的 causality analysis 完整性验证。它要解决的问题是：安全管理员依赖 cloud 对 endpoint logs 构建的 versioned provenance graph 做攻击溯源，但 cloud 可能被攻击者控制、配置错误或出于资源节省而篡改/丢弃日志或返回不完整的 causality analysis results。

研究动机来自两个缺口：现有 tamper-evident logging 能验证日志但通常需要下载全量日志、重建图并重新分析；TEE/SNARK/graph integrity validation 方案在大规模 endpoint logs 和 time-fuzzy node query 场景下存在效率或功能限制。论文指出 72% 的 security analysts 遇到过 log tampering，并举例企业可能每天产生来自 100 endpoints 的 50 GB 日志，说明完整性问题在云端审计中现实且高成本（来源：正文，Section 1）。

作者提出 VCAUSE，一个 efficient and verifiable causality analysis system。核心方法是组合两个 authenticated data structures：graph accumulator 用于验证 point-of-interest node query；verifiable versioned provenance graph 用 incoming path digest 和 outgoing/segmented outgoing path digest 验证 backward/forward causally related components（来源：Figure 2，Figure 10）。

重要成果包括：VCAUSE prototype 约 3,500 行 C++，使用 OpenSSL 1.1.1w、SHA3-256、incremental hash 和 ECDSA；在 StreamSpot 和 DARPA OpTC 上评估，OpTC 平均每 endpoint 有 17M events、17M nodes、32M edges，StreamSpot 有 600 endpoints、平均 149K events（来源：Table 1，正文 Section 8）。系统可在 119 秒记录 25M events，forward proof 覆盖 10^5 nodes 时只需 49 ms；endpoint runtime overhead 小于 1%，cloud-side forward/backward proof generation overhead 分别为 3.36% 和 8.92%（来源：Figure 13，Table 3，Figure 14）。

## 1. Introduction

本文指出 cloud-based endpoint auditing 已成为企业调查 APTs 的重要基础设施，其中 causality analysis 会在 versioned provenance graphs 上追踪可疑实体的信息流和影响范围。问题在于 cloud 可能不可信：攻击者可篡改 stored logs 或 causality analysis results，cloud 自身也可能因 misconfiguration 或资源动机丢弃日志，导致返回不完整的攻击调查结果（来源：正文，Section 1）。

作者认为现有方案不足：tamper-evident logging 保护 endpoint log collection，但若用于验证 causality analysis，需要管理员拉取全量日志、验证、重建 provenance graph 并重新运行分析；certificate transparency 式选择性日志验证又无法保证相关日志/分析结果 complete；TEE 可外包验证但在大规模日志处理时有 enclave context switch overhead（来源：正文，Section 1）。

VCAUSE 的核心贡献是直接验证 causality analysis，而不是只验证原始日志。它用 hierarchical indexed Merkle trees 构造 graph accumulator，支持 system entity ID 和 timestamp 两个关键词的 node query proof；再用 recursive hash 为每个节点计算 incoming path digest 和 outgoing path digest，以证明该节点的 backward/forward causality relations。为降低 outgoing digest 更新成本，系统引入 graph segmentation 和 segmented outgoing path digest（来源：正文，Section 1）。

## 2. Background and Related Work

### 2.1 Causality Analysis on Provenance Graphs

Provenance Graphs 用节点表示 system entities，例如 process、file、socket，用边表示 dependency，例如 read/write。普通 provenance graph 缺少时间顺序，因此 versioned provenance graph 会在实体状态变化时创建新版本节点，并用 temporal edge 和 dependency edge 同时编码时间关系与因果关系（来源：Figure 1）。

Causality Analysis 的目标是在 provenance graph 上追踪可疑活动的根因和影响范围，历史上用于 intrusion backtracking、file system forensics、intrusion recovery，后续工作进一步提出多种 pruning 或 triage 变体以减少人工分析日志量。

### 2.2 Related Integrity Validation Approaches

Log Integrity Validation 方面，TEE、cryptographic logging、specialized hardware 能提供日志防篡改证据，但不直接支持 cloud-side causality analysis validation；若强行扩展，通常要验证全量日志、重建图并重新分析，成本较高。

Graph Integrity Validation 方面，已有方案可用于 graph database 或 provenance graph，但缺少 causality analysis 所需的 time-fuzzy node query 支持，且常需要签名同步大量节点或验证全图，动态更新支持也有限。

Other Validation Approaches 包括 authenticated provenance storage、SNARK 和 TEE。论文认为 provenance storage 不提供 causality proof；SNARK 对大规模日志会产生过大的 arithmetic circuits；TEE 在 massive log I/O 和 graph query 中有明显运行开销。

## 3. System Overview

### 3.1 Threat Model

系统包含 endpoints、remote security administrator 和 cloud service。管理员依赖 cloud 存储 endpoint system event logs 并执行 attack investigation。威胁模型假设 endpoint-side log collection 可由已有 log protection schemes 保护，本文重点处理 cloud 中 stored logs 和 causality analysis results 的 integrity。

cloud 被建模为可能具有 Byzantine faults：可以插入、修改、删除任意 system event logs，也可以返回 incomplete、outdated 或 falsified causality analysis results。本文不处理 confidentiality，因为作者认为它与完整性目标正交，可由 privacy-preserving graph search 等方案处理（来源：正文，Section 3.1）。

### 3.2 Problem Formulation

论文将 causality analysis 定义为 versioned provenance graph 上的 subgraph query。查询从 N(s, ⪯ t) 开始：找到 system entity ID 为 s 且 creation timestamp 不晚于 t 的最近 version node，即 point-of-interest node。然后通过 backward 和 forward depth-first search 提取 backward causally related components 与 forward causally related components。

因此，验证 causality analysis result 需要两步：验证初始 queried node 是否正确；验证该节点 backward/forward paths 上的 nodes 和 edges 是否完整且未被篡改（来源：正文，Section 3.2）。

### 3.3 System Model and Workflow

VCAUSE 包含三方：endpoint loggers、cloud、security administrator。其架构由 graph accumulator 和 verifiable versioned provenance graph 组成：前者提供 POI node proof，后者提供 causality relation proof（来源：Figure 2）。

系统有四个阶段：Event Recording 中 endpoint logger 持续捕获 system events 并更新 verifiable versioned provenance graph；Commitment 中 endpoint 定期把 node changes 同步到 graph accumulator，签名 Merkle root 形成 graph commitment；Causality Analysis Proof 中 cloud 重建数据结构、执行查询并生成 node proof 和 relation digests；Causality Analysis Validation 中 administrator 验证 commitment signature、queried node proof 以及 backward/forward relation proofs（来源：Figure 2，正文 Section 3.3）。

## 4. Graph Accumulator

### 4.1 Hierarchical Tree Accumulation Structure

Graph accumulator 基于 indexed Merkle trees，但扩展为 hierarchical structure 以支持 causality analysis 的双关键词查询。local trees 按 system entity 分别存储 version nodes，并用 timestamp 索引；global tree 聚合所有 local tree roots，并用 entity ID 索引。global root 是整个 graph 的 cryptographic commitment（来源：Figure 3）。

每个 internal node 存储其 subtree 中关键词的 min/max index 信息，使 verifier 能重建 search path 并验证查询结果。该结构解决了标准 Merkle tree 只支持 single-keyword query 的限制。

### 4.2 Single-Node Proof and Validation

Single-node query 是 time-fuzzy query，形式为 N(s, r)，其中 r 可以是 ⪰ t 或 ⪯ t，分别返回不小于或不大于 t 的最近 timestamp node。Membership proof 是二元组 (ρG, ρL)：ρG 来自 global tree 的 entity keyword exact search，ρL 来自对应 local tree 的 temporal fuzzy search（来源：Figure 4）。

Non-membership proof 用于证明没有节点满足查询，防止 cloud 虚假返回空结果。验证时，verifier 用 proof 重建 search path 和 tree root；若 root 匹配已签名 commitment，再检查节点是否位于 entity s 的 local tree 且满足 temporal relation r。

### 4.3 Dynamic Indexed Merkle Tree

为支持 graph evolution，作者提出 DIM-Tree。它将不断到来的 graph nodes 按时间追加到 leaf sequence，并用多个 perfect binary subtrees 组成 multi-subtree design。插入新节点时，只需与右侧已有同高 subtree 递归合并，摊销时间复杂度为 O(1)（来源：Figure 5，正文 Section 4.3）。

节点更新时，DIM-Tree 只需重算对应 subtree 中从该节点到 root 的路径，复杂度为 O(log Nsb)，其中 Nsb 是 subtree size，实际小于标准 Merkle tree 的全树规模 N。

## 5. Verifiable Versioned Provenance Graph

### 5.1 Incoming Path Digests

Backward causally related components 位于某节点 incoming paths 上。VCAUSE 为每个节点计算 incoming path digest ΠI：entry node 的 ΠI 初始化为 H(∅)，其他节点的 ΠI 递归地哈希每条 incoming edge 的字符串表示及 predecessor node 的 ΠI。

由于 versioned provenance graph 中一个节点代表实体的某个版本，其 incoming edges 记录创建历史；一旦创建，该历史不再变化，因此 incoming path digest 生成后保持不变。

### 5.2 Backward Causality Relation Validation

一个节点的 ΠI 递归覆盖其 incoming paths 上所有 components，因此可作为 backward causality relations 的 cumulative proof。验证时，administrator 从 entry nodes 开始递归重算相关 nodes/edges 的 incoming digest，若重算出的 digest 与节点原始 ΠI 匹配，则 backward relation integrity 成立。

### 5.3 Outgoing Path Digests

Forward causally related components 位于 outgoing paths 上。VCAUSE 为每个节点计算 outgoing path digest ΠO：exit node 初始化为 H(∅)，其他节点递归哈希 outgoing edge 的字符串表示及 successor node 的 ΠO。由于新事件会给已有节点增加 outgoing edges，ΠO 需要动态更新（来源：Figure 6）。

作者使用 ordering-invariant incremental hashing，使新增或修改 successor path 时可用 homomorphic addition/subtraction 更新 digest，而不必重新计算整个 outgoing path。问题是 versioned provenance graph 中每个新节点可能连接两个 predecessor，长度为 L 的路径上新增节点可能影响 2^L 个 ancestors，造成指数级更新开销。

### 5.4 Segmented Outgoing Path Digests

为降低 ΠO 更新成本，作者提出 segmented outgoing path digests ΠO^sg。第一种策略是 Temporal Edge Segmentation：将 temporal edge 从 destination node 分离，用 terminal node 替代原 destination，从而把图拆成多个 dependency trees，使新增节点只影响单路径 ancestors（来源：Figure 7）。

第二种策略是 Deep Tree Segmentation：设定 tree segmentation depth L，若 dependency edge 会使 tree depth 超过 L，则将该 edge 和相关 nodes 移入新 tree，并在旧位置放 terminal node。这样 outgoing digest 更新开销由指数级降为 O(L)（来源：Figure 8，正文 Section 5.4）。

### 5.5 Forward Causality Relation Validation

ΠO 或 ΠO^sg 可作为 forward causality relation proof。由于 ΠO^sg 只覆盖单个 segmented dependency tree，完整 forward validation 还需要验证后续 connected trees 的 roots。系统通过 graph accumulator 获取这些 roots 的 node proofs，必要时用 temporal range proofs 做批量验证（来源：Figure 9）。

验证过程先用初始节点的 ΠO^sg 检查当前 dependency tree 内的 forward components；再验证后续 tree roots 的真实性，并用各 root 的 ΠO^sg 继续验证剩余 forward components。

## 6. Verifiable Causality Analysis System

VCAUSE 将 graph accumulator 和 verifiable versioned provenance graph 整合为完整工作流。Event Recording 阶段，每个 system event 会触发新 version node、temporal/dependency edges、incoming digest、segmented outgoing digest，以及受影响 ancestors digest 的更新（来源：Figure 10）。

Commitment 阶段，endpoint logger 定期将 node changes 写入 graph accumulator 的 Merkle trees，并签名 (R, t)，其中 R 是 tree root，t 是当前 timestamp，σR 是 signature。该 tuple (R, t, σR) 是整个 graph 的 cryptographic commitment。

Causality Analysis Proof 阶段，cloud 从 endpoint logs 重建 graph 和 accumulator；收到 entity/timestamp 查询后，找到 POI node 及其 causally related components，并返回 node proof、incoming/outgoing path digests，以及 segmented tree roots 的额外 node proofs。Validation 阶段，administrator 先验证 graph commitment signature，再验证 queried node，最后验证 backward 和 forward causality components（来源：Figure 10，正文 Section 6）。

## 7. Security Analysis

论文用 chosen message attacks 下的 existential unforgeability，即 EUF-CMA，定义 VCAUSE 的安全性。自适应 adversary 可添加、删除或修改 causality analysis results 中任意 components，并在挑战查询后尝试伪造新 query 的结果、node proof 和 commitment。

安全目标是 causality analysis results unforgeability：任意 polynomial-time adversary 让伪造结果通过验证的概率应为 negligible。Theorem 1 表明，只要 signature scheme 是 EUF-CMA-secure，Merkle tree structure 满足 position-binding，且 verifiable versioned provenance graph 满足 causality relation unforgeability，VCAUSE 就能达到该安全目标（来源：正文，Section 7）。

## 8. Experimental Evaluation

实验 prototype 使用 3,500 行 C++ 实现，依赖 OpenSSL 1.1.1w；graph accumulator 使用 SHA3-256 构建 hierarchical indexed Merkle tree；versioned provenance graph digests 使用 incremental hash；graph commitment 用 ECDSA 签名 Merkle root（来源：正文，Section 8）。

数据集包括 StreamSpot 和 DARPA OpTC。StreamSpot 被视作 600 endpoints，每个 execution 平均 149K events、149K versioned nodes、290K edges；OpTC 包含 1,000 real hosts、6 天内超过 17 billion events，平均每 endpoint 17M events、17M nodes、32M edges（来源：Table 1，正文 Section 8）。实验机器为 Ubuntu 22.04、4 个 Intel Xeon 3.60GHz processors、32GB RAM（来源：正文，Section 8）。

### 8.1 Efficiency of Graph Accumulators

Graph accumulator 评估使用 OpTC 中一个 endpoint 构成的 25M-node versioned provenance graph，并比较 DIM-Tree accumulator 与 Merkle B+ tree-based accumulator。指标包括 insertion、update、proof generation 和 validation。

DIM-Tree 插入性能显著更好：插入 25M nodes 约 14 秒，平均每次 insertion 约 0.57 µs，插入时间随节点数线性增长，验证了摊销常数插入成本（来源：Figure 11）。update time 随 internal nodes 增加而增加，但 DIM-Tree 略低于 Merkle B+ tree-based accumulator（来源：Figure 11）。single-node 和 temporal range proof time 随 internal size 增大；single-node validation 主要随 internal size 增长，temporal range validation 还随 queried nodes 数量增长，实验中 range query 覆盖 10^3、10^4、10^5 successive nodes（来源：Figure 11，正文 Section 8.1）。

### 8.2 Performance of Verifiable Versioned Provenance Graphs

作者用 StreamSpot 和 OpTC 构造两个 graph instances，分别含 716K 和 25M nodes，评估 incoming/outgoing path digest 的 generation、update、proof 和 validation（来源：正文，Section 8.2）。

Digest generation 成本很低且与图结构基本无关：StreamSpot 上 incoming/outgoing digest generation 分别为 1.59 µs 和 1.34 µs；OpTC 上分别为 1.64 µs 和 1.37 µs（来源：Table 2）。原始 outgoing path digest ΠO 的 update time 随 graph size 显著上升；segmented outgoing path digest ΠO^sg 在所有 L 设置下明显更低，且主要由 segmentation depth L 决定而非 graph size（来源：Figure 12）。

Backward/forward causality relation proof 和 validation time 均与 connected nodes 数量近似成比例。使用 ΠO^sg 时，虽然完整 proof 可能需要额外 retrieval segmented tree root node proofs，但 proof time 与原始 ΠO 相近，并且几乎不受 segmentation depth 影响。作者认为 depth 1 提供最佳 trade-off：显著降低 update time，同时对 proof/validation 几乎无额外开销（来源：Figure 12，正文 Section 8.2）。

### 8.3 Computational Cost of VCAUSE

整体验证采用 segmented outgoing path digests，segmentation depth 设为 1。作者在 StreamSpot 的 600 endpoints 和 OpTC 的 1,000 endpoints 环境中测量 event addition、commitment、causality proof generation 和 validation（来源：正文，Section 8.3）。

Event recording time 与记录事件数线性相关，在两个数据集上每 event 约 4-6 µs；在 OpTC 中记录 25M events 仅需 119 秒，相对 6 天数据采集跨度开销可忽略（来源：Figure 13）。Commitment throughput 随 commit interval 增大而提高，在所有测试 interval 中达到 10^5 到 8×10^5 node changes/s，但更长 interval 会增加最新结果可验证性的延迟（来源：Figure 13）。

对 1,000 个 random forward/backward causality analysis queries 的测试显示，proof 和 validation time 随 analyzed nodes 数量增长；forward proof 覆盖 10^5 nodes 时只需 49 ms（来源：Figure 13）。与 SGX enclave-based validation 比较时，在 2 GB OpTC endpoint data 和 1,000 random forward queries 上，enclave 平均 latency 为 2408 ms，而 VCAUSE 为 3.08 ms（来源：正文，Section 8.3）。

### 8.4 Runtime Overhead in Practice

作者将 VCAUSE 集成到 auditd 和 Falco 两个 Linux loggers 中，配置为 segmented outgoing path digests depth 1，commit interval 为 1,000 events。benchmark 包括 Apache2 和 Nginx 承载 WordPress，并用 Apache Bench 发起 10,000 requests、10 threads；另有 NAS Parallel Benchmarks 的 7 个 compute-intensive programs（来源：正文，Section 8.4）。

auditd 下，Apache2 baseline 为 17.127 ms，加入 VCAUSE 为 17.146 ms，overhead 0.11%；Nginx 为 15.765 ms 到 15.780 ms，overhead 0.10%；NAS-bench 为 41.211 s 到 41.354 s，overhead 0.35%（来源：Table 3）。Falco 下追加实验也类似：Apache2 0.12%、Nginx 0.10%、NAS-Bench 0.43% overhead（来源：Table 5）。

cloud-side causality analysis overhead 通过与无验证 baseline 对比评估。1,000 个 random queries 的 CDF 显示 VCAUSE 只引入小幅额外时间；forward 和 backward proof generation 的平均 overhead 分别为 3.36% 和 8.92%（来源：Figure 14，正文 Section 8.4）。

### 8.5 Communication and Storage Costs

endpoint 与 cloud 之间的额外通信主要是 cryptographic commitment，即 signed Merkle root 和 metadata，大小约 108 bytes。相对 raw logs，当每次 commit 超过 10^2 logs 时，额外开销低于 1.2%；在 Figure 15(a) 中，StreamSpot 在 10、10^2、10^3、10^4、10^5 logs/commit 下 overhead 分别为 10.9%、1.2%、0.1%、<0.1%、<0.1%，OpTC 分别为 1.5%、0.2%、<0.1%、<0.1%、<0.1%（来源：Figure 15）。

cloud 与 administrator 之间，proof data 相对 analysis results 较小。Figure 15(b) 给出的代表性点包括：StreamSpot forward proof 额外 0.2KB（<0.1%），StreamSpot backward proof 0.3KB（<0.1%），OpTC forward proof 2.5MB（1.3%），OpTC backward proof 0.3KB（<0.1%）（来源：Figure 15）。

Storage overhead 来自 cloud 存储的 authenticated data structures，即 graph accumulators 和 node path digests。StreamSpot 每 endpoint 原始图 41.85 MB，ADS 8.29 MB，overhead 19.81%；OpTC 每 endpoint 原始图 15.76 GB，ADS 1.10 GB，overhead 6.98%。作者认为 OpTC 更代表现实 system-wide endpoint logs（来源：Table 4）。

## 9. Discussion

VCAUSE 主要验证 general form of causality analysis，但也可与 pruning 或 prioritization 的高级 causality analysis variants 集成。因为这些 variants 的输出被完整 causality subgraph 覆盖，用户可先用 VCAUSE 验证 POI node 相关完整 subgraph，再交给下游方法精简。为进一步降低 overhead，endpoint 也可只将关键 components 纳入 verifiable graph（来源：正文，Section 9）。

## 10. Conclusion

论文总结 VCAUSE 是面向 cloud-based endpoint auditing 的 efficient verifiable causality analysis system。它结合 verifiable versioned provenance graph 和 graph accumulator：graph accumulator 负责 point-of-interest node query proof，provenance graph 通过 incoming/outgoing path digests 证明相关 causality relations。安全分析和实验结果表明，VCAUSE 能在低 endpoint、cloud、communication 和 storage overhead 下验证 causality analysis integrity（来源：正文，Section 10）。

## Ethical Considerations

作者将 stakeholders 分为 endpoint users、enterprise security operators、cloud service providers 以及 security/academic communities。潜在正面影响是提升 cloud-based endpoint auditing 的 integrity、transparency 和 accountability。

Dual-use 风险是 provenance-based causality tracking 可能被用于 intrusive monitoring。缓解措施包括：实验只在 controlled lab environments 和 public datasets 上进行；系统遵循 least privilege，只收集验证所需 system-call logs；部署时可配置 privacy-aware policies 控制 log collection 范围。作者认为在合理配置下，该框架风险较低，并有助于更可信的 auditing（来源：正文，Ethical Considerations）。

## Open Science

作者声明 prototype implementation、data preprocessing scripts 和 test datasets 已通过 Zenodo 公开，DOI 为 `10.5281/zenodo.17908629`，用于复现和验证相关结果（来源：正文，Open Science）。

## Appendix A. Proofs for Node Queries

### A.1 Single-Node Proof

Appendix A.1 详细说明 membership proof 和 non-membership proof。Membership proof 通过 GlobalSearch 精确搜索 entity keyword s，再用 LocalSearch 根据 temporal relation r ∈ {⪯ t, ⪰ t} 做 fuzzy search。Non-membership proof 有两种情况：global tree 中没有 entity s；或 entity s 存在但 local tree 中没有满足 r 的 timestamp node（来源：Appendix A.1）。

### A.2 Entity-Temporal Range Proof

Appendix A.2 将 graph accumulator 扩展到 entity-temporal range query Q(s, [a, b])。proof 形式为 (ρG, (ρL^l, ρL^r))，其中 ρG 证明 entity s，左右 local range proofs 证明 timestamp range 中连续 versioned nodes 的完整性。当 a=b 时，该 range proof 退化为 single-node proof。使用 temporal range proofs 可把 m 个节点的 batch verification 从逐个验证的 O(m log N) 降到 O(m)（来源：Figure 16，Appendix A.2）。

## Appendix B. Node Insertion Algorithm in DIM-Tree

Appendix B 给出 DIM-Tree insertion algorithm：新 leaf node 先加入 leaf vector，再与 stack 中同高度 subtree 递归合并，直到遇到不同高度 subtree，然后将新 subtree root 压回 stack。该算法对应 Section 4.3 中 O(1) amortized insertion 的结构设计（来源：Algorithm 3）。

## Appendix C. Algorithms of Causality Relation Validation

Appendix C 给出 backward 和 forward validation algorithms。Backward validation 从节点 n 的 ΠI 出发，递归 DFS incoming edges，重算 incoming digest 并比较原 digest（来源：Algorithm 4）。Forward validation 先抽取 segmented tree roots 并用 node proofs 验证，再对 n 和 roots 执行 DFS outgoing digest 重算；若任何 ΠO^sg 不匹配则验证失败（来源：Algorithm 5）。

## Appendix D. Detailed Security Definitions and Proofs

### D.1 Security of Verifiable Versioned Provenance Graphs

Appendix D.1 定义 causality relation unforgeability：adversary 若添加、删除或修改 backward/forward causality set 中的 node 或 edge，却仍通过 digest validation，则等价于找到 hash function 的 second preimage。Theorem 2 证明：若使用的 hash function 是 second-preimage resistant，则 verifiable versioned provenance graph 满足 causality relation unforgeability（来源：Appendix D.1）。

### D.2 Security of VCAUSE

Appendix D.2 用 hybrid argument 证明 Theorem 1。证明依次模拟 signature scheme、Merkle tree 和 verifiable provenance graph；若伪造成功，则可归约为攻击 EUF-CMA signature、position-binding Merkle tree 或 causality relation unforgeability。若三者安全，则 adversary 通过 VCAUSE validation 的概率为 negligible（来源：Appendix D.2）。

## Appendix E. Additional Evaluation Results

Appendix E 补充 Falco logger 下的 runtime overhead：Apache2 从 16.998 ms 到 17.018 ms，overhead 0.12%；Nginx 从 15.652 ms 到 15.668 ms，overhead 0.10%；NAS-Bench 从 41.312 s 到 41.489 s，overhead 0.43%（来源：Table 5）。

Case study 使用 OpTC endpoint 660。一个 medium-scale backward analysis 包含 19,088 nodes，完成时间 11.8 ms；forward analysis 包含 639 nodes，完成时间 0.8 ms。作者逐个修改节点属性进行 tampering test，所有篡改都被检测到；平均 validation time 为 forward 1.7 ms、backward 31.0 ms（来源：Appendix E）。