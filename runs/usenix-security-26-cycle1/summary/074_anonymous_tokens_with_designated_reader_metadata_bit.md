## 总体概括

这篇文章的大致领域是 privacy-preserving identity and access management 中的 anonymous tokens，特别关注 anonymous tokens with private metadata bit。它要解决的问题是：现有带 private metadata bit 的方案通常只能让 issuer 读取隐藏信号，导致 issuer 必须在线响应 verifier 的读取请求，也使 issuer-hiding 很难实现，因为 verifier 需要联系 issuer。

研究动机是 anonymous token 的 metadata bit 不仅能传递“用户是否可信”等隐藏信号，也会把用户划分为子集，从而增加破坏 unlinkability 的风险。因此作者选择单个 bit 作为最小化泄露的 metadata，同时希望让用户指定的、issuer 接受的 reader/verifier 能直接读取该 bit，而不是依赖 issuer 中转。

作者提出 HinToken，即 anonymous tokens with designated-reader metadata bit。核心方法是把 metadata bit 通过一种 El Gamal-like encryption 嵌入 token，并结合 Structure-Preserving Signatures on Equivalence Classes (SPS-EQ) 支持 token 和签名的共同 rerandomization；同时使用 NIZK 证明 issuer 加密的 plaintext 确实是 0 或 1。作者进一步扩展出 reader-hiding HinToken-R 和 issuer-hiding HinToken-I，并讨论 double-hiding 与 stronger privacy 版本。

重要成果包括：形式化 HinToken、reader-hiding HinToken、issuer-hiding HinToken 的 syntax 和安全定义；证明基本方案满足 one-more unforgeability、unlinkability 和 privacy of metadata bit，扩展方案进一步满足 reader anonymity 或 issuer anonymity；实现中 HinToken token size 为 1008 B，Verify 为 2729.8 µs，Read 为 53.6 µs，HinToken-R/HinToken-I 的 token size 也为 1008 B（来源：Table 2）。理论上 HinToken 的 Issue 成本为 30E+7P，Verify and Read 成本为 1E+7P，Issue 通信为 7G+5Zp，token size 为 7G；作者强调 HinToken 是比较方案中唯一支持 user-specified readers 且可扩展到 issuer-hiding 的方案（来源：Table 1；正文，Section 7）。

## 1. Introduction

论文首先说明 anonymous tokens 用于把 issuer 与 user 之间建立的信任传递给不认识 user 但信任 issuer 的 verifier，同时保持 token presentation 无法链接回 issuance interaction，即 unlinkability。作者以 Google Trust Tokens、Cloudflare Privacy Pass 等作为现实背景。

现有 private metadata bit 的用途是让 issuer 在不直接拒绝恶意用户的情况下，把“用户是否可信”等隐藏信号嵌入 token。但已有方案只允许 issuer 读取该 bit，带来两个问题：issuer 必须在线处理 verifier 的读取请求，可能成为瓶颈；同时 verifier 联系 issuer 会暴露 issuer 身份，使 issuer-hiding 难以实现（来源：正文，Section 1）。

本文目标是设计一种 anonymous token scheme，使用户指定的 reader/verifier 可以直接读取 metadata bit。基本方案中 issuer 和 reader 彼此知道身份；扩展方案 HinToken-R 隐藏 reader 身份，HinToken-I 隐藏 issuer 身份。作者总结的贡献包括：提出 HinToken 概念并形式化安全要求；给出 constant-size token 构造及 reader-hiding、issuer-hiding 扩展；设计用于 blinded public keys 合法性证明的 NIZK 替代方案；在 generic-group model (GGM) 下证明安全并评估实现性能（来源：正文，Section 1）。

### 1.1 Applications

作者给出三个应用场景来说明 designated-reader metadata bit 的作用。

Bot Protection 中，anonymous tokens 可替代 CAPTCHA 判断访问行为是否来自 human 或 bot。现有 Apple Private Access Tokens 支持 public verification，WIGC Private State Tokens 支持 private metadata；HinToken 试图同时支持这两点，让 issuer 能向指定网站传递 bot risk assessment 等信号（来源：正文，Section 1.1）。

