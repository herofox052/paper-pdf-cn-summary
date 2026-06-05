## 总体概括

这篇文章的大致领域是 sharding blockchain 中的 cross-shard transaction processing (CSTP)，重点是如何在 asynchronous networks 下同时实现 strong atomicity、robustness、低 intra-shard overhead 和低 cross-shard communication overhead。

它要解决的问题是：现有 CSTP 方案在大量 cross-shard transactions (CSTXs) 场景下，要么依赖 timing assumptions 或 honest leaders/clients，只能提供 weak atomicity；要么在 invalid CSTXs 下需要 rollback，容易被 malicious flooding attacks 消耗 BFT 资源；同时传统 cross-shard broadcast 会产生高昂 long-link 与网络流量开销。论文指出，在 16-shard 系统中 CSTXs 可超过全部交易的 99%，因此 CSTP 是 sharding blockchain 的性能与安全瓶颈（来源：正文，Introduction）。

作者提出 Logos，一个 robust sharding blockchain。核心方法是 broadcast-transmission-agreement pattern：input shard 先用新设计的 cross-state determine reliable broadcast (csdRBC) 生成 input availability states，再用 reliable parallel single-to-single transmission (RPST) 把状态可靠传给 involved shards，最后 valid CSTXs 通过 MVBA/BFT commit，invalid CSTXs 直接 discard/unlock，从而避免 rollback（来源：Figure 1、Figure 3、Figure 4、Algorithm 1）。

重要成果包括：valid CSTP 的 intra-shard overhead 达到最优 `kB`，invalid CSTP 降为 `xC`；cross-shard overhead 达到 `O(bλ)`，long links 从 `O(n^2)` 降为 `O(n)`（来源：Table 1、Table 2、Theorem 2、Theorem 3）。实验在 4 个 AWS regions、最多 1000 个 Amazon EC2 c5.xlarge nodes 上实现峰值 throughput 132.8 ktx/sec；相较 Kronos，Logos latency 约为 50%，cross-shard network usage 仅为 1/210；在 40% invalid CSTXs flooding 下 throughput 比 Kronos 高 2.86×（来源：Abstract、Figure 6、Figure 8）。

## 1. Introduction

论文首先说明 sharding blockchains 通过把节点划分为 shards，使每个 shard 只管理部分 states，从而减少全网存储、计算和通信负担，并提升 throughput。由于 CSTXs 涉及多个 shards，CSTP 需要跨 shard 协调，是系统安全和性能的核心问题。

现有方案的主要缺陷有两类。第一，许多方案只能提供 weak atomicity，依赖网络时序假设或 honest leader/client，难以抵抗 malicious leaders/clients 错误计算或选择性传输。第二，异步环境中，Kronos 虽然通过 execution-rollback 降低 valid CSTP 的 IS-overhead，但 invalid CSTXs 仍需额外 BFT rollback，导致 `2xB` overhead，容易被 invalid CSTXs flooding 攻击拖垮（来源：正文，Introduction；Table 1）。

Logos 的贡献是：提出 robust broadcast-transmission-agreement CSTP pattern；设计 csdRBC 来用 broadcast 而非完整 BFT 生成 input availability states；设计 RPST，把 cross-shard broadcast 改成 single-to-single fragment delivery；并在 1000-node WAN deployment 中验证其性能（来源：正文，Introduction）。

## 2. Challenges and Solutions

本节将问题拆成两个挑战。

Challenge 1 是 CSTP pattern：2PC 对 valid 和 invalid CSTXs 都需要两轮 BFT，IS-overhead 为 `2kB`；Kronos valid path 为 `kB`，但 invalid path 需要 rollback，IS-overhead 为 `2xB`。Logos 的解决思路是先在 input shard 用 csdRBC 确定 input availability，再跨 shard 传输状态，最后 valid CSTXs 才进入 agreement；invalid CSTXs 不 rollback，直接 discard/unlock，因此 invalid overhead 为 `xC`（来源：Figure 1）。

Challenge 2 是 cross-shard transmission：coordinator-based 方法在 asynchronous networks 下不可靠，n-to-n broadcast 虽可靠但需要 `O(n^2)` long links 和高 CS-overhead。Logos 的 RPST 让每个 sender node 只把 erasure-coded fragment、Merkle proof 和 threshold signature certificate 发给一个 receiver node；receiver shard 内部再广播 verified fragments，收集至少 `f+1` 正确 fragments 后重构消息（来源：Figure 2、Figure 5）。

## 3. Building Blocks and System Models

### 3.1 Building Blocks

