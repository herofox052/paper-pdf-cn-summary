## 总体概括

这篇文章的大致领域是 symbolic protocol verification / symbolic analysis，核心关注 real-world security protocols 在复杂安全性质下的 compositional verification。

它要解决的问题是：现有 automated symbolic protocol verification 在大型协议上会遇到时间、内存和人工证明负担的扩展性瓶颈；已有 composition results 虽然能把协议拆成 subprotocols 分析，但通常假设过强，不能处理 dynamic corruption，因此难以证明 Forward Secrecy 这类现代安全性质。

研究动机是：TLS 1.3 等现实协议要求在长期密钥泄露后仍保护过去会话密钥，即 Forward Secrecy。形式化这类性质需要 attacker 能在执行过程中动态泄露任意 secret value，而此前多数 symbolic composition theorem 只覆盖 static corruption 或更受限的协议类别。

作者的核心方法是：在 Applied π-Calculus 中建立一个支持 dynamic corruption 的 composition theorem。该定理允许两个使用 disjoint signatures / disjoint cryptographic primitives 的协议在共享 pre-shared data 和单向 transferred data 的情况下分别验证，然后把 trace properties 推导到 composed protocol。该结果兼容 ProVerif 和 SAPIC+。

重要成果包括：作者将结果用于 Diffie-Hellman key exchange 与 data exchange protocol 的组合，并对 TLS 1.3 with ECH 中 Master Secret 的 Forward Secrecy 做 compositional analysis。TLS 1.3 ECH case study 中，32 个代表性场景里 monolithic analysis 只有 28 个在 48 小时内结束，而 compositional analysis 全部 32 个结束；在二者都结束的场景中，compositional analysis 平均节省 71% runtime 和 86% memory，runtime 最高减少 97%，memory 减少范围为 57% 到 99%（来源：Section 6.3 与 Table 1）。

## Abstract

论文指出，当前 automated symbolic protocol verification 对小型协议有效，但复杂 case studies 往往需要大量专家时间和资源。过去 compositional verification 尝试依赖不现实的协议假设，且不能支持 Forward Secrecy 等 real-world security properties。

本文贡献是在 Applied π-Calculus 中提出一个 composition result：只要满足 disjointness requirement，即使 attacker 可以 dynamic corruption，组合后的协议仍能保留 trace properties。作者展示了该结果在 Diffie-Hellman key exchange + data exchange protocol，以及 TLS 1.3 with ECH 的 Forward Secrecy 分析上的可用性。摘要称 TLS 1.3 with ECH 的 monolithic analyses 有约 10% 场景不能给出结果，而 compositional analyses 全部成功；平均 runtime 降低 71%，memory usage 降低 86%（来源：Abstract）。

## 1. Introduction

Introduction 说明 automated verification 在 Needham-Schroeder、TLS 1.3 标准化、WPA2、SPDM 等协议分析中已经证明价值，但随着协议规模变大，自动工具需要更多 manual guidance、invariants / reusable lemmas，甚至在时间或内存上失败。

作者认为 compositional analysis 是扩展 symbolic verification 的自然方向：把大协议拆成 subprotocols 单独验证，再组合结果。但 secure composition 并不自动成立，因为 adversary 可能利用一个协议的行为或知识攻击另一个协议。

本文指出现有 symbolic composition results 不被现实协议分析广泛使用有两个主要原因：一是适用协议类别受限；二是多只支持 static corruption threat model，不能表达 Forward Secrecy 这类依赖 temporal leakage 的性质。作者的核心贡献是一个 general composition result，支持 Applied π-Calculus、arbitrary equational theories、dynamic corruption，并可用于 ProVerif 与 SAPIC+。

### 1.1 Overview

该小节概述论文结构：Section 2 讨论 related work；Section 3 给出 corruption、disjointness、Applied π-Calculus 背景；Section 4 定义 corruption model、composed processes 和 shared data；Section 5 给出 composition result；Section 6 展示实践应用；Section 7 总结。作者还说明 ProVerif models、benchmarking script 和 full version 会公开提供（来源：正文，Section 1.1）。

### 1.2 Composition Result Properties

作者强调本文 composition result 的能力：协议可以使用任何可由 equational theory 表示的 cryptographic primitives，即使 theory 不 confluent，只要两个协议不使用相同 primitives；协议在 Applied π-Calculus 中建模，control flow 不受限，可包含 channels、non-trivial else-branches、replication；两个协议还可进行 unidirectional data transfer。