Proof of Funds 中，issuer-hiding HinToken 可用于签证申请等资金证明场景。银行需要知道 reader 以确认证明用途，并确认账户余额超过指定金额；token 可传递用户信用或债务状态，同时用户不希望暴露资金所在银行，因此需要 issuer-hiding（来源：正文，Section 1.1）。

Content Delivery Networks (CDNs) 中，streaming media owner 作为 issuer，CDN servers 作为 readers。用户可以选择适合自己的 CDN server，而不向 issuer 暴露该选择，因此需要 reader-hiding；metadata bit 可传递 user credibility 或 category（来源：正文，Section 1.1）。

### 1.2 Technical Overview

直接方案是让每个 reader 与 issuer 共享 secret key，但这会带来复杂 key management，并阻碍 reader-hiding 和 issuer-hiding。作者改用 reader 自己的 public-secret key pair，由 issuer 使用 reader public key 加密 metadata bit。关键技术挑战是：ciphertext 必须 controlled-malleable，且 underlying plaintext 合法性容易证明，否则会影响 embedded bit 的 unforgeability 和 token unlinkability（来源：正文，Section 1.2）。

基本加密形式为 `(h, g^r, y^r h^s) ∈ G^3`，其中 `y` 是 reader public key，`s` 是 metadata bit，`h` 是随机 group element，`r` 是随机 scalar。该 ciphertext 可在 SPS-EQ 下 rerandomize 为 `(h^z, g^{rz}, y^{rz} h^{sz})`。为证明 plaintext 合法性，作者设计了基于 Σ-protocols 的 NIZK（来源：正文，Section 1.2；Figure 8）。

为支持 reader-hiding，用户使用 blinded public key：`(h, g^{rγ}, y^{rγ}h^s)` 可视为在 blinded key `y^γ` 和 help value `g^γ` 下得到的 ciphertext。用户还需证明 blinded public key 来自 issuer 接受的 reader public key set。作者使用 SPS-EQ 对 `(g, y)` 签名，再由用户随机化为 `(g^γ, y^γ)`，利用 SPS-EQ unforgeability 保证其对应合法 reader key（来源：正文，Section 1.2）。

issuer-hiding 使用类似思想：reader 定义可接受 issuer public key set，并对其中每个 issuer public key 签名；用户随机化具体 issuer public key 及其签名，reader/verifier 只验证随机化后的合法性，而不学习原始 issuer identity（来源：正文，Section 1.2）。

### 1.3 Related Work

作者将相关工作分为两类。第一类是 anonymous tokens with private metadata bit，包括 PMBT、ATHM、PVAT、NIAT 等。PMBT 和 ATHM 只支持 private verification，即 issuer 和 verifier 相同；PVAT 和 NIAT 支持 public verification，但这些方案都只允许 issuer 读取 embedded bit，因此无法自然达到 issuer-hiding（来源：正文，Section 1.3）。

第二类是 issuer-hiding anonymous credentials。已有方法通常让 verifier 定义 acceptable issuers set，并要求 user 证明 credential 来自集合成员，但多依赖 NIZK，开销较高；Delegatable Anonymous Credential (DAC) 可隐藏 delegation chain 中的 intermediate issuers，但 verifier 不能按需决定哪些 intermediate issuers 可接受或不可接受（来源：正文，Section 1.3）。

## 2. Preliminaries

本节给出后续构造所需的符号、假设和签名工具。论文使用 prime order cyclic groups、bilinear groups、pairing，并以向量形式表示 group/field elements。

### 2.1 Assumptions

作者定义了 Decisional Diffie-Hellman (DDH) assumption 和 Inverse Decisional Diffie-Hellman (Inv-DDH) assumption。DDH 用于证明 reader anonymity、private metadata bit 等不可区分性；Inv-DDH 用于 unlinkability 证明中的 hybrid argument（来源：正文，Section 2.1）。

