## 总体概括

这篇文章的大致领域是 blockchain infrastructure、Bitcoin Layer 2 bridge、trust-minimized cross-chain bridge 与 Bitcoin 上的通用计算验证。

它要解决的问题是：Bitcoin 本身吞吐低、Bitcoin Script 表达能力受限、缺少 native covenants，因此传统 Bitcoin bridge 往往依赖 multi-signature / threshold signature 的 honest majority 假设；一旦签名者多数串通或被贿赂，用户锁定的 BTC 就可能丢失。

研究动机是实现一个更接近 trustless 的 Bitcoin 到 second layers / sidesystems 的 bridge，使 BTC 能以 wrapped BTC 的形式在 L2 或其他系统中使用，同时在 peg-out 回 Bitcoin 时不依赖签名者多数继续在线或诚实。论文的核心方法是提出 `BITVM2-CORE` 和基于它的 `BITVM2-BRIDGE`：前者把任意总函数的验证转化为 Bitcoin 上的 optimistic fraud-proof 流程，后者用 signer committee 模拟 covenant、用 operators 先垫付 peg-out 资金、用 permissionless challengers 监督错误 claim，并构建一个 on-chain Bitcoin light client 来验证 burn/payment 事件。

重要成果包括：`BITVM2-BRIDGE` 相比传统 MultiSig bridge 将多个安全/活性假设从 honest majority 降到 existential honesty，例如 peg-out safety 依赖至少 `1-of-n` signer 和 1 个 challenger，peg-out liveness 依赖至少 `1-of-m` operator，而 MultiSig bridge 通常依赖 majority（来源：Figure 1）。作者给出了 production-level `BitVM2` reference implementation，并在 Bitcoin mainnet 上完成 full unhappy path 验证；该序列在 42 个区块、7h36min 内确认，总费用 14.9M sat，其中 Assert 与 Disprove 分别约 3.89M sat 和 10.99M sat（来源：正文，Section 7）。正常 happy path 只涉及 PegOut、Claim、PayoutOptimistic，交易大小低于 16.75 vkB，约 50k sat / 约 53 美元；Section 8 还讨论可降到 534 vbytes、约 1.6k sat / 约 1.66 美元（来源：正文，Section 7；正文，Section 8）。

## 1 Introduction

论文首先指出 Bitcoin 的两个主要限制：吞吐约 5-7 TPS，以及 Bitcoin Script 表达能力有限，难以直接承载 DeFi 等 general-purpose applications（来源：正文，Section 1）。Payment channels 可以 trustlessly 扩展支付，但不能提供通用 L2 功能；因此核心目标是构建可在 Bitcoin 与 general-purpose L2 之间双向转移资产的 bridge。

现有 trustless bridge 在其他链上通常通过 destination chain 上的 light client 验证 source chain 交易，例如 Cosmos IBC；但 Bitcoin 缺少 smart contracts，因此 Bitcoin bridge 常退化为 multi-signature / threshold-signature 方案。本文提出 `BITVM2-BRIDGE`，由 permissioned signers、permissioned operators 和 permissionless challengers 组成，并通过 `BITVM2-CORE` 支撑链上 light-client-style 验证。

`BITVM2-CORE` 的关键思想是允许 operator 声称某个 Bitcoin Script program `g` 在输入 `x` 上输出 `y = g(x)`，operator 押入 deposit；若 claim 正确则取回 deposit，若错误，任意 challenger 可以在 Bitcoin 上执行程序片段并 Disprove。实现上，作者将 SNARK verifier 拆成多个可放进 Bitcoin 交易的 sub-programs，并用 fraud proof 验证错误片段。论文称 worst-case dispute 在 mainnet 上低于 8 小时且费用低于 0.15 BTC；90% 的 Disprove scripts 小于 3 MB（来源：正文，Section 1）。正常 happy path 交易低于 16.75 vkB，约 50k sat，并讨论进一步降到 534 vbytes（来源：正文，Section 1）。

## 2 Model and Protocol Overview

本节定义 ledger/network model、UTXO notation、covenant emulation、系统参与方、威胁模型，以及 `BITVM2-BRIDGE` 的高层流程。

### 2.1 Ledger and Network Model