该结果的主要限制包括：要求 composed protocols 具有 disjoint signatures；只覆盖 trace properties，不覆盖常用于 privacy guarantees 的 equivalence properties；data transfer 只能单向；channel names 不能在协议之间传递。作者指出很多场景可通过 appropriate tagging 实现 disjoint signatures（来源：正文，Section 1.2）。

## 2. Related Work

作者将相关工作分为几类。首先，secure protocol composition 可在 symbolic model 与 computational model 中研究；本文选择 symbolic model，因为其抽象 cryptography 为 terms 和 idealized black-box primitives，更适合自动化分析大型系统。

在 symbolic composition results 中，已有工作通常要求协议不共享数据并使用不同 primitives，或允许共享 secret keys 但缺乏 dynamic corruption 支持。本文的区别是：支持 arbitrary primitives、支持所有 variables 的 dynamic corruption，并且不针对特定协议类别。

在 computational composition results 中，Universal Composition、Reactive Simulatability、GNUC、iUC、IITM、Oracle Simulation 等框架通常定理强但实践使用受限，且自动化支持弱。工具方面，OWL 支持 compositional reasoning 但不支持 dynamic corruption；DY* 支持 layered protocols，但自动化有限。TLS 1.3 的既有 formal analyses 多为 monolithic，不依赖本文这种 generic composability theorem。

## 3. Background

Section 3 给出三个基础概念：dynamic corruption、protocol disjointness、Applied π-Calculus。这些定义为后续 composition theorem 的 threat model、协议分离条件和形式语义奠定基础。

### 3.1 Dynamic Corruption

Dynamic corruption 指 adversary 可以在协议执行过程中的任意时刻获得某个 secret data item。它比 static corruption 更强，因为 static corruption 通常只表示 secret 永不泄露或从一开始就泄露。

Forward Secrecy 是 dynamic corruption 的典型目标性质：即使 long-term keys 被 compromise，过去 session keys 不应被 compromise。作者采用“在模型中增加一步把 secret 直接发送给 attacker”的方式建模 corruption，并在 Section 4.1 将其形式化为 generic transformation（来源：正文，Section 3.1）。

### 3.2 Protocol Disjointness

Composition results 通常需要 disjointness，避免两个协议把彼此消息误认为自己的消息。本文采用 disjoint primitives：两个协议不共享 cryptographic primitive symbols。

作者解释 disjoint primitives 不等于现实中必须使用完全不同密码算法，而是要求相同输入产生可区分输出。例如两个 hash functions 输出长度不同，或 HKDF 使用不同 constant tags，都可在模型中表示为不同 function symbols。tagging 因此可作为实现 disjoint primitives 的常见方法。

### 3.3 The Applied π-Calculus

该小节介绍 Applied π-Calculus，作为协议建模和定理证明的形式系统。

#### 3.3.1 Variables and Terms

协议的基本构件是 function symbols，用于表示 cryptographic primitives；所有 function symbols 组成 signature Σ(P)。terms 由 variables 和 function applications 构成，用于表示 messages。equational theory E(P) 描述 primitives 的代数性质，例如 Diffie-Hellman 中 modular exponentiation 的交换性质 mexp(mexp(g,a),b)=mexp(mexp(g,b),a)（来源：Example 3.3）。

#### 3.3.2 Syntax

Figure 1 给出 Applied π-Calculus process syntax，包括 nil process、name restriction、input、output、case distinction、parallel composition 和 replication（来源：Figure 1）。作者还用 Diffie-Hellman 示例说明如何建模双方各自生成 exponent、发送 half-key、接收对方 half-key 并计算 shared key（来源：Example 3.4）。

#### 3.3.3 Semantics

作者使用 extended process 表示协议执行状态，包括 restricted names、当前 process、attacker knowledge frame 和 variable assignment。Figure 2 给出 transition rules，覆盖 IF、ELSE、IN、OUT、SYNC、NEW、REP 等语义规则（来源：Figure 2）。

该语义不仅描述协议自身执行，也描述 adversary 可观察输出、输入干预、同步通信和知识增长。Diffie-Hellman 示例说明 adversary 可以拦截输出并阻止输入，从而学习公开 half-keys（来源：Example 3.7）。