### 2.2 Structure-Preserving Signatures of Equivalence Classes

SPS-EQ 用于对 group element vector 的 equivalence class 签名。它包含 KeyGen、Sign、ChgRep、Verify、VKey。ChgRep 是核心：给定 message vector `m` 及签名 `σ`，用户可用 scalar `µ` 将其随机化为 `m^µ` 及对应签名。本文依赖 SPS-EQ 的 correctness、EUF-CMA、class-hiding，以及 malicious keys 下的 perfect adaption of signatures（来源：正文，Section 2.2；Figure 1；Figure 2）。

### 2.3 Mercurial Signatures

Mercurial signatures 扩展 SPS-EQ，使 message、public key、secret key 都支持 equivalence relation，并增加 ConvertSK、ConvertPK、ConvertSig，从而能联合随机化 public key 和相应 signature。本文在 issuer-hiding 构造中使用该性质随机化 issuer public key 与 token signature，并依赖 original-hiding 等性质证明 issuer anonymity（来源：正文，Section 2.3）。

## 3. HinToken: Anonymous Tokens with Designated-Reader Metadata Bit

本节形式化 HinToken、reader-hiding HinToken 和 issuer-hiding HinToken，并给出安全定义。

### 3.1 Syntax

基本 HinToken 包含 Setup、IKeyGen、RKeyGen、Issue、Verify、Read。Issue 是用户与 issuer 的交互协议：用户输入 issuer public key 和 reader public key，issuer 输入 issuer secret key、相同 reader public key 和 metadata bit `s ∈ {0,1}`，用户得到 token。Verify 使用 issuer public key 公开验证 token；Read 使用 reader secret key 读取 metadata bit，输出 0、1 或 failure（来源：正文，Section 3.1）。

作者还把 one-round token issuance protocol 拆成 User0、Sign、User1：用户先生成 `pmsg`，issuer 返回 `psig`，用户最终生成 token。这一拆分也用于安全游戏定义（来源：正文，Section 3.1）。

Reader-Hiding HinToken 修改 Issue：用户输入 issuer public key、issuer 接受的 reader public key set `R` 和目标 reader public key；issuer 只输入 `R` 和 metadata bit。目标是让 issuer 和其他 verifiers 不知道用户指定的 reader（来源：正文，Section 3.1）。

Issuer-Hiding HinToken 修改 Issue、Verify、Read：reader 定义 acceptable issuer public key set `I`，Issue 输出 token 和 auxiliary information `aux`，Verify/Read 使用 `I` 与 `(t, aux)`，从而隐藏具体 issuer identity（来源：正文，Section 3.1）。

### 3.2 Security Definitions

作者要求 HinToken 满足 one-more unforgeability、unlinkability 和 privacy of metadata bit；reader-hiding 还要求 reader anonymity；issuer-hiding 还要求 issuer anonymity。

One-more unforgeability 要求 adversary 对每个 metadata bit 最多请求 `n` 次 signing oracle，不能生成 `n+1` 个不同且 valid、并能被指定 reader 读出同一 bit 的 tokens（来源：Figure 3）。

Unlinkability 定义为 2-unlinkability。因为 metadata bit 只有一位，adversary 可把 issuance executions 分为两个 subset，并通过读取 challenge token 的 bit 将 token 关联到某个 subset，因此随机猜测上界从一般形式调整为 `2/m`（来源：Figure 4；正文，Section 3.2）。

Privacy of metadata bit 要求 unspecified reader，包括 user，不能区分 challenge token 中的 metadata bit 是 0 还是 1。游戏类似 CCA1：一旦 challenge 生成，adversary 不再能访问 ORead（来源：Figure 5）。

Reader anonymity 要求即使 issuer 与除两个 honest readers 之外的其他 readers collude，也无法判断用户指定的是两个 honest readers 中哪一个。作者默认 issuer 不与所有 readers 串通，并在 Section 8.2 讨论 full collusion resistance（来源：Figure 6；正文，Section 3.2）。

