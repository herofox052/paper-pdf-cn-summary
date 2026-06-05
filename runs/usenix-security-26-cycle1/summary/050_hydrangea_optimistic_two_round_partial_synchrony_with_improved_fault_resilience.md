## 总体概括

这篇文章的大致领域是 partially synchronous BFT State Machine Replication / consensus，面向 blockchain 类系统中的低延迟提交与 Byzantine/crash 混合故障容忍。

它要解决的问题是：在 partial synchrony 下，传统最优 Byzantine fault tolerance 通常需要 3-round good-case latency；已有 optimistic fast-path 协议如 FaB、SBFT、Kudzu 能在好情况下 2 rounds commit，但会牺牲整体故障容忍。作者提出的问题是，能否同时支持 optimistic two-round latency，并保留较高的 Byzantine 与 crash fault resilience。

作者的核心方法是 Hydrangea：在 \(n=3f+2c+k+1\) 个 parties 中，同时考虑最多 \(f\) 个 Byzantine faults 与 \(c\) 个 crash faults。Hydrangea 在最多 \(p=\lfloor(c+k)/2\rfloor\) 个总故障 parties 的 optimistic 条件下实现 2-round commit；在更一般的最多 \(f\) Byzantine + \(c\) crash 故障下保证 3-round good-case latency（来源：Abstract；Theorem 1）。

重要成果包括：作者证明了一个 near-matching lower bound，即在同一 fault model 下，若 optimistic two-round commit 要容忍超过 \(\lfloor(c+k+2)/2\rfloor\) 个 faulty parties，则不可能同时容忍 \(f\) Byzantine 与 \(c\) crash faults（来源：Theorem 2）。实验上，Hydrangea 在 geo-distributed GCP 部署中相较 Jolteon↘ 与 ByzCrash 降低 latency，并在 failure-free 场景下取得略高 throughput；100-node 部署中，latency 约比 Jolteon↘ 低 20%，约比 ByzCrash 低 10%（来源：正文，Section 1；Figure 4；Figure 5）。

## 1. Introduction

作者首先回顾 BFT SMR 的 safety 与 liveness 目标，并指出大多数 blockchain consensus protocol 工作在 partial synchrony model：GST 前网络可任意延迟，GST 后消息在固定延迟内送达。现有 PBFT、Tendermint、Simplex、Moonshot 等协议在 \(f<n/3\) Byzantine faults 下达到 3-round good-case latency，这一 latency/resilience 组合在 partial synchrony 下是最优的（来源：正文，Section 1）。

随后论文说明已有 optimistic fast-path 协议的限制。Kudzu 在 \(n=3f+2p+1\) 中可在最多 \(p\le f\) faulty parties 时 2-round fast commit，但例如 \(f=p<n/5\) 时，只能容忍少于 20% 总故障，要求超过 80% parties 正常才能 fast commit（来源：正文，Section 1）。直接把 \(f<n/3\) Byzantine-only 协议推广到 \(n=3f+2c+1\) 可容忍 \(f+c\) 总故障，但仍不能实现 optimistic two-round commit。

Hydrangea 的贡献是把 \(f\) 与 \(c\) 作为独立参数：在 \(n=3f+2c+k+1\) 下，optimistic 情况容忍 \(p=\lfloor(c+k)/2\rfloor\) 个 Byzantine 或 crash faults 并 2 rounds commit；一般情况容忍 \(f\) Byzantine 与 \(c\) crash faults 并 3 rounds commit。论文给出的例子是，当 \(f=10\%\)、\(c=34\%\) 时，Hydrangea 在 honest parties 为 83% 时可 fast commit，同时仍容忍最多 10% Byzantine 与 34% crash faults，即 44% 总故障覆盖（来源：正文，Section 1）。

作者还给出 lower bound：在 \(n=3f+2c+k+1\) 且 \(0\le k\le 2f+c-4\)（\(c\) 为偶数）或 \(0\le k\le 2f+c-3\)（\(c\) 为奇数）时，不存在 authenticated partially synchronous Byzantine broadcast protocol 能同时容忍 \(f\) Byzantine 与 \(c\) crash faults，并在超过 \(\lfloor(c+k+2)/2\rfloor\) faulty parties 下实现 optimistic two-round latency（来源：Theorem 2）。