Logos 依赖四类基础组件。BFT protocols 用作 intra-shard consensus，在 `n ≥ 3f + 1` 条件下容忍最多 `f` Byzantine nodes，并提供 safety 与 liveness。MVBA 用于 asynchronous agreement，使节点对满足 predicate `Q(·)` 的值达成一致。Erasure coding 将消息编码成 `n` 个 blocks，只需 `r` 个正确 blocks 即可恢复。Merkle tree 与 threshold signature 用于压缩和验证 fragment commitment/certificate（来源：正文，Section 3.1）。

### 3.2 System Models

威胁模型假设 polynomial-time adversary 在每个 shard 中最多控制 `f < n/3` 个 malicious nodes，不能伪造 honest nodes 的签名。网络模型支持 asynchronous 和 partially synchronous settings；主协议在 asynchronous networks 下描述，消息可任意延迟但最终可达。交易模型以 account model 为主，同时在 Section 7.3 说明可扩展到 UTXO model（来源：正文，Section 3.2）。

## 4. Logos

本节给出 Logos 的正式构造，包括 sharding blockchain formulation、系统流程、csdRBC 和 RPST。

### 4.1 Sharding Blockchain Formulation

#### 4.1.1 Sharding Blockchain

Logos 中共有 `N` 个节点，分成 `m` 个 shards，每个 shard `Si` 有 `n` 个节点并管理一部分 accounts。交易分为 intra-shard transactions (`TXin`) 和 cross-shard transactions (`TXcr`)。`TXin` 由单个 shard 运行 BFT 处理；`TXcr` 由 involved input shards 和 output shards 通过 Logos 的 broadcast-transmission-agreement path 处理。只有 valid transactions 会被记录在 involved shard ledgers 上，invalid transactions 不会被记录（来源：正文，Section 4.1.1）。

#### 4.1.2 Security Goals

论文定义 secure sharding blockchain 需要满足四个性质：single-shard consistency、no conflict、cross-shard atomicity 和 liveness。Robustness 被单独定义为：系统在 invalid CSTXs flooding attacks 下仍能保持稳定处理能力，且 invalid CSTX 的处理 overhead 必须严格小于 valid CSTX（来源：Definition 1、Definition 2）。

#### 4.1.3 Performance Metrics

论文使用两个核心指标。Intra-shard overhead (`IS-ω`) 衡量 CSTP 中所有 involved shards 的 intra-shard execution overhead，主要抽象为 BFT cost `B`；在 asynchronous BFT 中，`B = C + M`，其中 `C` 是 broadcast cost，`M` 是 agreement cost。Cross-shard communication overhead (`CS-ω`) 衡量一次 cross-shard transmission 中跨 shard 发送的总 bits，强调 long-distance communication links 的成本（来源：Definition 3、Definition 4）。

### 4.2 System Overview

系统初始化时，每个 shard 初始化 threshold signature scheme，threshold 为 `T = n - f`。Logos 沿用 Kronos 的 request delivery：clients 把 CSTXs 提交给 output shards，output shards 再转发给 related input shards。CSTP 分三阶段：Input Shard Broadcast、Cross-Shard Transmission、Related Shard Agreement（来源：Algorithm 1）。

valid CSTP 中，input shards 先用 csdRBC lock balance 并生成 availability proof，再用 RPST 发给 involved shards；input shards 用 MVBA commit，output shards 用 BFT commit。invalid CSTP 中，input shards 生成 unavailability states 后，所有 involved shards discard，已 lock 的 input shards unlock（来源：Figure 3、Figure 4、Algorithm 1）。

### 4.3 Cross-Shard Transaction Processing

valid path 中，每个 input shard 生成 `M = <hi, TXcr, flag>`，其中 `flag=True` 表示 input available，并生成 threshold signature certificate `<rt>Sin`。之后 RPST 把该状态传给所有 involved shards；input shard 等待所有 input flags 为 True 后用 MVBA commit，output shard 等待所有 available inputs 后用 BFT commit（来源：Algorithm 1）。

invalid path 中，某个 input shard 通过 csdRBC 输出 `flag=False`，证明 input unavailable。该 invalid state 被 RPST 传给 involved shards 后，input shards discard/unlock，output shards discard，不需要 rollback BFT（来源：Figure 4、Algorithm 1）。

### 4.4 Cross-State Determine Reliable Broadcast

#### 4.4.1 Overview and Definition