Issuer anonymity 类似：即使 verifier/reader 与部分 issuers collude，也无法判断 token 来自两个 honest issuers 中哪一个；full collusion 情况也在 Section 8.2 讨论（来源：Figure 7；正文，Section 3.2）。

## 4. Basic Construction

基本构造 HinToken 的目标是：metadata bit 只能由用户指定且 issuer 接受的 reader 读取，同时 token 仍支持 public verification。作者指出 blind signatures 不适合，因为 ciphertext 由 issuer 加入 message；该情形更接近 NIBS，但 HinToken 需要用户指定 reader，因此天然是 interactive（来源：正文，Section 4）。

### 4.1 Embedding Metadata Bit

作者设计的加密方法类似 El Gamal。对 bit `s ∈ {0,1}`、generator `g1`、reader public key `y = g1^x`，ciphertext 为 `(h, g1^r, y^r h^s)`，其中 `h` 由用户选择，`r` 由 issuer 随机选择。reader 用 secret key `x` 计算 `h* = t3^{-x}t4`；若 `h*=1G` 读出 0，若 `h*=t2` 读出 1（来源：正文，Section 4.1）。

为防止 issuer 用非 0/1 plaintext 标记用户，issuer 必须证明 plaintext 合法。作者给出 NIZK system `Πv=(Prove,Vrfy)`，证明语言是存在 `(r,s) ∈ Zp × {0,1}` 使 `us=g1^r` 且 `vs=y^r h^s`。该 proof 类似 OR proof of Σ-protocols，并具备 special soundness 和 special honest verifier zero-knowledge（来源：Figure 8；正文，Section 4.1）。

### 4.2 Construction Details

Setup 生成 bilinear group `BG=(p,G1,G2,GT,e,g1,g2)`；IKeyGen 使用 SPS-EQ 对长度 `l=4` 的 message vector 生成 issuer key pair；RKeyGen 生成 reader secret `x` 和 public key `y=g1^x`（来源：正文，Section 4.2）。

Issue 中，用户采样 `h` 和随机化 scalar `z`，发送 `pmsg=(g1*,h)`；issuer 生成 ciphertext components `us,vs`、NIZK proof `πv`，并用 SPS-EQ 对 `(g1*,h,us,vs)` 签名。用户验证 proof 和 signature 后，用 `EQ.ChgRep` 将 message/signature 随机化，得到 token（来源：正文，Section 4.2）。

Verify 检查 token message 第一项为 `g1` 且 SPS-EQ signature 有效；Read 先 Verify，再用 reader secret key 解密 bit。有效 token 的 message vector 形如 `(g1,h^z,g1^{rz},y^{rz}h^{sz})`，因此 correctness 来自加密正确性和 SPS-EQ correctness（来源：正文，Section 4.2）。

### 4.3 Security

作者在 Appendix A 证明基本 HinToken 的三个性质：若 SPS-EQ 满足 EUF-CMA，则 HinToken one-more unforgeable；若 `Πv` 有 special soundness、SPS-EQ 在 malicious keys 下 perfect adaption，且 G1 中 Inv-DDH 成立，则 HinToken unlinkable；若 `Πv` 有 special honest verifier zero-knowledge、SPS-EQ 满足 EUF-CMA，且 G1 中 DDH 成立，则 HinToken 提供 private metadata bit（来源：正文，Section 4.3）。

## 5. Reader-Hiding Construction

HinToken-R 在基本 HinToken 上隐藏用户指定 reader。核心思想是让用户向 issuer 提供 blinded public key，使 issuer 在不知道真实 reader identity 的情况下加密 metadata bit。

### 5.1 Generating Authenticated Set

假设 issuer 接受的 reader public keys 为 `(y1,...,yq)`。issuer 使用第二个 SPS-EQ key pair `IKeyGen2`，对每个 `(g1, yi)` 签名，生成 authenticated set `R={(yi,σi)}`。该 set 可在系统初始化时发布，也可由 issuer 后续更新（来源：正文，Section 5.1）。

