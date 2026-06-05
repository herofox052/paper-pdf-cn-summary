## 总体概括

这篇文章的大致领域是 privacy-preserving computation / cryptographic protocols，具体聚焦 Fuzzy Private Set Intersection (FPSI)。它要解决的问题是：两个参与方分别持有 binary vectors 集合，希望 Receiver 只得到所有 Hamming distance 小于阈值 `t` 的匹配对，而 Sender 不学习 Receiver 输入；同时协议不依赖输入数据分布或结构假设。

研究动机是，现有 FPSI 若要达到接近线性通信，通常需要强结构假设，例如 receiver 元素间 separation、unique coordinate、disjoint projection，或接受 false positive / false negative；这些假设在 biometric matching、security logs、GPS、DNA sequence variation 等不规则数据场景中可能不成立。作者提出的核心方法是把 Hamming distance threshold test 规约为 inner product predicate test，再用 inner-product predicate encryption 构造 FPSI，并证明实际可用的 selectively secure predicate encryption 在本文所需的弱安全定义下可组合使用。

重要成果包括：协议在任意输入分布上实现 `O(ℓ(nS + t nR))` 通信复杂度，不使用 FHE，Sender 计算 `O(ℓ(nS + t nR))`，Receiver 计算 `O(ℓ t nS nR)`；代价是 Receiver 端保留 pairwise testing 的二次计算量（来源：Table 1）。实现基于 Park [55] 的 inner-product predicate encryption、MCL、Ferret-OT，并在多组参数上优于最接近的 Chakraborti et al. [16] 和一个 FHE strawman（来源：Table 2）。

## 1. Introduction

论文首先回顾 PSI 的目标：两个参与方计算集合交集而不泄露额外信息。传统 PSI 匹配精确相等元素，而 FPSI 放宽为距离阈值内的近似匹配。作者指出，通信复杂度通常是 PSI 部署中的主要瓶颈，工业界已有 Google、Meta、Microsoft 等部署 PSI 或相关技术（来源：正文，Section 1）。

现有 FPSI 工作虽然能降低通信和计算复杂度，但往往需要输入满足结构假设，例如元素间有最小距离、某些维度上可分离、或允许非可忽略的 false positive / false negative。本文目标是在没有这些输入分布假设的情况下，对 Hamming distance FPSI 达到线性通信。

Table 1 将本文与相关 FPSI 协议比较：本文针对 Hamming metric，不需要 input assumption，通信为 `O(ℓ(nS + t nR))`，Sender 计算为 `O(ℓ(nS + t nR))`，Receiver 计算为 `O(ℓ t nS nR)`；相比之下，[16] 对 Hamming & L1 有 FPR 假设且通信为 `O(nS nR t^2)`，[29]、[32]、[65]、[66] 等依赖不同结构假设（来源：Table 1）。

### 1.1 Our results in a nutshell

作者形式化 FPSI：Sender 输入 `InS = {x1,...,xnS}`，Receiver 输入 `InR = {y1,...,ynR}`，每个元素是 `{0,1}ℓ` binary vector，Receiver 输出所有满足 `HD(xi, yj) < t` 的 `(xi, yj)`，Sender 不学习 Receiver 输入（来源：Figure 1）。

核心构造分两步：

第一步，假设存在一个 black-box inner product functionality：给定 Sender 的 `x` 和 Receiver 的 `y`，Receiver 只知道 `⟨x,y⟩` 是否等于某个阈值 `τ`。作者利用关系 `HD(x,y) = (ℓ - ⟨x',y'⟩)/2`，其中 `x', y' ∈ {-1,1}ℓ` 由 binary vector 映射得到。因此检测 Hamming distance 可转化为检测 inner product 是否等于某些 `τ`（来源：正文，Section 1.1）。

第二步，作者用 inner-product predicate encryption 实现该 black-box。Sender 用自己的向量加密消息，Receiver 通过对应自己向量的 secret key 尝试解密；只有 predicate 成立时才能恢复 Sender 的输入向量。为适配 FPSI，作者还解决两个问题：现有实际 predicate encryption 主要只有 selective game-based security；标准 predicate encryption 依赖 trusted third party 做 key derivation。本文分别提出 weak selective security 和 two-party distributed KDer 解决这两点（来源：正文，Section 1.1）。