csdRBC 的目标是在每个 input shard 内确定 input availability states，并生成可验证 certificate。它要求三个性质：One-State Agreement，即同一 proposer、同一 height 输出的 state 必须一致；Totality，即一个 honest node 输出后所有 honest nodes 最终输出；Cross-State Non-Conflicting Validity，即 honest proposers 提出的 conflicting states 中最多一个会被输出（来源：Definition 5）。

#### 4.4.2 csdRBC Construction

csdRBC 分三步。第一，proposer 根据本地 ledger 用 `Judge(TXcr, log)` 判断 input availability，并广播 `PROPOSE`。第二，receiver 等待本地 height 与 proposal height 对齐，验证 `Judge` 结果，并确保自己没有对 conflicting TXcr 投过票后广播 `ECHO`。第三，节点收到 `2f+1` valid `ECHO` 后，用 erasure coding 和 Merkle tree 生成 fragments/root，并发送 `READY`；收集 `2f+1` valid `READY` 后聚合 threshold signature，输出 `(M, cert)`（来源：Algorithm 2）。

对于 asynchronous delays 导致的 conflicting transactions，csdRBC 通过“每个 honest node 对同一 height 的 conflicting TXcr 只投一个票”避免多个冲突交易同时获得 `2f+1` votes；如果冲突交易都未达阈值，后续可通过 hash order 或随机化规则解决冲突（来源：正文，Section 4.4.2）。

### 4.5 Parallel Single-to-Single Transmission

#### 4.5.1 Overview and Definition

RPST 的目标是在 sender shard 和 receiver shard 之间可靠传输相同消息 `M`，前提是 sender shard 的 honest nodes 都持有 csdRBC 输出的同一 `<M, tree, <rt>Ss>`。Cross-shard reliability 定义为：若 sender shard 中每个 honest node 输入相同 certified message，则 receiver shard 中所有 honest nodes 最终输出同一 `M`（来源：Definition 6）。

#### 4.5.2 RPST Construction

RPST 中，每个 sender node `Pi` 只发送一个 encoded fragment `[M]i`、对应 Merkle proof `mproofi` 和 threshold signature certificate `<rt>Ss` 给 receiver shard 中匹配的 `Pi'`。receiver 验证 certificate 和 Merkle proof 后，在 receiver shard 内广播该 fragment；收到至少 `f+1` valid fragments 后，所有 honest receivers 可通过 erasure decoding 恢复 `M`（来源：Algorithm 3、Figure 5）。

该设计的关键是错误 fragments 会被 signature/Merkle proof 过滤；即使 `f` 个 malicious senders 和 `f` 个 malicious receivers 不发送或发送错误片段，仍至少有 `f+1` 个 honest sender-receiver pairs 能传递正确 fragments（来源：Figure 5、正文，Section 4.5.2）。

## 5. System Analysis

### 5.1 Security Analysis

安全性证明将 Logos 分解为 csdRBC、RPST、MVBA 和 BFT 的组合。论文证明在每个 shard 满足 `n ≥ 3f + 1` 时，Logos 满足 single-shard consistency、no conflict、cross-shard atomicity 和 liveness，因此是 secure sharding blockchain（来源：Lemma 1-4、Theorem 1）。

具体而言，single-shard consistency 来自 BFT safety 和 MVBA agreement；no conflict 来自 csdRBC 的 non-conflicting validity 与 RPST 的可靠传播；atomicity 来自 csdRBC one-state agreement/totality、RPST reliability，以及 valid path 中 input shard 的 MVBA 与 output shard 的 BFT；liveness 来自 csdRBC、RPST、BFT liveness 和 MVBA termination（来源：正文，Section 5.1）。

### 5.2 Complexity Analysis

#### 5.2.1 Intra-Shard Overhead

论文证明 valid CSTP 的最优 lower bound 是每个 involved shard 至少一次 consensus，因此 `k`-shard transaction 的最优 IS-overhead 是 `kB`。Logos 在 input shard 中把 BFT 拆成 broadcast `C` 与 agreement `M`，valid CSTP 每个 involved shard 总体仍等价一次 BFT，因此达到 `IS-ω = kB`（来源：Theorem 2）。

对 invalid CSTP，Kronos 在 unhappy path 需要 rollback，overhead 为 `2xB`；Logos 只需执行 csdRBC，因此 invalid CSTP 的 IS-overhead 为 `xC`，低于 valid path，也满足 robustness 定义（来源：Table 2、正文，Section 5.2.1）。

#### 5.2.2 Cross-Shard Complexity Analysis