### 5.2 Construction Details

用户选择目标 reader key `yj` 及其签名 `σj`，先验证 `(g1,yj)` 的签名，再采样 `γ` 并用 SPS-EQ 将 `(g1,yj,σj)` 随机化为 `(g*,y*,σj*)`。issuer 只看到 blinded pair `(g*,y*)` 及其合法签名，无法直接识别 reader；随后 issuer 使用 `(g*,y*)` 生成 ciphertext 和 NIZK proof，并对 token message 签名（来源：正文，Section 5.2）。

HinToken-R 的 Setup、IKeyGen、RKeyGen、Verify、Read 与基本构造相同。作者在 Appendix B 证明 HinToken-R 继承 one-more unforgeability、unlinkability、private metadata bit，并在 SPS-EQ perfect adaption 和 DDH 下满足 reader anonymity（来源：正文，Section 5.2；Appendix B）。

## 6. Issuer-Hiding Construction

HinToken-I 目标是隐藏 token 的 issuer identity。用户在 presentation 前随机化 issuer public key 和 token signature，使 verifier/reader 只知道 token 来自 acceptable issuer set 中某个成员。

### 6.1 Generating Authenticated Set

reader 定义 acceptable issuer public keys `(pk1,...,pkq)`，并用 `RKeyGen2` 生成一个 SPS-EQ key pair，对每个 issuer public key `pki` 签名，形成 `I={(pki,σi)}`。该 set 由 reader 发布，供用户证明 blinded issuer key 的合法性（来源：正文，Section 6.1）。

### 6.2 Construction Details

用户先通过基本 HinToken Issue 从 issuer 得到 token，然后验证目标 issuer public key `pkj` 在 reader 发布的 set `I` 中。用户采样 `ρ`，使用 mercurial signature 的 `ConvertSig` 将 token signature 转换为对 randomized public key `pkj*` 有效的签名，并用 SPS-EQ 的 `ChgRep` 随机化 reader 对 `pkj` 的集合签名，输出 token 和 `aux=(pkj*,σj*)`（来源：正文，Section 6.2）。

Verify 检查 `pkj*` 在 acceptable issuer set 的随机化签名有效，并检查 token signature 对 `pkj*` 有效；Read 在 Verify 后用 reader secret key 解密 metadata bit。该构造的一个代价是 one-more unforgeability 降级为 Kreuter et al. 定义中的形式，而不是本文 Definition 14 的强版本；作者认为若恢复强版本会显著增加开销（来源：正文，Section 6.2）。

作者在 Appendix C 证明 HinToken-I 的 one-more unforgeability、unlinkability、private metadata bit 和 issuer anonymity。issuer anonymity 依赖 mercurial signature 的 original-hiding 以及 SPS-EQ 在 malicious keys 下的 perfect adaption（来源：Appendix C）。

## 7. Evaluation

作者从 theoretical complexity 和 implementation performance 两方面评估 HinToken 及扩展方案。

理论复杂度方面，HinToken 与 PMBT、ATHM、PVAT、NIAT 一样具有 constant computational and communication costs。HinToken 的 IKeyGen 为 4E，RKeyGen 为 1E，Issue 为 30E+7P，Verify and Read 为 1E+7P，Issue 通信为 7G+5Zp，token size 为 7G；相比之下，PMBT/ATHM token size 为 2G+1Zp，PVAT 为 3G+5Zp，NIAT 为 5G。作者指出 HinToken 是表中唯一支持 user-specified readers 且可扩展到 issuer-hiding 的方案（来源：Table 1）。

实现方面，作者用 pure Rust stable 1.88.0 实现方案，使用 pairing-friendly curve Bls12-381；PMBT 和 ATHM 使用作者提供的 curve25519-dalek 实现。所有 benchmark 在 Apple M4 Pro chip、24 GB RAM laptop 上运行（来源：正文，Section 7）。

