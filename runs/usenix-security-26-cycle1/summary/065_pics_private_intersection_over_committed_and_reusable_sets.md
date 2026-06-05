## 总体概括

这篇文章的大致领域是 Private Set Intersection (PSI) 与 secure multi-party computation (MPC)。它要解决的问题是：现有 maliciously secure PSI 只保证单次执行中输入被某个输入解释，但不能阻止同一方在多次 PSI session 中使用不一致的集合，从而在 Apple CSAM detection、private contact discovery、password breach detection、California Delete Act 等场景中造成歧视、额外信息泄露或审计困难。

作者提出 Private Intersection over Committed Sets (PICS)：双方先在 Committing Phase 对各自集合做 succinct commitment，之后可在多个 Intersection Phase 中运行 PSI，并约束输入与先前 commitment 一致。PICS 在 receiver 侧实现 strong input consistency，即 receiver 必须使用完整 committed set；在 sender 侧实现 weak input consistency，即 sender 不能注入未 committed 的新元素，但可以使用 committed set 的子集。

技术上，PICS 基于 state-of-the-art maliciously secure VOLE-PSI，并只对少数“implicit commitment”消息做一致性证明，而不是用通用 GMW commit-and-prove 证明每条消息。Receiver 侧使用 FRI-based polynomial commitment 绑定 OKVS encoding；sender 侧使用 Merkle commitment 与去随机化技巧验证输出元素来自 committed set。实现使用 Rust，承诺大小每方仅 32 bytes；相比 VOLE-PSI，在集合大小 `2^16` 到 `2^24` 时通信开销为 `1.57-2.04x`，端到端运行时间开销为 `1.22-1.98x`（来源：Abstract；Table 1；Figure 4）。

## 1. Introduction

论文指出 PSI 允许双方在不泄露交集以外信息的情况下计算集合交集，已用于 DNA testing、human genome testing、password breach detection、mobile private contact discovery、online advertising measurement 等场景。虽然近年的 VOLE-PSI 等 maliciously secure PSI 非常高效，但标准 malicious security 允许恶意方在不同执行中自由选择输入，这在需要“同一服务器对大量用户重复运行 PSI”的应用中会产生严重问题。

作者用两个方向说明风险：malicious receiver 可以在 Apple CSAM detection 或 contact discovery 中为不同用户注入不同元素；malicious sender 可以在 password breach detection 中注入特定未泄露密码，结合外部观察推断用户行为。核心问题被表述为：如何在多次 PSI execution 中强制 input consistency，同时保持 concrete efficiency。

### 1.1 Our Framework

PICS 包含两个阶段：

Committing Phase：sender 与 receiver 分别对自己的输入集合做公开、succinct commitment。

Intersection Phase：双方在 committed input sets 上运行 maliciously secure PSI，并保证双方不能向 committed set 注入新元素；只有 receiver 得到交集输出。

作者强调 Committing Phase 通常是每方一次性 setup，之后可与多个 counter-party 重复执行 Intersection Phase。框架目标主要是防止注入新元素；协议进一步在 receiver 侧达到更强保证，即 receiver 必须使用 exact committed set。

### 1.2 Our Contributions

论文贡献包括：

提出 PICS 框架，用 committed and reusable sets 约束多次 PSI execution 的输入一致性。

给出基于 VOLE-PSI 与 FRI-based proof systems 的高效实例化，保持 black-box use of cryptography，receiver 侧 strong consistency，sender 侧 weak consistency，并保持底层 PSI 的 round complexity；相比底层 VOLE-PSI 只引入 polylogarithmic computational overhead（来源：正文，Section 1.2）。

实现协议并评估：每方 commitment size 为 32 bytes；在 `2^16-2^24` 集合大小下，PICS 相比 VOLE-PSI 的通信开销为 `1.57-2.04x`，LAN/WAN 下端到端运行时间开销为 `1.22-1.98x`（来源：正文，Section 1.2；Table 1；Figure 4）。