作者也明确承认设计权衡：为了任意输入分布上的最小线性通信，Receiver 端需要 `O(nS nR)` pairwise testing；这适合 communication-bound、asymmetric 或 batch-processing 场景，例如小客户端集合查询大服务器数据库（来源：正文，Section 1.1）。

### 1.2 Preliminaries

论文定义了序列、向量、下标、predicate 记号，并说明 FPSI 输入为 `{0,1}` binary vectors，而 predicate encryption 通常定义在 `Zpℓ` attribute vectors 上；在上下文清楚时会混用 “vectors” 和 “attribute vectors”。

安全模型为 standard semi-honest model：参与方按协议执行，但会从 transcript 中尝试学习额外信息。作者指出这与大多数 FPSI 文献一致，并把 malicious security 的可能路径留给 full version（来源：正文，Section 1.2）。

## 2. Protocol Details

本节给出主协议 `ΠFPSI`。为了简化说明，作者先假设存在 ideal restricted inner-product predicate encryption functionality `FPEI`，再在 Section 3 中实现它。

`FPEI` 接收 Sender 的 `xi ∈ {-1,1}ℓ` 和 Receiver 的 `yj ∈ {-1,1}ℓ`，对所有 `τ ∈ T` 返回 Receiver：`⟨xi,yj⟩ = τ` 是否成立；若成立，还返回 `xi`（来源：Figure 2）。

### 2.1 Building Fuzzy PSI with FPEI

作者将 binary vector `x ∈ {0,1}ℓ` 转换为 `x' ∈ {-1,1}ℓ`：0 映射为 -1，1 映射为 1。于是 `HD(x,y) = (ℓ - ⟨x',y'⟩)/2`。因此，检测 `HD(x,y) = θ` 等价于检测 `⟨x',y'⟩ = ℓ - 2θ`；检测 `HD(x,y) < t` 可对 `θ ∈ {0,...,t-1}` 分别测试，即设置 `T = {ℓ - 2t + 2, ..., ℓ}`（来源：正文，Section 2.1）。

一个细节是：如果 Receiver 知道具体哪个 `θ` 成立，就会知道确切 Hamming distance。这看似超过只输出 “是否小于 t” 的泄露，但在 FPSI functionality 中，一旦匹配成立，Receiver 会得到 `xi`，因此本来就能计算 `HD(xi,yj)`；所以这种额外信息与目标功能一致（来源：正文，Section 2.1）。

作者定义 `FHD<t`：对每个 `(xi,yj)` 输出是否 `HD(xi,yj) < t`；若成立，还输出 `xi` 和距离信息。`ΠHD<t` 在 `FPEI` hybrid model 中实现 `FHD<t`（来源：Figure 3，Figure 4）。Lemma 1 证明 `ΠHD<t` 在 `FPEI` hybrid model 中安全实现 `FHD<t`，参数 `T = {ℓ - 2t + 2, ..., ℓ}`（来源：正文，Section 2.1）。

### 2.2 Fuzzy PSI Protocol ΠFPSI

有了 `FHD<t` 后，`ΠFPSI` 很直接：Sender 将输入向量打乱后送入 `FHD<t`，Receiver 将自己的向量送入 `FHD<t`，然后 Receiver 对所有 `bi,j = 1` 输出 `(zi,j, yj)`，即满足阈值的 fuzzy intersection（来源：Figure 5）。

Theorem 1 证明 `ΠFPSI` 在 `FHD<t` hybrid model 中安全实现 `FFPSI`（来源：正文，Section 2.2）。

## 3. Realizing FPEI

本节实现核心 building block `FPEI`。作者用 inner-product predicate encryption，但要处理可组合安全和无 trusted third party 的 key derivation。

### 3.1 Predicate Encryption

Predicate encryption 是 functional encryption 的子类：ciphertext 绑定 attribute `x`，secret key 绑定 attribute `y`，只有 predicate `fy(x)=1` 时才能解密。本文使用简化形式：明文 payload 就是 attribute `x` 本身，因此解密成功时 Receiver 直接得到 `x`，失败时得到 `⊥`（来源：正文，Section 3.1）。

