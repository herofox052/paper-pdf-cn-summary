## 总体概括

这篇文章的大致领域是 computer-aided cryptography、cryptographic reduction synthesis 和 e-voting protocol formal verification。它要解决的问题是：在 Squirrel/CCSA 中，用户不应手写冗长且易错的 cryptographic simulators，但既有基于 bi-deduction 的 `crypto` tactic 在 IND-CCA2 等实用 game 上会系统性失败。研究动机是 mechanized cryptographic proofs 需要完整检查 simulator 的存在性，而 pen-and-paper proofs 往往只给 sketch。

作者的核心方法是改进 bi-deduction based simulator synthesis：先形式化并增强 basic simulator synthesis，再提出 inductive simulator synthesis，使合成出的 simulator 能跨递归迭代 memoize oracle calls，并自动生成 time-sensitive memory invariants。该方法已实现为 Squirrel 的新版 `crypto` tactic，并用于验证 FOO e-voting protocol 的 ballot/vote privacy。

重要成果包括：这是 FOO 的第一个 computational mechanized privacy proof，也是截至论文写作时最复杂的 Squirrel proof；FOO proof 约 10,219 LoC，完整验证平均 262.3 秒，包含 28 次 `crypto` 调用，其中 simulator synthesis 累计 33 秒，约占总验证时间 13%（来源：Table 1）。

## 1. Introduction

论文首先说明 cryptographic proofs 常由 game hops 组成，其中很多 hop 是到 cryptographic assumptions 的 reduction。传统证明需要构造 simulator，但 simulator 往往包含大量 boilerplate，手写既繁琐又容易出错。作者希望在 proof assistant 中自动合成正确 simulator，同时保留可检查的 mechanized proof。

在 code-centric view 中，cryptographic game `G=(G0,G1)` 被看成两个同签名 API；目标协议 `P0,P1` 通过 adversary 多轮交互产生 frame。reduction 需要一个单一 simulator `S`，在访问 `G0` 时计算 `P0` 的输出，在访问 `G1` 时计算 `P1` 的输出。难点是 game API 有 state、oracle 调用有 probability/randomness，且协议通常有 loop/recursion（来源：正文，Section 1）。

作者指出 CCSA/Squirrel 中已有 `crypto` tactic 基于 bi-deduction，可处理 PRF、EUF、CPA$ 等 game，但在 IND-CCA2 上缺乏表达力：旧 simulator 不能跨迭代 memoize oracle 输出，也不能生成证明此类 simulator 正确所需的 time-sensitive invariants（来源：正文，Section 1）。

主要贡献是：提出新的 inductive simulator synthesis，支持 memoizing simulators 和 time-sensitive invariants；改进并形式化 basic synthesis procedure；实现新版 Squirrel `crypto` tactic；基于这些技术完成 FOO vote privacy 的 formal proof，并将已有 CCSA pen-and-paper proof 推广到任意数量 voters（来源：正文，Section 1）。

局限性包括：合成过程不追求 completeness；实证评估仍主要来自 case studies；方法适用于 non-adaptive setting，或 session 数量与 security parameter 无关的 adaptive setting；FOO proof 只验证一种简单 vote privacy，不覆盖 verifiability、coercion resistance、implementation flaws 或 human factors（来源：正文，Section 1）。

## 2. Motivating Example: an Abstract Mixnet

### Modeling

作者用 abstract mixnet 展示 FOO proof 中会遇到的关键困难。Figure 1 给出 IND-CCA2 game：包含 `pub`、`left-right(m0,m1)` 和 `decrypt(c)` oracle，`left-right` 会把 challenge ciphertext 加入 log `ℓ`，`decrypt` 对 log 中 ciphertext 返回 `0`，以阻止 trivial CCA attack（来源：Figure 1）。

Figure 2 给出 abstract mixnet protocol：`Pk` 发布 public key；honest voter `V` 发送加密 ballot；多个 `M(i)` session 解密并存入 ballot box `bb`；最后 `P` 发布 `shuffle(bb)`。协议用 `diff` 同时表示 real 和 idealized 版本：real 版本加密真实输入，idealized 版本加密 dummy，但在 mixnet 处“魔法式”恢复真实输入以保持功能行为（来源：Figure 2）。