论文考虑两个 ledger：Bitcoin `LA` 与 secondary ledger `LB`。两者都假设满足常见 ledger safety 和 liveness：诚实方视图不会确认冲突历史，诚实方广播的交易会在有界时间内确认。参与方身份已知，通过 authenticated channels 通信，并采用同步 round-based model，消息延迟有界为 `Δ`（来源：正文，Section 2.1）。

### 2.2 UTXO Model Overview

论文基于 Bitcoin 的 UTXO 模型描述交易：outputs 包含 value 和 locking script，spending 需要 witness 满足脚本。用到的 spending conditions 包括 `CheckSig`、`CheckMultiSig`、timelocks、Taproot trees。作者还使用 `Lamport signatures`，将一次性签名的 public key 作为 binding commitment，signature 作为不可逆 value selection；并使用 connector outputs 与 `SIGHASH` flags 强制一组候选交易互斥（来源：正文，Section 2.2）。

### 2.3 Bitcoin Covenant Emulation

由于 Bitcoin Script 没有 native covenants，论文用预签名 transaction tree 模拟 covenant。`Covenant Emulation System (CES)` 被定义为从 root transaction 出发的合法交易子树；通过限制执行路径，约束 funds 在 root 及其 descendants 中如何被花费。本文用 signer committee 模拟 `CheckCovenant`：签名者预签固定交易后删除 key，从而让后续执行只能沿预定交易图进行（来源：正文，Section 2.3）。

### 2.4 System and Threat Model

系统支持两个操作：`Peg-in` 是 Alice 在 `LA` 锁定 `u BTC`，在 `LB` mint `u wBTC`；`Peg-out` 是 Bob 在 `LB` burn `u wBTC`，并在 `LA` 取回等额 BTC。

参与方包括：signer committee `S1,...,Sn`，负责 setup、生成 ephemeral keys、预签交易；operators `O1,...,Om`，监控两条链并在 peg-out 时先用自有资金支付用户，再从 locked BTC 中 reimbursement；challengers 是 permissionless 的，任何人都可监督 operator 并 dispute invalid claims。信任假设是 existential honesty：setup 时 signers 需诚实完成 setup，之后至少一个 signer 删除 key；执行时至少一个 operator 诚实且有足够 liquidity；始终存在至少一个 honest challenger（来源：正文，Section 2.4）。

### 2.5 BITVM2-BRIDGE Protocol Overview

`BITVM2-BRIDGE` 是一个 optimistic trust-minimizing bridge。核心构件是 `BITVM2-CORE`，它允许 off-chain computation 的结果在 Bitcoin 上通过 fraud proofs 被验证。

#### 2.5.1 Strawman: a bridge with native covenants

论文先说明若 Bitcoin 有 native covenants，Alice 可将 BTC 锁入包含 bridge logic 的 UTXO；Bob burn sidesystem coins 后提交 `Payout` 和 burn proof，covenant script 保证 Payout 的 recipient 与 burn transaction 中指定的 public key 一致。但现有 Bitcoin 无 native covenants，也不能直接在 Bitcoin Script 中验证外部 sidesystem 的 proof of burn，因此必须用 signer committee 模拟 covenant，并用 on-chain dispute mechanism 强制验证（来源：正文，Section 2.5.1）。

#### 2.5.2 High-level BITVM2-BRIDGE flow

Peg-in 阶段，Alice 先构造但不广播 `PegIn`，向 signer committee 请求 setup；signers 生成 ephemeral keys，并与 operators 准备预签交易，包括 `Assert`、`Payout`、`PayoutOptimistic`、`Claim`、`Challenge` 和 `PegOut`。Alice 验证收到所有必要预签交易后，在 Bitcoin 上发布 `PegIn`，随后在 `LB` 获得等额 `wBTC`（来源：正文，Section 2.5.2）。

Transfer and payment 阶段，`wBTC` 可在 `LB` 上自由转移。Peg-out 阶段，Bob burn `wBTC` 并请求退出；honest operator 观察到 burn 后，在 `LA` 用自有 liquidity 发布 `PegOut` 支付 Bob。随后 operator 发布 `Claim` 进入 dispute window；若无人 challenge，则发布 `PayoutOptimistic` 取回 PegIn coins。若 Claim 是 fraudulent，honest challenger 发布 `Challenge`，operator 必须发布 `Assert`，若 Assert 错误，challenger 用 `Disprove` 阻止 operator 获得锁定资金（来源：正文，Section 2.5.2；Figure 2）。

#### 2.5.3 Intuition on BITVM2-CORE and light client