#### 3.3.4 Traces and Trace Properties

trace 由 observable labels 与最终 frame 组成；frame 表示 adversary knowledge 与 restricted names。两个 traces 若 observable actions 相同且 frames statically equivalent，则 traces statically equivalent。

trace property 被定义为对 static equivalence 封闭的一组 traces。协议满足某 trace property，当且仅当其所有 traces 都满足该 property。作者用 Diffie-Hellman key secrecy 作为例子：attacker 不应 deduce shared key mexp(mexp(g,a),b)（来源：Example 3.13）。

## 4. Corruption, Composition and Shared Data

Section 4 定义 dynamic corruption transformation、composition context、partial process、transferred data、setup guarantee 和 executable。这些概念用于精确定义“两个协议如何共享数据并组合”。

### 4.1 Corruption Model

作者定义 dynamically corrupted process ς(P,ω)：给定 corruptible variables 集合 ω，每当某个 corruptible variable 被 νx 或 input 绑定时，模型并行加入 out(lc,x)，让 adversary 可在后续任意时刻通过公共 leak channel lc 获得该值。

该 transformation 满足三点：能泄露指定变量；能在执行中任意时刻泄露；除泄露能力外不改变协议行为。Diffie-Hellman 示例中，若泄露 kA 和 kB，则 corrupted process 会在对应方计算 key 后输出 key 到 lc（来源：Definition 4.1 与 Example 4.2）。

### 4.2 Composed Processes and Shared Data

作者区分两类 shared data：pre-shared data 和 transferred data。pre-shared data 在协议开始前已存在；transferred data 由一个协议生成并传给另一个协议。

#### 4.2.1 Pre-shared Data and Composition Contexts

composition context C 只由 hole、name restriction 和 replication 构成，用于包住待组合协议并初始化 pre-shared variables。例如 Diffie-Hellman 中 generator g 可由 C := νg._ 提供（来源：Definition 4.3 与 Example 4.4）。

#### 4.2.2 Transferred Data and Executables

partial process 是带有一个 hole 的 process，用于表示需要另一个协议填入的部分。Figure 3 给出 partial process syntax（来源：Figure 3）。

作者用 data exchange protocol XP 举例：XP 使用 session keys kAsess 和 kBsess 加密、解密数据，但不关心这些 keys 如何生成。因此 XP 可作为 partial process，由 Diffie-Hellman 或 executable 填入。setup guarantee µ 描述被填入协议必须保证的变量关系，例如 kAsess =E kBsess。executable ⟨µ⟩.exe 是一个抽象过程，只负责生成满足 setup guarantee 的变量值，用于单独分析 partial process（来源：Definition 4.7、Definition 4.8 与 Example 4.9）。

## 5. Composition Results

Section 5 给出两层结果：先是 disjoint composition theorem，作为主定理的核心引理；再是支持 dynamic corruption 的主 composition theorem。

### 5.1 Disjoint Composition

Theorem 5.1 表明：若两个协议 P 和 Q 的 signatures 不相交、variables 不相交，并且 trace property α 分别对 P 和 Q 成立，则并行组合 P ∥ Q 也满足 α。该结果推广了已有 disjoint composition 工作，因为不再限制 primitives 必须属于 concatenation、encryption、signatures、hash functions 等固定集合，而是允许 arbitrary primitives（来源：Theorem 5.1）。

证明思路是：由于 P 和 Q 不共享 primitives、data 或 channels，P ∥ Q 的每条执行都可分解为 P 和 Q 的独立执行；若组合中存在违反 α 的 attack trace，则可投影为某个子协议上的 attack trace，与前提矛盾。

### 5.2 Composition under Dynamic Corruption

Theorem 5.5 是本文主结果。直观上，若 partial process P 使用 process Q 提供 transferred data，并放在 composition context C 中；若 Q 满足 setup guarantee µ；若分别验证 corrupted C[P[⟨µ⟩.exe]] 与 corrupted C[Q] 满足 trace property α，则在若干条件下可推出 composed corrupted process C[P[Q]] 也满足 α。

作者列出五类要求：disjoint primitives；syntactic requirements；non-shared channels；secrecy of shared variables；freshness of shared variables。前两类可手工静态检查，后三类可由 protocol verifier 检查。主定理要求 shared variables 不被单独泄露、不被当作 channel names 使用，并相对 non-shared variables 保持 fresh（来源：Theorem 5.5）。