### Cryptographic reduction

Figure 3 展示到 IND-CCA2 的 reduction simulator。simulator 维护 `input`、`output`、`frame`、`bb` 等 timestamp-indexed arrays，并用 `ballotV` memoize voter ballot。关键点是：当 `M(i)` 需要判断输入是否等于 voter 的 challenge ciphertext 时，不能再次调用 `left-right`，必须复用在 `V` 时刻得到的 oracle 输出；否则 randomness 会不同。证明这种复用正确，还需要追踪 game log `ℓ` 在 `V` 前为空、`V` 后包含 challenge ciphertext 的 time-sensitive invariant（来源：Figure 3；正文，Section 2）。

## 3. Higher-Order CCSA and Bi-Deduction

### 3.1 Logic

论文回顾 higher-order CCSA：用 typed lambda calculus 描述 messages、propositions 和 indexed names。types 随 security parameter `η` 解释；names 表示 honest randomness；bi-terms `#(u0;u1)` 表示左右两个 scenario。local formulas 是 bool terms，global formulas 包括 overwhelming truth `[f]` 和 exact truth `[f]e`（来源：正文，Section 3.1）。

### 3.2 Bi-Deduction

bi-deduction judgement `E; Θ; C; (φ,ψ) ⊢ u ▷G v` 表示存在 simulator，在 game `G0/G1` 中分别从 `u0/u1` 计算 `v0/v1`。其中 name constraints `C` 追踪 randomness 来源：simulator sampling、oracle-local sampling、game-global sampling；assertions `φ,ψ` 以 Hoare-style pre/post-condition 追踪 game memory，尤其是 cryptographic game logs（来源：正文，Section 3.2）。

### 3.3 Proof System

作者回顾 bi-deduction proof rules。Figure 4 展示 selected rules，包括 `REFL`、`TRANSITIVITY`、`ORACLE f` 和 `REWRITE-R`。这些规则分别对应复用输入、组合 simulator、调用 cryptographic oracle、以及通过 exact equality 重写目标 term（来源：Figure 4）。

## 4. Basic Simulator Synthesis

### Synthesis queries

作者把 proof rules 操作化为 synthesis query：输入包括 hypotheses、initial constraints、pre-condition、simulator inputs 和目标输出；输出包括新 proof obligations、randomness constraints、post-condition 和 memoization hints。memoization hints 是后续递归合成中复用 oracle call 结果的基础（来源：正文，Section 4）。

### Synthesis query rules

Figure 5 给出 selected proof-search rules。`UNREACH` 处理目标条件不可达的情况；`LOAD.SIMPLIFIED` 从已有输入重构目标；`ORACLE` 通过 unification 匹配 oracle return expression，并用 abstract interpretation 生成 post-condition；`MEMOIZE.STORE` 和 `MEMOIZE.LOAD.SIMPLIFIED` 分别记录和复用 memoized values（来源：Figure 5）。

### The basic simulator synthesis procedure

Figure 6 总结 `synthesize▷` 的控制流。procedure 分为 reuse phase、oracle phase、destruction phase 和 unreachability phase；策略不 backtrack，以牺牲部分 completeness 换取 predictability 和效率。oracle phase 会优先判断是否能复用 memoized value 或直接计算，从而避免不必要 oracle call，因为 oracle call 会改变 game memory 和 name constraints（来源：Figure 6）。

## 5. Inductive Simulator Synthesis

### Invariant inference

Section 5 处理 recursive functions 的 simulator synthesis。核心 induction rule 要求在递归点 `x` 上证明 `u x` 可合成，并允许复用所有 `y < x` 的 memoized values。规则同时需要 memory invariant `I(<,x)/I(≤,x)` 和 memoization invariant `w`（来源：正文，Section 5）。

Figure 7 给出新的 `synthesizerec▷`：三次调用 basic synthesis。Pass 1 推断 memoization invariant；Pass 2 在 memoization 可用的前提下推断 memory invariant；Pass 3 计算最终 proof obligations 和 constraints。作者强调第二步得到的 memory invariant 按构造就是 inductive invariant，因此无需额外检查 inductiveness（来源：Figure 7）。