与 Authorized PSI [35]、client-server PSI [66,67] 比较，强调这些工作只部分解决问题或具有 trusted third party、单边 consistency、线性 commitment、较重公钥操作等限制。

### 1.3 Example Applications

Apple’s PSI Protocol：Apple 2021 年 CSAM detection 使用 fuzzy PSI 将已知 CSAM image dataset 与 iCloud Photos 用户内容比较。风险是 Apple 作为 receiver 可对不同用户注入任意数据。PICS 可防止 malicious receiver 任意改变 committed CSAM dataset。

Private Mobile Contact Discovery：messaging app provider 可作为 receiver 通过 PSI 找出新用户通讯录中已注册联系人。若 provider 注入与用户区域码相关的小空间号码，可推断更多联系人信息；PICS 防止 receiver 注入未 committed 元素。

Password Breach Detection：浏览器或服务商作为 sender 持有 breached passwords。若恶意 sender 注入针对用户定制的未泄露密码，并观察用户是否更改密码，就可能推断用户当前密码；PICS 通过 sender-side consistency 防止注入未 committed 密码。

California Delete Act：中心删除平台可作为 PSI sender，data brokers 作为 receivers，以私密方式确定需要删除的消费者记录。PICS 的轻量 set commitment、快速 committing time 与审计 snapshot 能支持这类法规部署。作者估计在 California 约 4000 万人口规模下，双方在 AWS instance 上计算 set commitments 少于 5 分钟（来源：正文，Section 1.3）。

### 1.4 Our Techniques

作者认为直接用通用 commit-and-prove GMW paradigm 为每条 PSI 消息附加 ZK proof 虽然理论可行，但会对 cryptographic operations 做 non-black-box proof，导致不可接受的计算开销。因此 PICS 的策略是识别 VOLE-PSI 中真正绑定输入的少数消息，即 implicit commitments，只证明这些 implicit commitments 与 Committing Phase 的 explicit commitments 一致。

#### 1.4.1 Starting Idea

maliciously secure PSI 本身已经保证：若协议成功结束，恶意方消息必须能被解释为某个输入下的诚实执行。因此，额外证明每条消息诚实计算是冗余的。PICS 只需要证明“绑定整个输入”的关键消息与 initial commitment 一致，其余一致性由底层 PSI 的 malicious security 承担。

#### 1.4.2 Overview of VOLE-PSI [64]

VOLE-PSI 主要流程如下：

双方先运行 VOLE，sender 得到标量 `Δ` 与向量 `B`，receiver 得到向量 `(A, C)`，满足 `C = Δ · A + B`。

Receiver 将其输入集合编码为 OKVS `P`，发送 `A' = A + P` 给 sender。

Sender 用 `Δ`、`B` 和 `A'` 计算每个 sender 元素 `x_i` 对应的 `t_i`，并发送 `H(x_i || t_i)`。

Receiver 用自己的 `A, C, P` 计算交集。若 `x_i` 属于 receiver set，则 OKVS 线性关系让 receiver 能重构相同 `t_i`；否则需要猜测 `Δ`，计算上不可行。

这一部分为后续 PICS 指出：receiver 的输入绑定消息是 `A'`，sender 的输入绑定消息是最终哈希列表。

#### 1.4.3 Consistency of Receiver’s Inputs

Receiver 侧的 implicit commitment 是 `A' = A + P`，其中 `P` 是 receiver input 的 OKVS encoding。作者让 receiver 在 Committing Phase 直接对 `P` 做 FRI-based polynomial commitment。Intersection Phase 中，sender 随机选择 evaluation point `r`，要求 receiver 打开 `P(r)` 并发送 `C(r)`，sender 检查：

`A'(r) = Δ^{-1} · (C(r) - B(r)) + P(r)`

若 receiver 构造的 `A'` 与 committed `P` 不一致，则除非破坏 VOLE security 或 Schwartz-Zippel 随机点碰巧通过，否则检查失败。为避免多次 opening 泄露 `P`，receiver 在 commitment 前将随机向量 `Q` padding 到 `P` 后，形成 `P' = P || Q`；为支持 `M` 次 intersection，随机性长度为 `c · M`，其中 `c` 是 FRI 参数（来源：正文，Section 1.4.3；Section 4.1.1）。