RPST 把 Kronos 的 `O(n)`-to-`O(n)` broadcast 改成 single-to-single transmission，使 long links 从 `O(n^2)` 降为 `O(n)`。每个 sender 发送大小约 `O(bλ/n)` 的 fragment，加上 Merkle proof `O(log n λ)`；整体 `CS-ω = O(bλ + n log n λ)`。若使用 vector commitment 可降为 `O(bλ + nλ)`；当 `b > n` 时为 `O(bλ)`，与被传输消息本身的信息量同阶，因此达到 optimal cross-shard communication overhead（来源：Theorem 3、Table 2）。

Table 2 总结：Kronos valid/invalid IS-overhead 分别为 `kB`/`2xB`，Logos 为 `kB`/`xC`；Kronos CS message bits 为 `O(nbλ + n^2λ)`，Logos 为 `O(bλ + nλ)`；Kronos long links 为 `O(n^2)`，Logos 为 `O(n)`（来源：Table 2）。

## 6. Performance Evaluation

实验实现使用 Golang，Logos 和 Kronos 都采用 Speeding Dumbo 与 Speeding MVBA；hash、threshold signature、erasure coding 分别用 SHA-256、BLS signature、Reed-Solomon code。部署在 Virginia、Hong Kong、Tokyo、London 四个 AWS regions，最多 `N=1000` nodes；实例为 Amazon EC2 c5.xlarge，每个 node 分配 1 vCPU 3GHz 和 2GB RAM；transaction length 为 128 bytes（来源：正文，Section 6）。

### 6.1 Overall Performance of Logos

在 WAN setting 下，Logos 随网络规模扩大表现出 scalability。batch size 从 `b=2k` 到 `b=200k`，每个 shard 50 nodes；峰值 throughput 在 `N=1000, b=200k` 时达到 132.8 ktx/sec。对于 `N ≤ 1000` 且 `b ≤ 10k`，latency 保持在 3.43 sec 以下（来源：Figure 6）。

throughput-latency trade-off 显示，在 `N=400` 的中等规模网络中，latency 低于 10.18 sec 时 throughput 达到 64.15 ktx/sec；在 `N=1000` 大规模网络中，throughput 达到 117.70 ktx/sec 时 latency 仍受控（来源：Figure 6c）。

当 CSTX proportion 增加时，Logos throughput 下降、latency 上升，但仍能维持较高性能：在较高 CSTX proportion 下 throughput 仍可达到 120.91 ktps、latency 在 17.72 sec 内；在 90% CSTX proportion 下 throughput 仍为 43.5 ktps（来源：Figure 7）。

### 6.2 Comparison with Existing Solutions

与 Kronos 对比时，实验固定每 shard 50 nodes，shard 数从 10 到 20。Logos 在所有设置下优于 Kronos，throughput 超过 Kronos 1.87×，total latency 仅为 Kronos 的 50%（来源：Figure 8a-c）。

在 shard size 从 50 到 150、6 shards 的设置下，随着 shard size 增大，throughput 下降且 latency 上升，但 Logos 仍整体优于 Kronos（来源：Figure 8d）。

cross-shard network usage 方面，batch sizes 为 10k、50k、100k。Logos 的网络使用量几乎保持稳定，而 Kronos 随 shard size 增大显著上升。在最大 shard size 和 batch size 下，Logos 处理 600k CSTXs 的 cross-shard network usage 为 `2.3 × 10^2 MB`，仅为 Kronos `4.83 × 10^4 MB` 的 1/210（来源：Figure 8e）。

robustness 实验中，invalid CSTXs proportion 从 10% 到 40%。Kronos 因 rollback 开销 throughput 明显下降；Logos 在 40% invalid CSTXs 时 throughput 比 Kronos 高 2.86×，且 valid transactions successfully processed proportion 仍为 78%（来源：Figure 8f）。

## 7. Discussion

### 7.1 Realizing Honest Majority

Logos 要求每个 shard 满足 `n ≥ 3f + 1`。permissionless setting 可通过 reference committee 和 PoW puzzle 分配节点，并用 hypergeometric distribution 估计 shard corruption probability。在论文实验设置 `n=50, m=20` 下，系统失败概率小于 `10^-5`（来源：正文，Section 7.1）。

permissioned setting 中，trusted certification authority (CA) 可以认证并分配 participants，因此可使用更小 shard size 来提升并行度。长期运行时还需要 rotating committee，流程包括 reconfiguration、DKG 和 matching nodes（来源：正文，Section 7.1）。

### 7.2 Partially Synchronous Implementation