本文重点使用 inner-product predicate encryption：`x,y ∈ Zpℓ`，predicate 为 `⟨x,y⟩ = 0`。这类方案需要 attribute-hiding 和 payload-hiding：当 predicate 不成立时，Receiver 不应学习 `x` 或消息内容（来源：正文，Section 3.1）。

### 3.2 Security of Predicate Encryption

强 adaptive simulation security 的 predicate encryption 虽然理论上可用，但近期方案往往依赖 FHE、complexity leveraging，或 ciphertext/key size 随 plaintext 数量线性增长，实际可用性不足。另一方面，很多实际 inner-product predicate encryption 只有 selective game-based security，不能直接作为复杂协议中的可组合 hybrid functionality（来源：正文，Section 3.2）。

作者的策略是定义一种更弱但足够用于 FPSI 的 simulation-based security，并证明现有 selectively secure predicate encryption 可满足它。这样可以把现实可实现的 predicate encryption 作为安全 building block。

### 3.3 Selective Security

Selective security 要求 adversary 在看到 public key 前先承诺挑战 attributes。本文定义简化的 `IND-SS`，适配“明文就是 attribute”的 predicate encryption。 adversary 可给出多组 challenge attributes `(xi,0, xi,1)`，并要求对所有查询 key 的 `y`，两边 predicate evaluation 一致；如果两边都可解密，则还要求 `xi,0 = xi,1`，避免 adversary 直接区分（来源：Figure 6，正文 Section 3.3）。

作者说明标准 predicate encryption 的 selective security 可通过 KEM-style hybrid transform 转为本文的 simplified predicate encryption，Appendix A 给出构造（来源：正文，Section 3.3；Appendix A）。

### 3.4 Weak Selective Security

本节提出本文关键安全定义。普通 selective security 仍难以导出所需 simulation-based security，因为 simulator 需要在不知道后续 `y` 的情况下生成可模拟 ciphertext。作者观察到，在 FPSI 场景中 adversary 可以一开始同时承诺 challenge `x` 和所有后续会请求的 `y`，因此可使用更弱的定义。

### 3.4.1 Game-Based Security

`IND-WSS` 是 weak selective game-based security：adversary 在 `A1` 阶段同时输出 `(xi,0, xi,1)` 和所有 `(yj)`，随后拿到这些 `yj` 的 keys 和 challenge ciphertexts，再尝试区分加密的是 0 侧还是 1 侧（来源：Figure 6）。

Lemma 2 证明 `IND-SS` 蕴含 `IND-WSS`。因此，已有满足 standard selective security 的实际 predicate encryption scheme 自动满足本文需要的 weak game-based security（来源：正文，Section 3.4.1）。

### 3.4.2 Preimage Sampleability

从 game-based security 过渡到 simulation-based security 还需要 predicate `f` 具有 preimage sampleability：给定若干 `fyj(x)` 的输出，能高效采样某个 `x'`，使其对所有 `yj` 的 predicate 输出与未知 `x` 一致。作者将形式化定义和 inner-product predicate 的证明放在 Appendix C（来源：正文，Section 3.4.2）。

### 3.4.3 Simulation-based Security

作者定义 `Sim-WSS`：真实实验中 adversary 看到真实 ciphertext；理想实验中 simulator 只根据 public key、keys、以及 predicate outputs 生成模拟 ciphertext。如果 adversary 无法区分两者，则方案满足 `Sim-WSS`（来源：Figure 7）。

Lemma 3 证明：若 predicate encryption 是 `IND-WSS` secure，且 predicate function preimage sampleable，则该方案也是 `Sim-WSS` secure（来源：正文，Section 3.4.3）。这使得已有 selectively secure inner-product predicate encryption 可以在本文 FPSI 协议中可组合使用。

### 3.5 Two-Party distributed KDer

标准 predicate encryption 通常由 trusted third party 运行 `Setup` 和 `KDer`，给 Receiver 发放 `sky`。本文两方场景中，Sender 运行 setup 并持有 `msk`，Receiver 持有 `y`，双方需要联合计算 `sky = KDer(msk,y)`：Sender 不能学习 `y`，Receiver 不能学习 `msk`，但 Receiver 得到正确 secret key（来源：正文，Section 3.5）。