#### 1.4.4 Consistency of Sender’s Inputs

Sender 侧只要求 weak consistency：receiver 只需验证输出元素确实来自 sender 的 initial commitment。因此 sender 在 Committing Phase 对 `H'(x_i || r_i)` 列表做 Merkle commitment；Intersection Phase 后，对每个元素附加 `m_i = H'(x_i || t_i) + r_i`。若某元素在交集中，receiver 知道 `x_i || t_i`，可恢复 `r_i` 并验证 `H'(x_i || r_i)` 是否在 Merkle commitment 中。非交集元素的 `r_i` 被 `H'(x_i || t_i)` 掩蔽，保持隐藏性。

该方法不强制 sender 使用整个 committed set；错误或省略某些 committed 元素只会让它们不出现在输出中，因此达到“不能注入新元素、但可使用子集”的 weak sender-side input consistency。

## 2. Preliminaries

### 2.1 Notation

论文定义安全参数 `λ`、统计安全参数 `κ`、向量记号、集合 `[n]`，并说明如何将向量编码为多项式：对向量 `A = (a_1,...,a_n)`，构造次数小于 `n` 的多项式 `A(·)`，使其在第 `n` 个单位根 `ω_i` 上满足 `A(ω_i)=a_i`。该编码支撑后续 polynomial commitment。

### 2.2 Oblivious Key-Value Stores (OKVS)

OKVS 用于将 key-value pairs 编码成向量 `P`，支持 `Encode` 与 `Decode`。它需满足 correctness 与 obliviousness。PICS 还要求 `Decode` 对 `P` 线性，且 `P` 是 field elements 向量；多种现有 OKVS 构造满足这些条件。

### 2.3 Secure Multi-Party Computation

论文采用 real-ideal paradigm 定义 malicious security with abort。PICS 和 VOLE 都被表述为 ideal functionalities，再证明真实协议能安全实现它们。

### 2.4 Vector Oblivious Linear Evaluation

VOLE 功能中 sender 得到 `Δ, B`，receiver 得到 `A, C`，满足 `C = ΔA + B`。论文用 `FVOLE` ideal functionality 描述不同腐化情况下的输出生成方式（来源：Figure 1）。PICS 的 receiver consistency check 正是利用该线性相关性。

### 2.5 Polynomial Commitment Schemes

Polynomial commitment 支持对多项式 commit，并在任意点打开证明。论文需要 correctness、polynomial binding 与 hiding。实现采用 FRI-based polynomial commitment；作者说明根据 future openings 数量添加随机 padding，使 commitment 在多次打开时仍隐藏原始 OKVS vector。

## 3. Defining Private Intersection over Committed Sets (PICS)

PICS 的 formal definition 工作在 receiver-side bounded intersection model：receiver 在 Committing Phase 指定未来最多执行 `MRec` 次 Intersection Phase。该限制简化协议与分析，Section 4.3 再说明如何扩展到 unbounded intersections。

`FPICS` ideal functionality 包含：

Committing Phase：sender 提交 `(X, idSen)`，receiver 提交 `(Y, idRec, MRec)`，TTP 存储首次出现的 commitment 信息并初始化 receiver counter。

Intersection Phase：receiver 请求指定 sender/receiver id 的交集，TTP 检查 `cntRec < MRec`；sender 可接受并提交 `X'` 或 abort；若通过集合大小检查，则 receiver 得到 `X ∩ X' ∩ Y ∩ Y'`，双方得到集合大小与 `MRec`，counter 加一（来源：Figure 2）。

该定义允许双方选择 committed set 的子集，因此一般只禁止注入新元素。作者指出其具体协议在 receiver 侧更强，即强制 `Y'=Y`；sender 侧是否也能高效强制 `X'=X` 被列为 open question。