Table 2 显示，HinToken 的 IKeyGen 为 1057.6 µs，RKeyGen 为 59.1 µs，User0 为 123.2 µs，Sign 为 1269.5 µs，User1 为 1170.6 µs，Verify 为 2729.8 µs，Read 为 53.6 µs，token size 为 1008 B。HinToken-R 的主要额外开销来自 reader set `R` 上 SPS-EQ signature 的 ChgRep 和 Verify，Sign 增至 3795.4 µs；HinToken-I 的主要额外开销来自 issuer set `I` 上 SPS-EQ signature 的 ChgRep 和 Verify，User1 增至 3363.5 µs。HinToken-R 和 HinToken-I 的 token size 均为 1008 B（来源：Table 2）。

作者承认 HinToken 性能最差，主要原因是 Bls12-381 的 group exponentiation 慢于 curve25519-dalek，且 SPS-EQ 使用 pairing；但作者认为其提供的 designated-reader、reader-hiding、issuer-hiding 功能是已有比较方案不具备的，时间开销在实践中仍可接受（来源：正文，Section 7；Table 2）。

## 8. Other Extensions and Discussion

本节讨论 double-hiding、full collusion 下的 stronger privacy，以及多 bit metadata 的扩展风险。

### 8.1 Double-Hiding Constructions

HinToken-R 不能直接组合 Section 6 的 HinToken-I，因为 Section 6 中的 acceptable issuer set `I` 会暴露 reader identity。作者提出 HinToken-RI：仍使用 mercurial signatures 随机化 issuer public key 和 token，但改用 NIZK 证明 blinded issuer public key 来自 acceptable issuer set `I`。该 NIZK 语言 `LI` 证明存在 `pkj ∈ I` 和 `ρ` 使 `pkj*=pkj^ρ`（来源：正文，Section 8.1）。

作者进一步把证明拆成三部分：one-hot vector 表明选择了集合中一个 issuer；证明存在 randomness `ρ` 使 `u=ρ·b`；对每个 key component 证明 `Xjk*=Xu_k`。其 NIZK 基于 Bulletproofs，细节放在 Appendix D（来源：正文，Section 8.1；Appendix D）。

### 8.2 HinToken with Stronger Privacy

Section 5 和 Section 6 的 reader/issuer anonymity 都基于非全员串通假设：恶意 issuer 不会与所有 readers 串通，恶意 reader 不会与所有 issuers 串通。作者认为该假设现实中合理，因为需要联系所有参与方，容易被发现并损害声誉（来源：正文，Section 8.2）。

若发生全员串通，HinToken-R 和 HinToken-I 会退化为基本 HinToken，但仍满足 Definition 15 的 unlinkability，因为 unlinkability game 已允许 adversary 同时看到 issuer 侧的 `pmsg` 和 reader 侧的 token `t`（来源：正文，Section 8.2）。

作者也讨论 collusion-resistant 版本。对 HinToken-R，问题在于 blinded reader key `y_j^γ` 仍会被持有对应 secret key 的 adversary 识别；作者引入额外随机 `w`，构造新的 `pmsg`，并让 issuer 证明 `us,vs` 使用同一 randomness，再签两个 SPS-EQ signatures 以支持正确读取。对 HinToken-I，作者借鉴 Griffy et al. 的 stronger privacy mercurial signatures，使 public key 的每个元素在 distinct generator 上正确生成，从而提升 full-collusion privacy（来源：正文，Section 8.2）。

### 8.3 Discussion

作者指出另一种同时支持 reader-hiding 和 issuer-hiding 的方法是引入 reader 信任的 root authority，由该 authority 认证 issuer set `I`，从而不暴露 reader identity；该方案可扩展为类似 PKI 的 hierarchical structure，并可借鉴 DACs 的思想（来源：正文，Section 8.3）。

作者还说明 HinToken 相比 PMBT、NIAT 等方案更容易扩展到 multiple metadata bits，从而支持更细粒度 user categorization。但 metadata bits 数量必须谨慎选择，因为更多 bit 会进一步划分用户集合并增加破坏 unlinkability 的风险（来源：正文，Section 8.3）。