在 partially synchronous networks 下，Logos 的 broadcast 和 transmission phases 与 Algorithm 1 相同；valid CSTP 的 input shard agreement 可简化为广播 `FINALIZATION` message，收到 `2f+1` valid `FINALIZATION` 后即可 commit。output shard 仍调用 partially synchronous BFT commit；invalid CSTP 处理方式保持 discard/unlock（来源：Algorithm 4）。

### 7.3 Application on UTXO model

Logos 也适用于 UTXO model。每个 shard 维护 UTXO list，CSTX 表示为 `TXcr = (I, O, id)`。input shard 用 csdRBC 判断 `utxoi` 是否在本 shard 的 UTXO list，并用 RPST 广播 availability states。valid CSTP 中 input shard 删除对应 `utxoi`，output shard 生成新 `utxoj`；invalid CSTP 中 input shard unlock，output shard discard（来源：正文，Section 7.3）。

### 7.4 Regarding Asymmetric Committee Size

RPST 可扩展到 sender shard 和 receiver shard committee size 不同的情况。设 sender size 为 `ns`、receiver size 为 `nr`，可将消息编码成 `nall = LCM(ns, nr)` 个 fragments，并根据 malicious senders/receivers 数量调整 parity fragments；fragment 通过相应 sender-receiver 映射传输（来源：正文，Section 7.4）。

## 8. Conclusion

论文总结 Logos 是一个 robust sharding blockchain，能够在 asynchronous settings 下实现 fast transaction processing 和 optimal cross-shard overhead。它通过 csdRBC 防止状态不一致和 invalid CSTXs flooding 对系统稳定性的破坏，通过 RPST 降低跨 shard 复杂度，并能与新的 RBC/MVBA protocols 集成。作者认为 Logos 适用于 finance、digital currency 和 Web 3.0 identity management 等大规模真实应用（来源：正文，Conclusion）。

## Ethical Considerations

作者从 Menlo principles 讨论伦理影响。Logos 的受益者包括 blockchain engineers/operators/end-users、research community 和 open-source maintainers；潜在风险是高性能系统也可能被滥用。作者认为其安全性、低 latency、低 network usage 和 open-source release 的收益大于风险，并承诺代码和文档公开、长期监控部署、透明披露和修复问题。论文声明没有 human subjects 或 real-world user data，并给出 open science 链接 `https://zenodo.org/records/17855927`（来源：Ethical Considerations、Open Science）。

## Appendix A. Related Works

Appendix A 将相关 CSTP 工作分为几类。Kronos 是最接近的 asynchronous sharding baseline，使用 execution-rollback 和 reliable cross-shard certification，但 invalid unhappy path 需要额外 BFT rollback。2PC 类方案如 Omniledger、Chainspace、FairShard 等需要 prepare/commit 两阶段，IS-overhead 为 `2kB`。Monoxide 通过 relay transactions 把 CSTX 转为 ISTX，但基于 PoW 且不能处理 invalid multi-input transactions。另一些方案引入 bridge shards、control chain 或 two-layer sharding structures，但会限制 full state sharding 或引入额外协调结构（来源：Appendix A）。

## Appendix B. MVBA used in Logos

Logos 使用 Speeding MVBA。它相比传统 AMS19 类 MVBA 的 three-phase “key-lock-commit” 和四个 provable broadcasts，压缩为两个 sequential PBs 构成 Strong Provable Broadcast (SPB)，并引入 two-phase “Yes-No” voting。optimistic case 下可 6 rounds 终止，worst case 下 12 rounds 终止，从而降低 asynchronous BFT 系统的 latency 并提升 throughput（来源：Appendix B）。

## Appendix C. Supplementary Experiments

补充实验将 Logos 与 AHL、ByShard 对比，每个 shard 50 nodes。结果显示 Logos 在不同 shard number 下 throughput 约为 AHL 和 ByShard 的 4.2-5.1×，同时 latency 成本低于 20%（来源：Figure 9）。

## Appendix D. Detailed Security Analysis

Appendix D 给出更详细的证明。csdRBC 的 One-State Agreement 依赖 `2f+1` ECHO votes 与 `n ≥ 3f + 1`，避免两个不同 states 同时输出；Totality 依赖 `f+1` READY 扩散到 `2f+1` READY；Cross-State Non-Conflicting Validity 依赖 honest nodes 对 conflicting transactions 只投一次票。RPST 的 reliability 依赖 threshold signature、Merkle proof、hash collision resistance 和至少 `f+1` 个 honest sender-receiver pairs。Logos 的 consistency、no conflict、atomicity 和 liveness 分别由 csdRBC、RPST、MVBA 与 BFT 的组合性质推出（来源：Appendix D）。