## 4. Constructing Private Intersection over Committed Sets (PICS)

### 4.1 Main Ideas

PICS 将 Committing Phase 中的 explicit commitments 与 VOLE-PSI 中自然出现的 implicit commitments 连接起来。核心目标是高效证明二者一致，同时不改动底层 VOLE-PSI 的主体结构。

#### 4.1.1 Receiver

Receiver 的输入绑定消息是 `A' = A + P`。在 Committing Phase，receiver 对 OKVS encoding `P` 做 FRI polynomial commitment；在 Intersection Phase，sender 在随机点 `r` 检查 `A'(r)`、`B(r)`、`C(r)`、`P(r)` 是否满足 VOLE 线性关系。若 receiver 试图发送不一致的 `A'` 或伪造 `C(r)`，就可从等式中推出 `Δ`，这将违反 VOLE security；或者依赖 Schwartz-Zippel 小概率事件。

为隐藏 `P`，receiver 对 `P' = P || Q` commit，其中 `Q` 是长度 `c · M` 的随机向量。相应 VOLE instance 长度也增加 `c · M`，但最终 PSI 只使用前 `|P|` 个 VOLE 输出。

#### 4.1.2 Sender

Sender 在 Committing Phase 生成随机 `r_i`，对 `L = (H'(x_1||r_1),...,H'(x_m||r_m))` 做 Merkle commitment。Intersection Phase 中，sender 发送 VOLE-PSI 所需的 `Z={H(x_i||t_i)}`，并额外发送 `Z'={H'(x_i||t_i)+r_i}` 与 `L`。Receiver 对交集候选元素恢复 `r_i`，验证对应叶子在 Merkle root 下。

这只证明 receiver 输出的元素属于 sender committed set，因此 sender 可省略 committed 元素，形成 weak input consistency。

### 4.2 Our Construction

正式协议使用 field `F`、random oracles `H, H', H_F`、OKVS、FRI-based polynomial commitment、VOLE、Merkle commitment 与向量到多项式转换 `Vec2Poly`。协议图示给出 sender committing、receiver committing 与 intersection 三部分（来源：Figure 3）。

Sender Committing Phase：随机打乱 `X`，采样 `r_i`，计算 `L=(H'(x_i||r_i))` 的 Merkle root `R` 并广播。

Receiver Committing Phase：随机打乱 `Y`，计算 `P = Encode({(y,H_F(y)) | y ∈ Y})`；采样 `Q`，构造 `P'=P||Q`；将 `P'` 编码为多项式并做 FRI commitment，广播 `σ_{P'(·)}`；本地 counter 置 0。

Intersection Phase：双方运行扩展长度 VOLE；receiver 发送 `A'=A+P'`；sender 随机挑战 `r`，receiver 打开 `P'(r)` 并发送 `C(r)`；sender 验证 PCS opening 与 VOLE 线性等式。通过后，sender 继续 VOLE-PSI 并发送额外 consistency 信息；receiver 验证 sender Merkle commitment 并输出交集（来源：Figure 3）。

Theorem 1 声明该协议在 `FVOLE`-hybrid model 中实现 Definition 4 的 PICS，抵抗 malicious adversaries。复杂度方面，Committing Phase 通信为 `O(λ)`；Intersection Phase 通信为 `O(λ · (m+n+MRec))`。Sender 计算复杂度为 Committing Phase `O(m)`、Intersection Phase `O(m+(n+MRec)log(n+MRec))`；receiver 为 Committing Phase `O((n+MRec)log(n+MRec))`、Intersection Phase `O((n+MRec)log(n+MRec)+m)`（来源：正文，Section 4.2）。

### 4.3 Extensions

Unbounded Intersections：若 receiver 的 `M` 次打开即将耗尽，可生成支持 `M'` 次的新 commitment，并用 standard ZK techniques 证明新旧 commitment 一致；该成本可在 `M'` 次 intersection 上摊销。