### Example

作者把 procedure 应用于 Section 2 的 abstract mixnet，并在 Figure 8 中给出 CCSA recursive encoding。Pass 1 发现需要 memoize voter encryption `encV`；Pass 2 利用 memoization 避免在 `M(i)` 处再次调用 `left-right`，得到类似 `ℓ ↦ {encV | V ⊲⊳ t ∧ t ≤ t0}` 的 time-sensitive memory invariant；Pass 3 生成最终 obligations，实际实现中这些目标可由 Squirrel `auto` 自动 discharge（来源：Figure 8；正文，Section 5）。

### Soundness

soundness theorem 要求 cryptographic game 的 mutable global state 是 bitstring logs/sets，且不同 logs 之间不能有复杂 flow。Assumption 1 明确要求 oracle update `ℓ ← s` 中，`s` 只能依赖同一个 global mutable variable `{ℓ}`。在该假设和 finite fixed induction type 下，若 `synthesizerec▷` 成功，则对应 synthesis query 是 derivable，即 simulator synthesis sound（来源：正文，Section 5）。

## 6. Implementation and Basic Evaluation

### Implementation

作者把新 synthesis procedure 实现到 Squirrel main development line，作为新版 `crypto` tactic。默认启用 basic synthesis 和 memoization；time-sensitive inductive synthesis 需要用户显式使用 `~time_sensitive` flag，以避免改变既有 proof development 的 subgoals（来源：正文，Section 6）。

### Performances

在 Squirrel `examples/crypto` 的 case studies 上，作者比较新版与旧版实现：这些例子包含 4 个 game 上的 13 次 `crypto` 调用。旧实现平均 0.1 秒，范围从 0.06 ms 到 0.2 秒；加入 performance optimizations 后平均降到 0.05 秒，范围 2 ms 到 0.08 秒；带 memoization 的新默认 tactic 平均 0.06 秒，范围 4 ms 到 0.1 秒（来源：正文，Section 6）。

### Benefits of memoization

memoization 让新版 `crypto` 能处理旧 tactic 失败的例子，尤其是同一 oracle output 被协议多个 action 共享时。作者给出 `memoization.sp` 中基于 stateless exclusive-or game 的人工例子，并指出类似模式在更现实的 PRF/KDF 场景中也出现（来源：正文，Section 6）。

### Benefits of time-sensitivity

time-sensitive invariants 与 memoization 一起解决 CCA2 reductions 的非退化场景。作者重做 Needham-Schroeder-Lowe case study：旧 proof 需要先用 CCA2 证明前三条消息等价，再手写 tedious bi-deduction，总计 380 行；新版 `crypto` 直接吸收这些推理，proof 只有 60 行（来源：正文，Section 6）。

## 7. Application: the FOO E-Voting Protocol

### Cryptographic primitives

FOO 使用 mixnets、blind signatures 和 commitments。mixnet 在论文中采用 Section 2 的 abstract shuffle model，并假设 `shuffle` 对 input permutation 不变。blind signatures 用于让 voting authority 认证 ballot 而不知道其内容；commitments 用于隐藏 vote，FOO privacy proof 只需要 hiding property（来源：正文，Section 7）。

### Modeling FOO

Figure 9 给出 FOO protocol 的四个阶段。Phase 1 中 voter commit vote、blind commit、与 corrupted voting authority 交互并 unblind signature，然后把 `(c,ub)` 加密发给 Mixnet1；Phase 2 中 Mixnet1 检查 duplicates、shuffle ballot box 并发布到 Bulletin Board1；Phase 3 中 voter 检查自己的 ballot 是否上榜，然后把 `(i,kc)` 加密发给 Mixnet2；Phase 4 中 Mixnet2 检查 duplicates、`commAB`、`votedAB`，再发布 shuffled commit tokens，随后 tally 可由 adversary 完成（来源：Figure 9）。

### Privacy modeling