`BITVM2-CORE` 用 `Assert` 承诺 SNARK verifier 的执行输出。由于完整 SNARK verifier 可能远超 Bitcoin block size，论文将 verifier 拆成 sequential chunks；operator 在 Assert 中提交每个 chunk 的 intermediate state，challenger 只需在链上执行有争议的一个 chunk 即可 disprove 错误 claim（来源：Figure 2）。

light client 需要验证两个事件：operator 在 Bitcoin 上支付 Bob 的 peg-out transaction inclusion，以及 Bob 在 `LB` 上 burn transaction inclusion。论文假设 `LA` 包含 `LB` 的 state commitments，因此可把 `LB` transaction inclusion 也归约为针对 Bitcoin 上已知 state commitment 的验证（来源：正文，Section 2.5.3）。

### 2.6 Protocol Goals

`BITVM2-CORE` 的目标是 completeness 和 soundness：honest prover 有 valid witness 时能发布预定交易取回 deposit；malicious prover 无 valid witness 时不能发布该交易。Light client 的目标是输出 admissible block，即既会保留在诚实方未来链中，又足够 recent。Bridge 的目标是 bridge liveness 与 bridge safety：source ledger 上出现有效交易后，destination ledger 上有界时间内出现对应交易；destination ledger 上出现交易时，source ledger 上也必须存在对应交易。由于 operators 需要先垫付 BTC，论文还定义 `Bridge Operator Safety`，保证 honest operator 完成 valid peg-out 后不会损失资金（来源：正文，Section 2.6）。

## 3 BITVM2-CORE: General Function Verification on Bitcoin

本节提出 `BITVM2-CORE`，即 Bitcoin 上的 general function verification。Bitcoin Script 没有 loop、recursion 或 general-purpose computation，但任意 total function 可编码成 Bitcoin Script；实际瓶颈是 4MB maximum block size 和 1000 element stack limit，使大型程序如 SNARK verifier 无法直接链上执行（来源：正文，Section 3）。

论文通过一系列 strawman 逐步构造最终方案。

`S1 Direct function verification`：直接把程序 `g` 编入 Assert，并在 Payout 中提供 `x,y`，链上验证 `y = g(x)`。问题是程序和输入都可能远超 Bitcoin 限制。

`S2 Function verification in a SNARK`：将 `g` 编译成 SNARK，由 Payout 提供 succinct proof；但 SNARK verifier 自身仍可能太大，无法放入 Assert。论文举例 Groth16 verifier 可能约 900MB（来源：正文，Section 2.5.3/Section 3 footnote context）。

`S3 Splitting the computation`：把 SNARK verifier `f` 拆成 `f1,...,fk`，每段都能放入一个 Bitcoin transaction。operator 在 Assert 中提交 `z0,...,zk`，每个 `zi = fi(zi-1)`；若某段错误，challenger 发布 Disprove 只执行对应 `fi`。Assert 的 Taproot structure 有 `k+1` 个 Tapleaves：一个 happy path `Payout`，`k` 个 unhappy path `Disprove`（来源：Figure 3）。

`S4 Signer committee`：为防止 operator 在 runtime 替换函数 `f`，signer committee 在 setup 时预签 Assert 和 Payout，然后删除 key。只要至少一个 signer 诚实删除 key，operator 就不能偏离预定协议。这是 existential honesty，而非 honest majority（来源：Figure 4；正文，Section 3）。

`S5 Lamport signatures`：为防止恶意 challenger 用不匹配的 intermediate states falsely dispute honest execution，operator 在 Assert 中同时发布 `zi` 与对应 Lamport commitment/signature。Disprove 必须包含 `zi-1, zi` 及其 valid Lamport commitments，脚本再检查 `zi != fi(zi-1)` 或最后状态不在 valid set `V`（来源：Algorithm 1；Figure 4）。

最终 `Optimistic BITVM2-CORE` 进一步降低 happy path 成本：operator 先发布轻量 `Claim`，声明自己知道 valid input-output pair；若在 `ΔB` 内无人 Challenge，则通过 `PayoutOptimistic` 取回资金。若被 challenge，则退回完整 Assert/Disprove 流程。challenger 需要提交 collateral `c BTC` 覆盖 operator 的链上成本，且 collateral 可 crowdfund（来源：Figure 5；正文，Section 3）。

## 4 On-chain Bitcoin Light Client