Updating Sets：若一方要从 `X` 更新到 `X'`，可生成新 commitment，并用 ZK 证明集合添加或删除关系，例如 `X ⊆ X'`。该成本同样可在多次 intersection 上摊销。

Set Membership Verification：对于 California Delete Act 等场景，若 sender 侧 public commitment 是 Merkle commitment，用户可通过 Merkle path 验证自己的条目是否包含在 committed set 中。这为 transparency 与审计提供低成本机制。

## 5. Implementation and Evaluation

论文用 Rust 实现 PICS，并报告协议性能。

### 5.1 Implementation Details

参数选择为 computational security parameter `λ=128`、statistical security parameter `κ=40`。plain PSI 基于 VOLE-PSI 框架，但使用更新的 VOLE [71] 与 OKVS [17] 构造。为兼容 FRI polynomial commitment，有限域使用 STARK-252（来源：正文，Section 5.1）。

VOLE 参数基于 prime field 上 regular noise distribution 的 primal LPN assumption，并用 Liu et al. [52] 的脚本计算 128-bit security 参数，考虑 Pooled Gauss、statistical decoding、information set decoding 与 algebraic attack（来源：正文，Section 5.1）。

OKVS 使用 Random Band matrices (RB-OKVS)，并改成 binned version 支持并行。OKVS rate 设为 2，即协议描述中的 `n'=2n`；band-width 设为 80，对应 `2^-40` statistical failure probability（来源：正文，Section 5.1）。

FRI polynomial commitment 基于 lambdaworks library 重写，并在 FFT、folding、Merkle tree 构建中支持 multi-threading。FRI blowup factor `c=2`，并按 ethSTARK documentation 选择达到 128-bit soundness security 的参数（来源：正文，Section 5.1）。

### 5.2 Experimental Results

实验在 Amazon AWS `c5a.16xlarge` instances 上运行，计算用 32 cores 并行，通信顺序执行。网络用 Linux `tc` 模拟：LAN 设置为 `0.1ms RTT` 与 `20Gbps bandwidth`；WAN 设置遵循 [35]，为 `80ms RTT`，带宽分别为 `200Mbps`、`50Mbps`、`5Mbps`。所有实验 sender 与 receiver set size 相同（来源：正文，Section 5.2）。

与 plain maliciously secure VOLE-PSI 比较：PICS 的每方 Committing Phase 只发送 32 bytes commitment。OKVS 计算从 VOLE-PSI 的 Intersection Phase 移到 PICS 的 Committing Phase。总体上，PICS 通信开销是 VOLE-PSI 的 `1.57-2.04x`，端到端运行时间开销是 `1.22-1.98x`（来源：正文，Section 5.2；Table 1；Figure 4）。

Table 1 给出主要数值。例如 set size `2^24` 时，VOLE-PSI total communication 为 `991 MB`、LAN runtime `140 s`、5Mbps runtime `1,798 s`；PICS total communication 为 `2,020 MB`、LAN runtime `219 s`、5Mbps runtime `3,567 s`（来源：Table 1）。

与 [35] receiver input consistency 比较：[35] 是 Authorized PSI，需要 trusted Judge 授权 receiver inputs，只保证 malicious receiver 与 semi-honest sender 场景。PICS 不需要 Judge，且双边 input consistency。set size `2^24` 时，PICS total communication `2,020 MB`，低于 [35] 的 `2,304 MB`；PICS LAN runtime `219 s`，快于 [35] 的 `549 s`；5Mbps WAN 下 PICS `3,567 s`，快于 [35] 的 `4,235 s`。作者概括为 PICS 在 `2^24` 时通信减少 `1.14x`，LAN 快 `2.51x`，5Mbps WAN 快 `1.19x`（来源：Table 1；Figure 5；正文，Section 5.2）。

与 [66] sender input consistency 比较：[66] 是 client-server PSI，server/sender 发布可复用线性大小 encoding。PICS commitment 是 `O(1)`，而 [66] 是 `O(n)`。Intersection Phase 中，PICS 计算加速 `16-60x`，通信减少 `157-357x`；端到端运行时间快 `13-326x`（来源：正文，Section 5.2；Table 1；Figure 5）。