证明思路是：假设 composed protocol 中存在违反 α 的 attack trace，先把 shared variable 泄露标准化为可重复泄露的 re-leaking trace，再构造一个 statically equivalent trace，使其对应两个重命名后 base protocols 的并行组合。最后应用 Theorem 5.1，说明攻击已经存在于某个 base protocol 中，与分别验证结果矛盾。

## 6. Applications

Section 6 展示 composition theorem 的实际用途：先说明工具兼容性，再用 Diffie-Hellman + data exchange 作为小型示例，最后分析 TLS 1.3 ECH 中 Master Secret 的 Forward Secrecy，并扩展到 iterative composition。

### 6.1 Tool Compatibility

作者说明 Theorem 5.5 可用于 ProVerif 和 SAPIC+。ProVerif dialect 虽比 core Applied π-Calculus 更丰富，但已有翻译证明二者 trace 等价；SAPIC+ dialect 也可翻译到 ProVerif dialect，因此通过传递关系与 core Applied π-Calculus 对齐。

性质方面，ProVerif queries 和 SAPIC+ trace formulas 若定义为对 static equivalence 封闭，就属于本文 theorem 覆盖的 trace properties。限制是：Theorem 5.5 不覆盖 equivalence properties，因此不能直接用于 privacy-type equivalence proofs（来源：正文，Section 6.1）。

### 6.2 Diffie-Hellman and a Data Exchange

作者构造 data exchange protocol XP：A 生成 data，用 symmetric encryption senc(data,kAsess) 发送；B 接收密文并用 kBsess 解密。XP 只要求 kAsess =E kBsess，不关心 key exchange 具体实现。

作者将 XP 与 authenticated Diffie-Hellman DH 组合。DH 使用 modular exponentiation、sign、check、get，并通过 signatures 验证 half-keys；其 equational theory 包含 Diffie-Hellman 交换等式，以及 check(sign(m,k),pk(k))=m、get(sign(m,k))=m。composition context C 提供 skA、skB 和 g 作为 pre-shared values（来源：正文，Section 6.2）。

Forward Secrecy 被定义为：若 A 已收到 B 的 half-key 且 adversary 能 deduce kAsess，则 skA 或 skB 必须在该 half-key 消息之前已经泄露；kBsess 的 Forward Secrecy 类似。作者逐项检查 Theorem 5.5 条件：XP 与 DH signatures disjoint；free/bound variables 匹配；无 shared variables 作为 channels；shared variables 不被 reveal；shared variables fresh。随后用 ProVerif 证明 DH 满足 setup guarantee 与 Forward Secrecy，并用 monolithic analysis 做 sanity check（来源：正文，Section 6.2）。

### 6.3 A Compositional Analysis of Forward Secrecy in TLS 1.3 ECH

作者将 TLS 1.3 ECH handshake 粗分为三部分：Key Exchange、Authentication Phase、Data Exchange。Key Exchange 执行 Diffie-Hellman 并派生 master secret；Authentication Phase 完成双方认证；Data Exchange 使用派生 session keys 加密应用数据。本文把 Key Exchange 建模为 KEx，把 Authentication + Data Exchange 建模为 partial process AD := _.Auth.Data，pre-established keys 由 composition context C 提供。

分析目标是 TLS 1.3 ECH 中 Master Secret 的 Forward Secrecy，特别是在 server private ECH key dkF 可被 dynamic corruption 的情况下。setup guarantee µ 将 KEx 派生出的 ms、kh,c、kh,s、km,c、km,s 等 keys 等同起来，用于 AD 抽象分析（来源：正文，Section 6.3）。

作者基于已有 TLS 1.3 ECH ProVerif model，该模型覆盖 RFC 8446 和 ECH extension 的 TLS 本体范围，但不覆盖 wider TLS ecosystem 或不同 TLS versions。原始相关分析对 14 个 security/privacy properties 在 480 个 scenario variations 中分析；本文扩展了 master secret Forward Secrecy query，并实现 composition mode（来源：Section 6.3 与 Appendix A）。