本节用 `BITVM2-CORE` 构建 static difficulty 下的 on-chain Bitcoin light client。目标是在 Bitcoin 上验证某个 block 属于 canonical proof-of-work chain 且足够 recent，即为 Bitcoin 提供一种原生没有的 introspection capability（来源：正文，Section 4）。

具体做法是把 `BITVM2-CORE` 的 AssertScript / DisproveScripts 实例化为 chainstate proof：operator 提交 chain tip、高度和 SNARK proof，证明该 tip 从 hard-coded genesis block 沿 valid PoW chain 延伸而来；admissible block 被设为 tip 之前 `m+k` 个位置的 block，从而同时保证 recent 与 stable（来源：Figure 6；Algorithm 2）。

`Algorithm 2` 检查 witness chain `w` 长度大于 `m+k`，每个相邻 block 的 parent hash 正确，且 block hash 低于 PoW target `T`；最终返回 hard-coded genesis、目标 block hash、高度一致性，并把 `w[-m-k]` 作为 admissible block。为保证 freshness，Assert 中额外加入 Lamport-signed height `h` 和 `AbsTimelock(h+3Δ)`，如果 operator 提交 outdated block，challenger 可在 payout 前 disprove（来源：Algorithm 2；Figure 6）。

## 5 The BITVM2-BRIDGE Design

本节把 `BITVM2-CORE` 与 on-chain Bitcoin light client 组合成 `BITVM2-BRIDGE`。目标是在 Bitcoin `LA` 与 sidesystem `LB` 之间建立 trust-minimized bridge，使 `wBTC` 可以按 1:1 redeem 为 BTC（来源：正文，Section 5）。

论文假设 sidesystem 类似 rollup，使用 Bitcoin 作为底层共识层，并将 rollup state transitions 的 data commitments 发布到 Bitcoin。`Algorithm 3` 在 light client 的 chainstate proof 上增加两个检查：peg-out 被嵌入 sidesystem 上的 `Burn`，且该 `Burn` 出现在 admissible block 之前的 sidesystem state commitment 中（来源：Algorithm 3）。

Peg-in 中，Alice 请求 signer committee 生成 ephemeral keys，用它们构造 `PegIn`，输出为 `v BTC` 且锁在 `CheckCovenant` 下。Alice 将 `PegIn` 给 operators，operators 执行 Bitcoin light client setup，并让 `Payout` / `PayoutOptimistic` 额外花费 `PegIn` 输出。setup 完成后，Alice 发布 `PegIn`，并在 `LB` mint `v wBTC`（来源：Figure 7；正文，Section 5）。

Peg-out 中，Bob 构造并签名 `PegOut`，输出 `v - fO BTC` 给自己，并在 `LB` 发布 `Burn`，把预签 `PegOut` 嵌入其中。operator 监控 `LB`，提取 `PegOut`，添加第二个输入用自有资金补足并发布到 Bitcoin。由于 Bob 的 first input 来自 unique connector output，最多一个 operator 能成功发布有效 PegOut，避免并发重复支付；成功 operator 获得 fee `fO`（来源：Figure 7；正文，Section 5）。

Operator reimbursement 阶段，成功发布 PegOut 的 operator 执行 Bitcoin light client 协议，发布 `Claim` 来从 bridge 中恢复资金。若恶意 operator 的 Claim 被成功 dispute，PegIn 输出仍未花费，honest operator 之后仍可提交 valid Claim 并获得 PegIn coins，因此 honest Bob 不会因 successful dispute 丢失资金（来源：正文，Section 5）。

## 6 Analysis Overview

本节非正式陈述三个协议的安全定理，完整证明在 full version [22]。

对于 `BITVM2-CORE`，Theorem 6.1 给出 soundness：在 SNARK knowledge soundness、ledger safety/liveness、signers 与 verifiers 满足 existential honesty 时，malicious operator 无 valid witness 不能 reclaim deposit。Theorem 6.2 给出 completeness：在 SNARK completeness、ledger safety/liveness、signers existential honesty 下，honest operator 能 reclaim deposit（来源：正文，Section 6）。

对于 Bitcoin light client，Theorem 6.3 说明 light client 只接受 admissible blocks：以 overwhelming probability，accepted block 既在 tip 的 `m+k` blocks 范围内，又会保留在所有 honest chains 中。直觉是 liveness 来自选择 close to tip 的 block，safety 来自 Bitcoin common-prefix / immutability（来源：正文，Section 6）。