与 [67] receiver input consistency 比较：[67] 是 concurrent work，基于 committed vector oblivious linear evaluation (C-VOLE)，需要对底层 LPN-based VOLE 做 non-black-box use，commitment 随 receiver set size 线性增长。PICS 对底层 VOLE protocol agnostic，并提供 succinct commitments。Table 1 显示 [67] 在若干规模上运行时间很低，例如 `2^24` LAN runtime 为 `29.0 s`、total communication `530 MB`，但它只实现 receiver-side input consistency；PICS 则同时提供 sender 与 receiver 侧 consistency（来源：Table 1；正文，Section 5.2）。

## 6. Related Work

论文将相关工作分为 PSI、Authorized PSI 与 Client-Server PSI。

PSI 方向包括 Diffie-Hellman、RSA、garbled circuits、FHE、OT、VOLE 等技术路线。作者指出，即使 maliciously secure PSI 也不能解决跨多次执行的 input inconsistency。

Authorized PSI 通过 trusted third party 或 authorization authority 证明输入合法，例如 certified sets、APSI、Partial APSI 等。但这些工作依赖第三方访问或授权集合，并常需要 Diffie-Hellman-based OPRF、homomorphic encryption、bilinear pairings 等较重公钥操作。PICS 将 validation 与 intersection 分离，并用 succinct commitment 连接两者；若需要 trusted party，也只需对 succinct commitment 签名。

Client-Server PSI 中，[66] 通过 server 发布一次性线性大小 encoding 实现 sender-side input consistency；并发工作 [11,67] 实现 receiver-side input consistency。但这些工作只提供单边 consistency，而 PICS 提供双边 consistency；[11] 还依赖大量 public-key operations 且安全定义较弱。

## Ethical Considerations

作者强调 PSI 广泛应用于工业场景，但资源更强的一方，例如 service provider，可能通过多次 session 使用不一致集合来获取额外用户信息。PICS 可缓解 Apple CSAM、California Delete Act、private contact discovery 等场景的风险。

论文也明确说明 PICS 不能保证 committed sets 本身的语义合法性。例如 Apple 初始 committed CSAM dataset 是否只包含 CSAM images，协议本身无法保证；实际部署仍需要政府、非营利第三方等审计机制。在 private contact discovery 与 California Delete Act 中，作者建议结合 rate-limiting 等机制。作者还将 strong sender-side input consistency 留作开放问题（来源：Ethical Considerations）。

## Open Science

论文 artifact 包括协议源码与生成 synthetic data 的代码。作者说明代码可通过 Zenodo record 获取：`https://zenodo.org/records/17958838`（来源：Open Science）。

## Appendix A. Proof of Theorem 1

附录证明 Theorem 1，即 Figure 3 中协议在 `FVOLE`-hybrid model 中安全实现 PICS。证明分别处理 corrupt sender 与 corrupt receiver。

对 corrupt sender，模拟器利用 polynomial commitment hiding simulator 生成 receiver commitment，并从 sender 的 Merkle root 与 random oracle queries 中抽取 sender committed set。通过一系列 hybrids，证明模拟 transcript 与真实执行不可区分；关键点是 `A+P` 对 `P` 有 one-time-pad 式隐藏，且 polynomial commitment 的 hiding 支持模拟 opening。

对 corrupt receiver，模拟器从 receiver 的 polynomial commitment binding extractor 中抽取 `P'` 与对应 receiver set，并检查 Intersection Phase 中 `A'=A+P'`。若 receiver 发送不一致 `A'` 但通过检查，则可推出 VOLE sender secret `Δ`，违反 VOLE security；随后通过 random oracle programming 与 hybrids 证明输出分布一致。附录还说明多次 Committing/Intersection execution 的组合安全性依赖每次 execution 中随机 `w` 独立，以及 polynomial commitment hiding 只在 opening 次数不超过 `MRec` 时使用。