另一个问题是标准 inner-product predicate 只检测 `⟨x,y⟩ = 0`，而 `FPEI` 需要检测 `⟨x,y⟩ = τ`。作者使用已知变换：把 length-`ℓ` vectors 扩展为 length `ℓ+1`，设置 `x'[ℓ+1]=1`、`y'[ℓ+1]=-τ`，于是检测 `⟨x',y'⟩=0` 等价于检测 `⟨x,y⟩=τ`（来源：正文，Section 3.5）。

`FKDer` functionality 接收 Sender 的 `msk` 和 Receiver 的 vectors，对每个 `yj` 和 `τ ∈ T` 生成 length `ℓ+1` 的 `yj,τ` 并返回对应 secret key（来源：Figure 8）。

### 3.5.1 Using 2PC

通用方案是把具体 predicate encryption 的 `KDer(msk,y)` 编译成 circuit `CKDer`，然后用 generic 2PC / garbled circuits 安全计算，使 Sender 输出 `⊥`，Receiver 输出 `sky`。该方法渐进上可行，但具体效率可能不足（来源：正文，Section 3.5.1）。

### 3.5.2 Concretely practical construction for Park [55]

为实现高效版本，作者针对 Park [55] 的 inner-product encryption 设计 OT-based distributed KDer。Park 的 secret key 包含 `4ℓ+2` 个 group elements，其中每个 `Kj,i = Gj,i + y[i] · Hj,i`。由于本文输入的前 `ℓ` 个坐标是 `{-1,1}`，Sender 可为每个坐标准备 `y[i] = -1` 和 `y[i] = 1` 两种 key component，Receiver 用 1-out-of-2 OT 获取对应分量，而 Sender 不知道选择位（来源：正文，Section 3.5.2）。

Figure 9 给出完整 `ΠKDer`：Sender 为每个坐标和 `u ∈ [4]` 生成两种 `Ku,i` 和 masked `κu,i`，Receiver 通过 OT 取所需项；最后 Sender 发送与扩展坐标 `ℓ+1` 相关的 key components 和用于消除 masks 的 `γ`，Receiver 组装 `KA`，Sender 再发送 `KB` 完成 secret key（来源：Figure 9）。

Lemma 4 证明 `ΠKDer` 在 `FOT` hybrid model 中安全实现 `FKDer`（来源：正文，Section 3.5.2）。作者还指出实现中利用优化：同一 `y'` 对不同 `τ` 的 OT choices 不变，因此可把 OT 数量减少 `|T|` 倍（来源：正文，Section 3.5.2）。

### 3.6 ΠPEI from Sim-WSS and KDer

`ΠPEI` 组合 `Sim-WSS` predicate encryption 和 distributed `KDer`：Sender 运行 `Setup` 并把 `msk` 给 `FKDer`；Receiver 把 `(yj)` 给 `FKDer` 得到 keys；Sender 将每个 `xi` 扩展为 length `ℓ+1` 且末位为 1，计算 ciphertext 并发送给 Receiver；Receiver 用所有 `skj,τ` 尝试解密，成功则得到 `xi`（来源：Figure 10）。

Theorem 2 证明：若 predicate encryption 是 `Sim-WSS` secure 的 simplified inner-product predicate encryption，则 `ΠPEI` 在 `FKDer` hybrid model 中安全实现 `FPEI`（来源：正文，Section 3.6）。

### 3.7 Discussion

作者讨论为什么不使用更弱的 predicate-only predicate encryption：当前 state of the art 下，强 attribute-hiding predicate encryption 更适合本文所需的安全与功能目标。作者还指出 `Sim-WSS` predicate encryption 可能有 FPSI 之外的独立价值，Appendix D 形式化了 fuzzy labeled PSI 的扩展（来源：正文，Section 3.7）。

## 4. Evaluation

评估目标是验证 `ΠFPSI` 在不同 `nS=nR`、`t`、`ℓ` 参数下的实际性能，并理解在无输入结构假设、线性通信下的 trade-off。作者不做严格 apples-to-apples 直接比较，因为相关 Hamming FPSI 工作依赖输入结构假设或允许 false positive；但为了提供上下文，报告了 Chakraborti et al. [16] 的估计值和一个 FHE strawman（来源：正文，Section 4）。