对于 `BITVM2-BRIDGE`，Theorem 6.4/6.5 分别给出 peg-in safety 与 liveness；Theorem 6.6/6.7 给出 peg-out safety 与 liveness；Theorem 6.8 给出 Bridge Operator Safety，即 honest operator 完成 valid peg-out 后能 recover funds，前提包括 setup 时 signer committee 诚实、至少一个 signer post-setup 诚实并删除 key、存在 honest challenger、两条 ledger live/safe、light client secure、`BITVM2-CORE` complete/sound（来源：正文，Section 6）。

## 7 Evaluation

论文提供 production-level reference implementation，来源于大规模 open-source effort，并成功在 Bitcoin mainnet 上提交 BitVM transactions（来源：正文，Section 7）。

实现中的 379 个 Disprove scripts 大小约从 500 kB 到 3.99 MB，密集峰值在约 3 MB 附近，多数位于 2-3 MB 区间，少量低于 0.5 MB 或高于 3.5 MB（来源：Figure 8）。基于 historical fee data，若希望交易在 Bitcoin mainnet 上两周内以至少 95% 概率确认，worst-case fee-rate 很少超过约 50 sat/vB；在该价格下，一个约 4 MB 的 Disprove 需要约 2 BTC collateral per operator（来源：Figure 9；正文，Section 7）。

2025 年 6 月 3 日，作者在 Bitcoin mainnet 验证 full unhappy path：Claim、Challenge、Assert、最大 Disprove 依次确认。整个序列在 42 个区块、7h36min 内确认，总费用 14.9M sat，约 16,000 美元；Assert 和 Disprove 分别占 3.89M sat 与 10.99M sat（来源：正文，Section 7）。作者强调该路径实践中不应经常发生，因为 honest operators 不会冒 collateral 损失，错误 challenge 的 challengers 也要承担费用；这更多反映 `BITVM2-BRIDGE` 每个 peg-in 所需 collateral（来源：正文，Section 7）。

正常 happy path 只涉及 PegOut、Claim、PayoutOptimistic，交易大小低于 16.75 vkB，约 50k sat / 约 53 美元；进一步优化后可降至 534 vbytes、约 1.6k sat / 约 1.66 美元（来源：正文，Section 7；正文，Section 8）。

## 8 Practicality, Limitations, and Extensions

本节讨论实际部署限制、成本优化和扩展方向。

`Funding challenge`：为防止 malicious challenger grief honest operator，challenger 必须提交足以覆盖 Assert 费用的 collateral。由于单个 challenger 可能难以承担，论文允许 crowdfunding collateral，并通过 `SIGHASH_SINGLE|ANYONECANPAY` 让多个 challenger 共同出资（来源：正文，Section 8）。

`Operator liquidity`：peg-out 时 operator 必须先垫付 BTC，用户可近似即时收到 BTC，但 operator 需要维持充足 liquidity 并承担 capital cost。协议通过 operator fee `fO` 以及 sidesystem 可能提供的额外激励补偿 operator（来源：正文，Section 8）。

`Large, non-standard transactions`：Assert 和 Disprove 可能超过 Bitcoin 400 kB standardness relay policy，无法通过默认 P2P 网络传播，但 miners 仍可直接包含 valid non-standard transactions；部分 mining pools 已提供 public submission channels（来源：正文，Section 8）。

`Fixed deposit amounts`：当前 `BITVM2-CORE` 实例只支持固定 deposit size，因此用户 peg-out 需持有精确 wrapped amount。实践中可部署多个 denomination 的 bridge instances，例如 0.5-100 BTC，或由 professional liquidity providers 聚合和再平衡（来源：正文，Section 8）。

`Covenant emulation via a signer committee`：因为使用 `n-of-n` multisignature 模拟 covenant，signer set 可通过 MuSig 扩展到 100+ signers，但代价是更高 off-chain communication 与 coordination。论文类比 Ethereum KZG trusted setup，后者超过 140,000 participants（来源：正文，Section 8）。

`Signature optimization`：用 Winternitz signatures 替代 Lamport signatures 可将 signature size 减半（来源：正文，Section 8）。