作者采用 Benaloh vote swapping definition：证明 `P | VoterA(v0) | VoterB(v1)` 与 `P | VoterA(v1) | VoterB(v0)` indistinguishable，其中 adversary 控制 bulletin boards、signing authority 和 tally，并隐式控制任意数量 dishonest voters。为排除 trivial attack，final mixnet 只有在两个 honest agents 的 ballots 都经过必要阶段时才发布 ballot box（来源：正文，Section 7）。

### Proof

Squirrel 中定义 pair of systems `Privacy_real`，并证明任意以 `MOP` 结束、长度独立于 security parameter `η` 的 traces 上 `equiv(frame@MOP)`。第一步把真实系统 reduction 到 `Privacy_CCA`，其中所有 encryptions 替换为 same-length encryptions of zeroes；该步骤由针对 `sk1m` 和 `sk2m` 的两次 CCA2 reductions 支撑。随后按条件 `φ` 做 case analysis：若 `φ` 成立，commit keys 最终公开，隐私依赖 blind signatures；若 `φ` 不成立，commit keys 未被 Mixnet2 泄露，隐私由 commitment hiding 得到（来源：正文，Section 7）。

### Proof development and performances

FOO Squirrel development 总计 10,219 LoC，平均验证时间 262.3 秒，包含 28 次 `crypto` 调用，`crypto` 累计 33 秒。最大的 `crypto` 调用出现在 CCA2 idealization：`ccapk2.sp` 最长 11 秒，`ccapk1.sp` 最长 3.8 秒；其余 `crypto` 调用均低于 1 秒量级。实验在 Ubuntu、32 GB RAM、Intel i7-12700H laptop 上执行，时间为 10 次运行平均值（来源：Table 1）。

## 8. Related work

在 mechanized cryptography 方面，CryptoVerif 可自动识别部分 game hop，但缺少用于 discharge verification conditions 的通用逻辑；EasyCrypt、SSProve、CryptHOL 更 expressive，但通常要求用户显式写 simulator，自动化程度较低。作者的贡献是在 Squirrel/CCSA 中提高 simulator synthesis 自动化（来源：正文，Section 8）。

在 typing-based reduction synthesis (TBRS) 方面，既有工作通过 typed interfaces 和 parametricity 自动构造 reductions，但支持的 primitives 受限，尚未覆盖 FOO 所需 blind signatures 和 commitments；而设计新 interface 需要专家工作（来源：正文，Section 8）。

在 e-voting proofs 方面，已有 FOO proofs 多在 symbolic model；作者声称本文是 FOO 第一个 mechanized computational cryptographic proof。Helios、Belenios、Selene 等协议已有 EasyCrypt computational proofs，但这些协议结构与 FOO 的 two-phase design 不同，难以直接比较（来源：正文，Section 8）。

## 9. Conclusion

论文总结称，作者提出了新的 automated inductive simulator synthesis，可合成 memoizing simulators，并推断证明其正确性所需的 precise time-sensitive memory invariants。该方法已实现为 Squirrel tactic，并支撑了 FOO e-voting protocol 在 computational model 下的第一个 privacy proof，也是当时最复杂的 Squirrel proof（来源：正文，Section 9）。

## Ethical Considerations

作者强调 mechanized proof 可能因模型限制或假设表述不清而带来错误安全感。本文明确限制 FOO proof 的结论：它只覆盖特定 vote privacy property，不代表 FOO 在 verifiability、coercion resistance、实现安全或 human factors 上安全（来源：正文，Ethical Considerations）。

## Open Science

作者说明新版 Squirrel `crypto` tactic、FOO proof、motivating example 和改进后的 NSL development 均公开在 artifacts 中，且 tactic 改动已 upstream 到 Squirrel main branch；相关源码和 proof files 主要采用 MIT license（来源：正文，Open Science）。

## A. Basic Simulator Synthesis

Appendix A 给出 basic simulator synthesis 的完整 rule set。Figure 10 扩展了正文 Figure 5 的规则，包括 core rules、destruction rules、memory rule 和 memoization rules，并引入 `enumpoly(τ)` 类型标注，用于要求某些 base type 可在 polynomial time 内枚举（来源：Figure 10）。