实现细节：代码为 C++，核心重新实现 Park [55] predicate encryption，并移植到 MCL library；使用 Type-3 BN-254 curve 和 optimal Ate pairing；OT 使用 EMP-OT 中的 Ferret-OT；明文向量加密采用 Appendix A 的 hash-based KEM-hybrid transform，使用 Blake2、AES-based PRG 和 cryptoTools（来源：正文，Section 4）。

实验环境：主 benchmark 在单个 Intel Xeon W-1290 CPU 上运行；用 `tc` 和 Wondershaper 模拟两类网络：WAN 为 RTT 70 ms、bandwidth 100 MBit/s；LAN 为 RTT 2 ms、bandwidth 5 GBit/s。[16] 没有源码且只报告 `n=100` 的 symmetric setup，因此 Table 2 中对其他参数做插值，并按作者 CPU 比 [16] 多 4 个线程的情况给 [16] 25% 的有利折减（来源：正文，Section 4）。

Table 2 的主要结果显示，本文通信远低于 [16] 和 FHE strawman。例如在 `n=128, ℓ=16, t=8` 时，本文通信 17 MB，FHE 为 446 MB，[16] 为 3316 MB；WAN 时间分别为 87 s、659 s、837 s，WAN 成本分别约 $0.01、$0.07、$0.33（来源：Table 2）。在 `n=1024, ℓ=32, t=16` 时，本文通信 511 MB，FHE 为 3566 MB，[16] 为 848867 MB；WAN 时间分别为 21160 s、79676 s、103109 s，WAN 成本分别为 $1.14、$4.42、$79.92（来源：Table 2）。

作者指出运行时间主要由 quadratic computation 主导，尤其是 Receiver 对所有 ciphertext/key 组合做 decryption checks；通信时间在大规模时很小，例如 `n=1024, ℓ=32, t=8` 下 WAN communication time 只占总时间 0.2%（来源：正文，Section 4）。这解释了 WAN 和 LAN 总时间差别较小。

Appendix Table 3 展示并行化收益：在 AWS `c7a.metal-48xl`、192 threads 上，`n=1024, ℓ=32, t=16` 的 WAN 时间为 1587 s，而 Xeon WAN 为 21160 s；`n=4096, ℓ=32, t=16` 的 WAN 时间为 22088 s，而 Xeon WAN 为 339133 s（来源：Table 3）。

Table 4 展示 asymmetric 场景：`nS=2^17=131072, nR=2^7=128` 时，通信为 285 MB 到 589 MB，取决于 `ℓ` 和 `t`；例如 `ℓ=16,t=8` 时 WAN 时间 5654 s、成本 $16.59，`ℓ=32,t=16` 时 WAN 时间 22074 s、成本 $64.73（来源：Table 4）。作者在正文中解释，这对应小客户端集合查询 131k 规模服务器数据库，约 90 min 可完成 `ℓ=16,t=8` 的查询，适合离线或 batch-processing 应用（来源：正文，Section 4；Table 4）。

## 5. Related Work

作者系统回顾 FPSI。Uzun et al. [64] 使用 Locality Sensitive Hashing 和 noise removal 做 Fuzzy Labeled PSI，但有 probabilistic guarantees，且对 “close/far” 之外区域没有严格阈值保证。Garimella et al. [32] 的 structure-aware PSI 对 `L∞` balls 和 globally-axis-disjoint structures 可获得线性维度通信，但依赖结构假设；后续工作提供 malicious security 并减少复杂度中的 `λ` 因子（来源：正文，Section 5）。

Chakraborti et al. [16] 提供 Hamming 和 integer distances 的 FPSI，将元素表示为集合并检测 set difference，但存在 quadratic communication 和 non-negligible false positive rate；这是本文评估中最接近的 comparison point（来源：正文，Section 5）。Son et al. [63] 针对 cosine similarity，用 FHE 优化 approximate sign function，但要求 sender elements 至少分离 `2t`（来源：正文，Section 5）。

Gao et al. [29] 的 Fuzzy mapping 依赖 Receiver 元素在至少 `t+1` 个维度上具有 unique attribute；Chongchitmate et al. [21] 假设元素要么 “close” (`distance ≤ t`)，要么足够 “far” (`distance ≥ 3t`)，并可通过 embedding 泛化到其他距离（来源：正文，Section 5）。作者总结：这些工作在满足结构假设时能降低复杂度，但通用性受限；本文填补的是 assumption-free FPSI 的线性通信基线。