## Ethical Considerations

作者分析了方案对 stakeholders 的潜在影响。在 bot protection 中，HinToken 可帮助 web server 根据 issuer 传递的隐藏信号采取行动，但也可能增加用户对 unlinkability 的担忧；作者通过将 metadata 限制为 single bit 并提供形式化证明来降低风险。在 proof of funds 场景中，issuer-hiding 可保护用户不暴露资金所在银行，但会增加 reader 的审计负担。作者认为 reader-hiding 与 issuer-hiding 提供更强 anonymity，同时 issuer/readers 仍可独立公开声明接受的 readers/issuers 集合，以降低匿名性被滥用的风险（来源：Ethical Considerations）。

## Open Science

作者遵循 USENIX Security 的 open science policy，并声明已发布源码，DOI 为 `10.5281/zenodo.17946122`（来源：Open Science）。

## Appendix A. Security Proofs for HinToken

Appendix A 给出基本 HinToken 的安全证明。Theorem 1 通过把成功伪造 token 的 adversary 归约为 SPS-EQ 的 EUF-CMA adversary，证明 one-more unforgeability。Theorem 2 通过 hybrid argument、NIZK special soundness、SPS-EQ perfect adaption 和 Inv-DDH 证明 unlinkability。Theorem 3 通过 NIZK simulator、SPS-EQ unforgeability 和 DDH 证明 private metadata bit（来源：Appendix A）。

## Appendix B. Security Proofs for HinToken-R

Appendix B 说明 reader-hiding 版本的安全游戏相对基本版需要加入 set `R` 和合法 reader key 检查。Theorem 4、5、6 分别对应 one-more unforgeability、unlinkability 和 private metadata bit；Theorem 7 证明 reader anonymity，核心 hybrid 是把随机化后的 `y*` 替换为随机 group element，若 adversary 能区分则破坏 DDH（来源：Appendix B）。

## Appendix C. Security Proofs for HinToken-I

Appendix C 说明 issuer-hiding 版本的安全游戏改为使用 acceptable issuer set `I`，并修改 one-more unforgeability 的 winning condition，使其降级为已有工作中的定义。Theorem 8 到 Theorem 11 分别证明 one-more unforgeability、unlinkability、private metadata bit 和 issuer anonymity。issuer anonymity 的证明通过 hybrid 将 randomized issuer public key 与 signature 替换为 original-hiding mercurial signature 产生的随机形式（来源：Appendix C）。

## Appendix D. NIZK of Blinded Key Legitimacy

Appendix D 给出 Section 8.1 中 blinded issuer key 合法性 NIZK 的实现思路，基于 Bulletproofs 和 Fiat-Shamir transformation。证明目标是用户知道集合中某个 issuer public key `pkj` 和 scalar `ρ`，使 blinded key `pkj*=pkj^ρ`（来源：Appendix D）。

### D.1 Proof for One-Hot Vector

作者使用 generalized Pedersen commitment 承诺 one-hot vector `b`，并构造多项式 `l(x)`、`r(x)`，通过 polynomial identity check 和 inner product argument 证明 `b` 确实只在一个位置为 1（来源：Figure 9；Appendix D.1）。

### D.2 Proof of Randomness

该部分证明存在同一个 randomness `ρ` 使 `u=ρ·b`。作者将其转化为证明 `g*=g1^ρ` 与 `cu=cb^ρ` 共享指数，使用 Chaum-Pedersen Σ-protocol 的变体（来源：Figure 10；Appendix D.2）。

### D.3 Inner Product Argument

该部分证明每个 issuer key component 满足 `Xjk*=Xu_k`。作者指出原始 Bulletproofs inner product protocol 会泄露 one-hot vector 非零位置，因此用随机 blinding 隐藏中间 inner product values，并在最后用 Chaum-Pedersen 变体证明最终承诺共享同一 scalar（来源：Appendix D.3）。