实验使用 32 个代表性 scenarios，timeout 与既有工作一致为 48 小时；服务器配置为 Intel Xeon CPU E5-4650L 2.60 GHz、1 TB RAM（来源：正文，Section 6.3）。结果是：48 小时内 monolithic analysis 只有 28/32 个结束，compositional analysis 32/32 个全部结束；在二者都结束的场景中，compositional analysis 平均快 71%，平均少用 86% memory，runtime 最高减少 97%，memory 减少范围为 57% 到 99%（来源：Section 6.3 与 Table 1）。Table 1 还显示，最短场景从 00:11 降到 0:06，最长完成的 monolithic 场景从 29:43 降到 3:31；4 个 monolithic timeout 场景在 compositional mode 下约 2:54 到 3:41 完成（来源：Table 1）。

### 6.4 Iterative Composition

作者进一步说明 Theorem 5.5 可作为其他 composition results 的基础。示例是 iterative composition：如果一个协议可重复调用自身，且每次 iteration 使用唯一 tag，使每次实例化的 primitives 输出可区分，则只需验证单次 iteration 的 trace property，就可通过归纳推出任意多次迭代的性质。

作者指出该思路适用于 hash-chain One-Time Password protocols、Signal protocol 的 Double Ratchet，以及 TLS 1.3 中随 transcript 增长而 domain-separated 的 key derivation。Corollary 6.1 给出形式化结论：在 setup guarantee、non-revealing、freshness、non-channel shared variables 等条件满足时，单次 P[Q] 满足 α 可推出 n 次迭代 Pn[Q0] 满足对应 αn（来源：Corollary 6.1）。

## 7. Conclusion and Future Work

作者总结：本文证明了在 attacker 支持 dynamic corruption 的情况下，只要协议使用 disjoint cryptographic primitives，就能 secure compose 并保留 trace properties。该结果不是为 TLS 特化的 theorem，而是 generic composition theorem，并适配 ProVerif 和 SAPIC+。

未来工作包括三方向：更大规模 case study，例如更完整的 TLS 或 SPDM；探索 theorem 的 contraposition，用于把 composed protocol attack trace 定位到某个 subprotocol；放宽 disjoint signatures 要求，研究其他 disjointness notions，以覆盖更多 deployed protocols（来源：正文，Section 7）。

## Ethical Considerations

作者认为本文方法主要用于提高 symbolic analysis 的效率和稳健性，是 constructive proof method：它能更快证明 security properties 成立，但不会更容易发现攻击。因此作者认为不存在直接伦理冲突。

潜在受影响者包括研究者、协议设计相关组织和公众。对协议设计者而言，该方法可提升安全协议开发效率；对漏洞寻找者而言，该方法不直接增加攻击发现能力；对公众而言，更稳健的协议设计会带来间接保护（来源：Ethical Considerations）。

## Open Science

作者公开提供本文 artifacts，包括 full version、因篇幅省略的完整 proofs、DHKE 与 TLS 1.3 ECH case studies 的 ProVerif models，以及 TLS 1.3 ECH evaluation data。仓库为 Figshare repository [38]（来源：Open Science）。

## A. Case Study Results

Appendix A 详细展开 TLS 1.3 ECH benchmark。既有 TLS 1.3 ECH ProVerif model 分析 14 个 security/privacy properties，并为每个 property 生成 480 个 variations，覆盖不同 functionalities、attacker models 和 behaviors（来源：Appendix A）。

本文 benchmark 选择 32 个代表性 scenarios，包含原模型中不同 functionalities，并排除与比较无关的 scenarios。Table 1 用 F、S、B、A 描述 scenario 维度：F 表示 optional functionalities，如 early data 和 HRR；S 表示 compromised keys、cipher suites 和 groups；A 表示 agent behaviors，如 PSK、client certificates；B 表示 instantiated agent types，如 ECH 或 non-ECH（来源：Table 1）。

Appendix A 的主要结论是：除 4 个场景外，compositional analysis 都有明显 speed-up；所有场景 memory usage 至少减少 57%，最高减少 99%。高提升主要出现在 initial handshake 之后存在复杂 post-handshake interactions 的场景，因为 composition theorem 允许 compositional analysis 剪掉 post-handshake 部分。少数场景如 7222、7224、8222、8224 改善很小或略慢，是因为它们 post-handshake interaction 很有限，compositional 与 monolithic 实际分析的协议部分接近（来源：Appendix A 与 Table 1）。