关于 functional / predicate encryption，本文使用 `IND-WSS` predicate encryption，并以 Park [55] 实例化；原则上支持任何 selectively-secure inner-product predicate encryption scheme（来源：正文，Section 5）。

## Ethical Considerations

作者认为 FPSI 具有 dual-use 风险。正面影响是让 data subjects 和 data custodians 能在不暴露原始数据的情况下做必要匹配，例如用户检查 biometric data 是否出现在数据库中。负面影响是，线性通信可能降低大规模 surveillance 的门槛，尤其是让某些合法或半合法场景中的 target lookup 更高效（来源：正文，Ethical Considerations）。

作者提出两点缓解：第一，协议只泄露 fuzzy intersection，不泄露非目标元素结构；第二，可限制数据提供方允许检索的 entries 数量。最终作者认为发布是合理的，因为没有高效 PSI 时，组织可能直接共享明文数据或使用弱匿名化，造成更确定的隐私伤害；同时 assumption-free security 能避免真实 messy data 不满足结构假设时协议静默失败或泄露（来源：正文，Ethical Considerations）。

## Open Science

作者通过 Zenodo 发布复现实验所需 artifact，包括 C++ implementation 和 build files、实验脚本和日志收集脚本、SEAL-integrated FHE micro-benchmark、LAN/WAN network emulation scripts，以及带小补丁的第三方依赖；README 将 artifacts 映射到论文结果（来源：正文，Open Science）。

## A. Simplified Predicate Encryption

Appendix A 说明如何从标准 predicate encryption 得到本文使用的 simplified predicate encryption。标准方案加密 payload `m` under attribute `x`，predicate 成立时解出 `m`；本文需要 predicate 成立时恢复 `x`。作者采用 KEM-style hybrid encryption：随机选 `m`，用 predicate encryption 加密 `m`，再用 `H(m)` 派生 symmetric key 加密 `x`。解密时先恢复 `m`，再解出 `x`（来源：Appendix A）。

## B. Security Proofs

Appendix B 给出 Lemma 1、Theorem 1、Lemma 2、Lemma 3、Lemma 4、Theorem 2 的证明。证明思路总体是 hybrid/ideal functionality simulation：Sender 视图通常为空或可用任意输入模拟；Receiver 视图由目标输出和 underlying hybrid functionality simulator 构造。`IND-SS ⇒ IND-WSS` 通过把 `IND-WSS` adversary 嵌入 `IND-SS` game；`IND-WSS ⇒ Sim-WSS` 依赖 preimage sampleability 构造 simulator（来源：Appendix B）。

## C. Preimage Sampleability

Appendix C 定义 preimage sampleability，并证明 inner-product predicate `fy(x) = [⟨x,y⟩ = 0]` 满足该性质。证明思路是：根据 predicate 输出构造线性方程组，对等于 0 的约束求 kernel basis，再随机线性组合得到满足相同零内积约束的 `x'`；对非零约束，失败概率至多与 `n/p` 相关（来源：Appendix C）。

## D. Extension to (Weak) Fuzzy Labeled PSI

Appendix D 说明可把协议扩展到 weak fuzzy labeled PSI。Sender 输入 `(xi, Li)`，Receiver 希望得到所有满足 `HD(xi,yj)<t` 的 labels `Li`。做法是把协议中加密的 `xi` 替换为 `Li`。该版本是 weak 的，因为匹配时 Receiver 仍可能学习对应距离信息，但在许多实际场景中可能有用（来源：Appendix D）。

## E. Discussion: Other Metrics

Appendix E 讨论其他距离度量。作者认为本文 FPSI 可与 embeddings 结合扩展到 Euclidean、edit distance、angular distance 等，但 functionality 会变成带 gap 的近似语义：距离小于 `δ0` 的元素 guaranteed reveal，距离至少 `δ1` 的元素 guaranteed hide，中间区间行为未定义。以 Euclidean 为例，可使用 Chongchitmate et al. [21] 引用的 additive embedding，将向量映射到 Hamming space 后运行本文 FPSI；通信和计算会随 embedding 后的维度 `ℓ = Õ((log n + λ')/(δ1 - δ0)^2)` 增长（来源：Appendix E）。