## 2. Technical Overview

本节用 single-value consensus 解释 Hydrangea 的技术直觉，之后再推广到 block sequence。

传统 partial synchrony consensus 在每个 view 中由 leader 提案，通常需要两轮 voting phase：第一轮产生 certificate 并 lock，第二轮 commit。每轮通常收集 \(2n/3\) votes。第一阶段保证同一 view 内 certificate 唯一，第二阶段保证跨 view safety：若某值已 committed，下一 view 的 quorum 会与 locked honest set 相交，迫使 honest leader 延续该值（来源：正文，Section 2）。

作者解释为什么单轮 vote 不能直接 commit：若某 party 收到 \(2n/3\) votes 并 commit，而其他 parties 因 asynchrony 没有看到足够 votes，则下一 view leader 可能从 \(2n/3\) reports 中看不到 lock，从而提议冲突值，导致 safety 或 liveness 问题（来源：正文，Section 2）。

Key observation 1 是：view change 不应只携带 locks，也应携带上一 view 的 vote 信息。这样 leader 可以根据 vote support 重新选择 safe proposal。但在 Byzantine-only \(f<n/3\) 下，Byzantine parties 可 equivocate，例如先投给 \(B\)，view change 时谎称投给 \(B'\)，导致 leader 误判 support（来源：正文，Section 2）。

Key observation 2 是：Hydrangea 利用 Byzantine + crash 混合模型。对于 fast commit，如果某 party 收集 \(n-p\) votes 给 \(B\)，之后 view change leader 至少收到 \(n-f-c\) responses；两者交集至少包含 \(f+p+1\) 个 honest parties，这些 honest parties 会报告曾投给 \(B\)。因此没有其他值能获得同等支持，leader 必须 re-propose \(B\)，从而保持跨 view safety 与 liveness（来源：Figure 1；正文，Section 2）。

## 3. Preliminaries

论文设系统为 \(P=\{P_1,\ldots,P_n\}\)，其中 \(n=3f+2c+k+1\)。最多 \(f\) parties 可 Byzantine，最多 \(c\) parties 可 crash；honest party 始终按协议执行。参数 \(k\) 满足与 Theorem 1/2 相同的范围约束。系统采用 partial synchrony model：GST 前 adversary 可任意延迟 honest parties 之间的消息，GST 后 honest messages 在固定 delay \(\Delta\) 内送达。协议假设 digital signatures、PKI 与 cryptographic hash \(H\)（来源：正文，Section 3）。

### 3.1 Property Definitions

作者定义 partially synchronous Byzantine broadcast 的 Agreement、Validity、Termination；定义 good-case latency 为在 broadcaster honest 且 GST=0 时，所有 honest parties 在 \(R\) synchronous rounds 内 commit。Optimistic good-case latency 进一步要求在至少 \(n_o\) parties honest 且 GST=0 时 \(R\) rounds commit（来源：Definition 1-3）。

Hydrangea 的 upper bound protocol 在 broadcaster/leader honest、\(n-p\) parties honest、\(p=\lfloor(c+k)/2\rfloor\)、GST=0 时达到 optimistic 2-round latency；在更 adversarial 但 leader honest 与 GST=0 条件下达到 3-round good-case latency（来源：正文，Section 3.1）。

作者还给出 BFT SMR 定义：协议将 client requests commit 为 linearizable log，并满足 Safety（同一 log position 不提交不同值）与 Liveness（每个 client request 最终被所有 honest parties commit）（来源：Definition 4）。

## 4. A Lower Bound on Resilience for Optimistic Good-case Latency

本节证明 Hydrangea optimistic resilience 的 lower bound。核心定理说明，在 \(n=3f+2c+k+1\) 且给定 \(k\) 范围下，不存在协议能在容忍超过 \(\lfloor(c+k+2)/2\rfloor\) 个 faulty parties 时仍实现 optimistic two-round good-case latency，同时还容忍 \(f\) Byzantine 与 \(c\) crash faults（来源：Theorem 3）。

证明直觉是用 indistinguishability 构造多个 executions/worlds。作者把 parties 分成 broadcaster \(s\) 与六个互不相交集合 \(A,B,C,D,E,F\)，其中 \(|B|=|C|=|D|=f-1\)，\(|A|=|E|=\lfloor(c+k+4)/2\rfloor\)，\(F\) 大小依 \(c+k\) parity 取 \(c\) 或 \(c-1\)，保证总数为 \(n\)（来源：正文，Section 4；Figure 2）。

在 World 1 中，broadcaster honest 并发送 0，集合 \(E\) faulty，因此 optimistic latency 与 validity 迫使相关 honest parties 在 2 rounds 内 commit 0。World 5 对称地让 broadcaster honest 发送 1，集合 \(A\) faulty，迫使 commit 1。World 2、World 4 通过 Byzantine broadcaster 与 Byzantine sets 模拟 W1/W5 的局部视图；World 3 再组合这些局部视图，使集合 \(A\) 无法区分 W2/W3 而 commit 0，集合 \(E\) 无法区分 W3/W4 而 commit 1，从而违反 Agreement（来源：正文，Section 4；Figure 2）。

该 lower bound 在 \(c=0\) 时退化为 Kuznetsov et al. 关于 optimistic two-round impossibility 的结果，因此是对 Byzantine-only 设置到 Byzantine+crash 混合设置的推广（来源：正文，Section 1；Section 4）。

## 5. The Hydrangea Protocol

本节给出 Hydrangea protocol。目标是在 \(n=3f+2c+k+1\) 下，最多 \(p=\lfloor(c+k)/2\rfloor\) 总故障时 optimistic 2-round commit；一般最多 \(f\) Byzantine 与 \(c\) crash faults 时 3-round good-case commit，并满足 optimistic responsiveness（来源：正文，Section 5）。

### 5.1 Protocol Definitions

Hydrangea 是 view-based protocol。每个 view \(v\) 有 leader \(L_v\)，所有 parties 从 view 1 开始，按证书或 timeout 推进 view。leader rotation 与当前 view 内进展独立（来源：正文，Section 5.1）。

Blocks 组成一条链。高度为 \(m\) 的 block 记为 \(B_m=(b_m,H(B_{m-1}))\)，除 genesis 外都引用 predecessor。block valid 要求 predecessor valid，且 client requests 满足 application-level validity 并与 ancestor blocks 一致。一个 block extends 其 ancestor；两个 neither-extends-each-other 的 blocks 视为 conflict/equivocate（来源：正文，Section 5.1）。

Hydrangea 使用多类 certificates。Block certificate \(C_v(B_m)\) 由同一 view 中足够多 signed votes 构成；weak block certificate \(WC_v(B_m)\) 由 \(f+p+1\) distinct signed votes 构成。Timeout certificate \(TC_v\) 由 \(n-f-c\) distinct timeout messages 组成。Progress certificate \(PC_v\) 可以是 block certificate 或 timeout certificate，用于下一 view 选择 safe block（来源：正文，Section 5.1）。

Safe block selection 的规则是：从 \(PC_v\) 中包含的 block certificates、weak block certificates、highest votes 中选择最高 ranked certificate 对应的 block 作为 safe block。其目的在于保证 leader 只能 propose 一个不会与可能已 committed block 冲突的 extension（来源：正文，Section 5.1）。

### 5.2 Protocol Details

Figure 3 给出 Hydrangea 的完整协议流程。每个 view 包括 Propose、Vote、Direct Pre-commit、Indirect Pre-commit、Timeout、Advance View，以及任意 view 中的 Lock、Direct Commit、Indirect Commit（来源：Figure 3）。

在 Propose 阶段，leader \(L_v\) multicast `propose` 消息，包含 block \(B_m\)、\(PC_{v-1}\) 与 view \(v\)。提议的 \(B_m\) 必须 extend \(PC_{v-1}\) 决定的 safe block。若 leader 是通过 \(C_{v-1}\) 进入 view，则 \(PC_{v-1}\) 是该 certificate；否则使用 \(TC_{v-1}\)（来源：Figure 3；正文，Section 5.2）。

在 Vote 阶段，party 收到 leader 在当前 view 的第一个 valid proposal 后，如果尚未 timeout 到当前或更高 view，且 proposal extends safe block，就 multicast signed vote。若 safe block 是由 weak block certificate 支持的，party 也记录该 weak certificate（来源：Figure 3）。

Commit 分为 fast 与 slow。Fast commit rule：收到 \(n-p\) distinct votes for \(B_m\) in view \(v\) 后直接 commit。Slow commit rule：收到 \(2f+c+1\) distinct commit messages 后 commit。直接 commit 一个 block 后，party 还会 indirect commit 其所有未提交 ancestors（来源：Figure 3；正文，Section 5.2）。

安全直觉是：若某 block 通过 fast commit 被提交，则至少 \(n-f-p\) honest parties 在该 view 投票；之后任何 \(TC\) 中的 \(n-f-c\) timeout senders 与这些 honest voters 至少相交 \(f+p+1\) 个 honest parties，因此 \(PC\) 会包含该 block 的 weak certificate 或更高 ranked certificate，迫使后续 safe block extend 它。若某 block 有 block certificate，则同一 view 中冲突 certificate 因 quorum intersection 不可能存在（来源：正文，Section 5.2）。

通信复杂度方面，timeout messages 需要携带 lock/hwc 与 highest vote，因此 timeout certificates 以及使用 timeout certificate 的 proposal 大小为 \(O(n)\)，proposal 行为通信为 \(O(n^2)\)。在使用 threshold signatures 时，timeout、vote、commit、block certificate forwarding 等也为 \(O(n^2)\)，总体每 view 通信复杂度为 \(O(n^2)\)（来源：正文，Section 5.2）。

参数 \(k\) 控制 crash tolerance 与 fast-path quorum 的权衡：固定 \(n,f\) 时，较小 \(k\) 允许容忍更多 crash faults，但 fast-path quorum \(n-p\) 更大；较大 \(k\) 降低 crash fault tolerance，但提高 optimistic threshold \(p\)，从而减少 fast-path quorum 并加快 optimistic commit（来源：正文，Section 5.2）。

### 5.3 Security Analysis of Hydrangea

安全证明首先建立一组 claims。Claim 5 证明同一 view 中两个 block certificates 不可能认证不同 block，因为两个 certificate 的 voting sets 相交至少包含一个 honest party，而 honest party 每 view 只投一票。Claim 6 证明大小为 \(n-f-p\) 的 honest voter set 与大小为 \(n-2f-c\) 的 honest timeout sender set 至少相交 \(f+p+1\) 个 honest parties，这是 fast commit 跨 view 安全的核心交集性质（来源：正文，Section 5.3）。

Lemma 1 证明：若 honest party 通过 fast commit 直接提交 \(B_m\)，则任意后续 view 的 safe block 必须 extend \(B_m\)。Lemma 2 对 slow commit 给出同样性质。Lemma 3 综合两者，说明任何由 honest party direct commit 的 block 都会约束后续 \(PC\) 选出的 safe block 继续 extend 它（来源：正文，Section 5.3）。

Theorem 4 证明 Safety：若两个 honest parties commit 同一 height 的 blocks，则这两个 blocks 必须相同。证明利用 indirect commit 追溯到 direct committed descendants，再用 Lemma 3 推出不同 view 中的 direct committed blocks 必须在同一链上，因每个 block 只有一个 parent，故同一高度不能出现不同 committed values（来源：Theorem 4）。

Liveness 证明围绕 view advancement。Claim 8-11 与 Lemma 4-5 说明 honest parties 不会停在旧 view，会持续进入更高 view；GST 后若某 view 的 leader honest，则 leader 会在 \(t+\Delta\) 内 propose，所有 honest parties 在 \(t+2\Delta\) 内收到 proposal（来源：正文，Section 5.3）。

Lemma 6 证明：若 GST 后第一个 honest party 在时间 \(t\) 进入 view \(v\)，且 \(L_v\) honest，则所有 honest parties 在 \(t+3\Delta\) 内收到某个 block certificate \(C_v(B_m)\)。Lemma 7 进一步证明所有 honest parties 在 \(t+4\Delta\) 前 commit leader 提议的 block。Theorem 5 得出 Liveness：由于 leader 轮换，GST 后最终会遇到 honest leader，其 proposal 会被 committed（来源：Lemma 6；Lemma 7；Theorem 5）。

论文还明确给出 optimistic good-case latency：在 optimistic 条件下，若额外 \(f+c-p\) 个 parties 也为 proposal 投票且至少一个 honest party 收到这些 votes，则该 honest party 收到 \(n-p\) votes，可在 two rounds 内 fast commit（来源：正文，Section 5.3）。

## 6. Evaluation

实验比较 Hydrangea 与两个 baselines。第一个是 \(n=3f+1\)、容忍 \(f<n/3\) Byzantine faults、3-round good-case commit 的 Jolteon↘。第二个是 ByzCrash，即将该 baseline 扩展到 \(n=3f+2c+k+1\)，容忍 \(f\) Byzantine 与 \(c\) crash faults，但没有 fast commit path，始终 3 rounds commit。作者不比较 Alpenglow，因为其 fault-tolerance claim 会违反本文 lower bound 并可能导致 safety violation（来源：正文，Section 6；Section 7）。

Implementation 方面，作者基于 Jolteon open-source implementation 实现三种协议，只修改 consensus logic，保留 network stack。实现使用 Rust 与 BLS multi-signatures。为聚焦 consensus latency，作者移除了 Narwhal mempool 与 simulated-client process，leader 直接生成参数化 payload 表示 proof of availability (PoA)。每个 PoA 为 190 bytes；block size 最多 800 PoAs，约 153 KB（来源：正文，Section 6）。

Experimental setup 使用 Google Cloud Platform，nodes 均匀部署在 10 个 regions：South Carolina、Oregon、Toronto、Frankfurt、Paris、Stockholm、Warsaw、Israel、Qatar、Sydney。实例为 e2-standard-4，配置 4 vCPUs、16 GB memory、最高 8 Gbps network bandwidth，Ubuntu 22.04。每次实验运行 180 seconds。Latency 定义为 block creation 到被 \(2f+c+1\) parties commit 的平均时间；Throughput 为 committed bytes per second（来源：正文，Section 6）。

Failure-free comparison 中，系统规模为 \(n\in\{10,50,100\}\)。Jolteon↘ 设置 \(f=\lfloor(n-1)/3\rfloor\)；ByzCrash 与 Hydrangea 设置 \(f\approx20\%\)、\(c=20\%\)，剩余分配给 \(k\)，但 \(n=10\) 时使用 \(f=1,c=2,k=2\)。block size 变化到 800 PoAs / 153 KB（来源：正文，Section 6）。

Figure 4 显示 Jolteon↘ latency 最高，因为它需要 3 rounds 且每轮等待至少 67% parties responses。ByzCrash 也是 3 rounds，但只需约 61% parties responses，因此 latency 明显低于 Jolteon↘。Hydrangea 因 optimistic 2-round commit 进一步降低 latency；但相对 ByzCrash 的提升较温和，因为 Hydrangea fast commit 需要约 90% parties votes，常需等待远端 GCP region（来源：Figure 4；正文，Section 6）。

Figure 5 显示 Jolteon↘ throughput 最低，因为其更大的 quorum 与更高 commit latency 降低 proposal/commit 频率。ByzCrash 与 Hydrangea 因只需约 61% votes 即可推进下一 block，且 commit latency 更低，throughput 明显高于 Jolteon↘；Hydrangea 在不牺牲 throughput 的情况下获得最低 latency（来源：Figure 5；正文，Section 6）。

Failure comparison 中，作者在 \(n=50\) 下设置 9 Byzantine failures，且每个 faulty party 位于不同 GCP region。这些 Byzantine parties withholding vote messages，使 optimistic commit 无法发生。Figure 6 显示三种协议的 latency 与 throughput 均较 failure-free 下降；Hydrangea 与 ByzCrash 表现相同，因为 Hydrangea 回退到同样的 3-round path；Jolteon↘ 仍最差，因为它需要收集 67% vote 与 commit messages（来源：Figure 6；正文，Section 6）。

## 7. Closely Related Work

作者将相关工作分为两类。第一类是 classical partial synchrony protocols，例如 PBFT、Tendermint、Moonshot、Simplex 等，可容忍 \(f<n/3\) Byzantine faults 并在 3 rounds commit。这类协议可推广到 \(n\ge 3f+2c+1\) 的 Byzantine+crash 模型，但 favorable conditions 下仍受限于 3-round latency。Hydrangea 的区别是，在保持 Byzantine+crash resilience 的同时提供 optimistic 2-round commit（来源：正文，Section 7）。

第二类是 optimistic fast-path protocols，包括 FaB、SBFT、Kudzu 等，通常在 \(n=3f+2p+1\) 中容忍 Byzantine faults，并在最多 \(p\le f\) faulty parties 时 2 rounds commit。Hydrangea 扩展这一类协议，引入 crash fault tolerance：例如 Kudzu 可视为 \(c=0\) 的配置，而 Hydrangea 可设置 \(k=0\)，得到 \(p=\lfloor c/2\rfloor\) 并同时容忍 \(f\) Byzantine 与 \(c\) crash faults（来源：正文，Section 7）。

作者特别讨论 Alpenglow：其声称同时容忍 <20% Byzantine faults 与 <20% crash faults，并在最多 20% total faults 下 optimistic commit；但作者认为该保证在 partial synchrony 下不成立，并与本文 lower bound 冲突。论文指出 Alpenglow 实际支持的是最多 20% Byzantine faults 的 fast path，或最多 40% crash faults 且无 Byzantine faults 的设置（来源：正文，Section 7）。

### Optimistic fast path in other consensus protocols

作者还比较 synchronous 与 asynchronous 设置中的 optimistic fast path。Thunderella 与 OptSync 在 synchronous setting 下，当至少 \(\lfloor3n/4\rfloor+1\) parties honest 时可 2-round commit。Kursawe 的 asynchronous optimistic Byzantine agreement 在 fast path 中要求所有 \(n\) parties honest。Shrestha et al. 的 optimistic reliable broadcast 在 broadcaster 与至少 \(\lceil(n+2f-2)/2\rceil\) non-broadcaster parties honest 时可 two-round terminate（来源：正文，Section 7）。

## 8. Conclusion

论文总结 Hydrangea 在 partial synchrony 下缓解了 low latency 与 strong fault resilience 的冲突。对于 \(n=3f+2c+k+1\)，Hydrangea 在最多 \(p=\lfloor(c+k)/2\rfloor\) faulty parties 时实现 optimistic two-round commit，并在完整 \(f\) Byzantine + \(c\) crash fault budget 下保证 3-round commit。作者还证明了 near-matching lower bound，说明该结果接近最优（来源：正文，Section 8）。

## 9. Acknowledgment

作者感谢 Victor Shoup 指出早期版本中的 subtle liveness issue，并感谢 Ittai Abraham、Yuval Efron、Ling Ren、Giulia Scaffino、David Yang 的反馈与讨论（来源：正文，Section 9）。

## 10. Ethical Considerations

作者认为该研究关注 theoretical 与 system-level consensus protocol，不涉及 human subjects、personal/sensitive data 或 user interaction，因此没有隐私、同意或直接个人风险方面的伦理问题。作者同时指出，实际部署中仍可能因 implementation flaws、misconfiguration 或复杂环境带来 safety/financial exposure，因此 Hydrangea 应被视为 research prototype，而非 production-ready solution；真实采用前需要工程验证、安全审计与运行防护（来源：正文，Section 10）。

## 11. Open science

作者提供 Hydrangea、ByzCrash、Jolteon↘ 的 reference implementations，以及用于 fault scenarios evaluation 的独立实现，并将这些实现归档到 Zenodo 以保证长期可访问性（来源：正文，Section 11）。