`Tuning Assert and Disprove Sizes`：把 SNARK execution trace 分到多个 Assert transactions 可降低单个 Assert/Disprove 大小，但在 covenant emulation 下会导致 signer committee 需要预签 `O(2^n)` 个 Payout transactions，以覆盖 malicious challenger 触发不同 Assert segment 的情况（来源：正文，Section 8）。

`Reducing cost of happy path`：将 `AssertScript` 从 Claim 移到 Claim 与 Assert 之间的中间交易，可显著缩小 Claim，使 happy path 成本降到前文所述的 534 vbytes 量级（来源：正文，Section 8）。

`Atomic swaps`：作者预计普通用户不会直接操作 `BITVM2-CORE` deposit/withdrawal，而是通过 cross-chain swaps 进出 sidesystem；market makers 持有 BTC 与 wBTC 库存，周期性使用 `BITVM2-BRIDGE` 再平衡，从而隐藏固定 denomination 与协议复杂度（来源：正文，Section 8）。

`Rotating operators`：当前每个 `BITVM2-BRIDGE` instance 有预定义 operator set。由于 signer 删除 key 后不能再修改 operator set，临时增删 operator 与模型冲突。可行方向是把 periodic rotation schedule 写入规则集 / SNARK verifier，并通过一次 peg-out 同时作为新 bridge instance 的 peg-in 来完成 operator rotation（来源：正文，Section 8）。

`Alternative light client designs`：一种替代是 operators 定期在链上提交最新 Bitcoin block commitment，但通信和链上成本太高；另一种是 optimistic off-chain publication，在出错或遗漏时由 challenger 强制上链，但 worst case 下 malicious challenger 可迫使所有数据上链，削弱实用性（来源：正文，Section 8）。

`Consensus changes enhancing BITVM2`：若 Bitcoin 支持 native big-integer arithmetic，可把 SNARK verifier script size 从 gigabytes 降至 megabytes，甚至单交易验证；若支持 `OP_CHECKSIGFROMSTACK` 类任意 stack data 签名验证，可降低 one-time signature 成本；若支持能约束 transaction inputs 的 covenant proposals，则可去掉 signer committee（来源：正文，Section 8）。

`Beyond rollups`：本文聚焦 Bitcoin rollups，因为它们自然通过 Bitcoin 上的数据承诺和可验证 state transitions 适配该设计；更一般地，`BITVM2-CORE` 也可通过把其他链的 light client 放入 SNARK verifier 来支持独立共识链（来源：正文，Section 8）。

## Ethical Considerations

论文认为该工作将 Bitcoin 更紧密地连接到其他 blockchains / cryptocurrencies，相关 stakeholders 包括 Bitcoin 和其他 crypto 投资者、基础设施开发者、bridge service providers 与公众。正面影响是降低 Bitcoin bridging 对第三方的信任风险，使 loss-of-funds 情况少于替代方案，并可能促进 Bitcoin 与 complex smart contracts 的结合（来源：正文，Ethical Considerations）。

潜在风险包括：若 trust assumptions 失败，用户仍可能损失资金；更低信任门槛也可能诱导不熟悉其他链投资风险的 Bitcoin holders 参与高风险策略。论文还指出 Bitcoin 本身不提供 financial privacy，本工作不改变这一点，未来 end users 应被告知第三方可能通过观察 Bitcoin 与 sidesystem 推断其财务历史（来源：正文，Ethical Considerations）。

## Open Science

论文公开了完整 `BitVM2` implementation，并列出 2025 年 6 月 3 日 unhappy path mainnet validation 涉及的 Claim、Challenge、Assert、Disprove 交易 ID 与 blockchain explorer 链接（来源：正文，Open Science）。

## A Covenant Emulation

Appendix A 形式化定义 covenant emulation。它从 `Spending Tree` 开始，把某个 transaction skeleton 的所有可能 descendant spending paths 建成树；`CES` 则是该 spending tree 的受限子树。论文证明 Section 3 中通过 signer committee 预签交易、删除 key 的方法实现了所需 covenant emulation interface（来源：正文，Appendix A）。

## B Background and Notation

Appendix B 补充背景与记号，包括 `Lamport` one-time signature / commitment 的 key generation、sign、verify 算法，以及 Bitcoin UTXO、Taproot、transaction validity、witness 与 spending condition 的形式化记号。这些定义支撑正文中 `CheckLampComm`、`CheckCovenant`、Tapleaf、connector output 与交易图描述（来源：正文，Appendix B）。