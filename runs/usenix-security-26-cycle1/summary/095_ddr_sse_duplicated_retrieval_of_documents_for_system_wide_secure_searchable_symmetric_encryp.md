## 总体概括

这篇文章的大致领域是 Searchable Symmetric Encryption (SSE)，具体关注 encrypted document search 的 system-wide security：攻击者不仅能看到 encrypted index retrieval 的泄漏，还能看到 actual encrypted document retrieval 的泄漏。

它要解决的问题是：多数现有 SSE 方案只处理 index-only leakage，实际部署中取回文档会额外泄漏 access pattern 和 co-occurrence 信息，从而被 query reconstruction attacks 利用；已有高效 system-wide secure 方案 SWiSSSE 虽然尚未被攻破，但需要每次查询更新 client stash，且 leakage profile 难以精确刻画。

作者的核心方法是 DDR-SSE：将系统拆成 volume-hiding index-only SSE 和新的 encrypted document retrieval 两部分；文档 retrieval 使用 duplicated document storage，每个文档存两份，并在查询时用 keyword-deterministic pseudorandom split 在两份之间取文档，从而把真实 co-occurrence count 近似“uniformize”到 `[0, C[i,j]]` 区间。

重要成果包括：DDR-SSE 只需要 static client state；给出 simulation-based system-wide security proof；在 Enron email corpus 上，bucket size 为 200 或 400 且查询位于 80-100 percentile 频率区间时，作者的强假设 query reconstruction attack 成功率低于 20%；SAP/IHOP 对 DDR-SSE 的 attack accuracy 低于 10%，Jigsaw 约 20%；400K emails、4KB chunks 的实现中，server storage 为 4.4GB，client storage 为 64B，search throughput 为 39K documents/s（来源：Figure 2、Figure 3、Figure 4、正文，Section 5.2）。

## 1. Introduction

### Searchable Symmetric Encryption (SSE)

作者首先介绍 SSE 的基本目标：客户端把 symmetrically encrypted database 外包给第三方服务器，并能进行 single keyword search。理想方案应尽量减少对服务器的 leakage，但完全隐藏泄漏通常需要 ORAM 或 PIR，这些在大规模文档检索上不够实用。

### Index-only SSE and System-wide Leakage

论文指出，大量 SSE 工作只考虑 index retrieval：查询结束时客户端获得 document identifiers，而不是实际文档。这类 index-only SSE 可以通过 duplication technique 抑制 index access pattern，因为 document identifier 通常只有约 8 bytes，重复存储代价很低。但在 end-to-end SSE 中，实际文档通常是 KB 级别，直接按 keyword-document pair 复制文档会造成不可接受的存储开销（来源：正文，Section 1；Figure 1）。

Gui et al. 的 system-wide leakage 视角强调：真实系统必须同时考虑 encrypted index 和 encrypted documents 的 retrieval 泄漏。自然扩展方案，即低泄漏 index-only SSE 加上 naive encrypted document retrieval，会在文档检索阶段泄漏 co-occurrence，从而被 query recovery attacks 利用。若改用 index-only SSE 直接存文档、ORAM 或 PIR，则在 Enron email database 上会带来 4x-800x storage overhead 和 20x-110,000x bandwidth overhead（来源：正文，Section 1）。

### System-wide Secure SSE

作者对比现有 system-wide SSE：CLRZ 已被多种攻击证明不安全；SWiSSSE 通过 delayed pseudorandom write-backs 抑制 document-retrieval leakage，但需要 per-query 更新 client stash，且 leakage 难以精确定义。这引出本文问题：能否设计 practical、system-wide secure、只需 static client state，并且 leakage 可精确分析的 end-to-end SSE？

### 1.1 Our Contributions

DDR-SSE 的贡献包括：提出新的低泄漏 document retrieval 机制；每个文档只存两份，而不是每个 keyword 存一份；通过 pseudorandom retrieval 使 observed co-occurrence counts 近似均匀分布在 `[0, C[i,j]]`，降低攻击者从 co-occurrence 中恢复 query 的能力（来源：正文，Section 1.1）。

DDR-SSE 可与任意满足条件的 volume-hiding index-only SSE 组合，论文实现中使用 XorMM。对 400K emails、4KB chunks、约 1.6GB plaintext emails、32K unique keywords 和 29M keyword-document pairs 的数据，encrypted metadata/index 为 1.3GB，encrypted emails 为 3.1GB，总计 4.4GB；setup throughput 为 900 documents/s，search throughput 为 39,000 documents/s（来源：正文，Section 1.1）。

## 2. Notations and Definitions

本节定义数据库、inverted search index、key-value store 以及 system-wide static SSE 的安全模型。数据库 `DB={di}` 中每个文档有 keyword set `W(di)`；`DB(w)` 表示包含 keyword `w` 的文档集合；inverted index `I(w)` 映射 keyword 到 document identifiers。

### 2.1 System-Wide Static SSE

system-wide static SSE 包含 `Setup` 和 `Query` 两个 client-server protocols。`Setup` 后客户端持有 secret key 和 client state，服务器持有 encrypted database；`Query` 输入 keyword query，输出实际匹配文档，而不仅是 identifiers。正确性要求每次查询返回 `DB(w(qi))`，即 queried keyword 对应的实际文档集合（来源：正文，Section 2.1）。

### 2.2 System-Wide Security for Static SSE

安全性采用 simulation-based definition：如果 honest-but-curious adversary 无法区分真实执行与仅由 leakage function `L=(LSetup,LQuery)` 模拟出的执行，则方案是 system-wide secure。该定义覆盖查询协议的最终 document retrieval phase，因此比 index-only SSE 的安全定义更贴近实际部署（来源：正文，Section 2.2）。

## 3. DDR-SSE for Static Databases

本节给出静态数据库上的 DDR-SSE。作者先给出 black-box 版本 DDR-SSE-FP，再给出基于可调 padding 的 grey-box 优化 DDR-SSE。两者 leakage 相同，但 DDR-SSE 更高效（来源：正文，Section 3）。

### 3.1 Overview of DDR-SSE-FP

DDR-SSE-FP 是 two-stage scheme：第一阶段用 volume-hiding index-only SSE 取回 document identifiers；第二阶段用新的 encrypted document retrieval 取回实际文档。

文档 retrieval 的关键是 duplicated document storage 和 randomized document retrieval。setup 时每个文档 fresh encryption 两次，并存入 key-value store 的两个地址。查询时，对于 identifiers `i0,...,ij`，客户端根据 keyword 生成 deterministic pseudorandom bit `b` 和 split point `k/r`：前半部分从一份副本取，后半部分从另一份副本取；相同 keyword 的重复查询使用相同伪随机选择，避免额外泄漏（来源：正文，Section 3.1）。

作者还要求 document identifiers 先经 PRP 随机化，因为后续 Theorem 3 的 leakage cryptanalysis 依赖 identifiers 的随机分布。为避免最坏情况 volume padding 导致 retrieval 20K 个 4KB emails，即约 80MB 带宽，方案采用 SWiSSSE 风格 bucketization；在 Enron 400K emails 示例中，最大 keyword response volume 约 20K，若只返回 4-byte identifiers，index retrieval 带宽约 80KB，但 document retrieval 直接 padding 会过大（来源：正文，Section 3.1）。

### 3.2 The Setup Procedure of DDR-SSE-FP

Setup 分为五步：随机化 document identifiers；bucketization；构建 encrypted metadata，保存 true frequency 和 padded frequency；调用 `ΠI.Setup` 构建 encrypted inverted index；为每个文档生成两份 encrypted copies 并存储到 PRF-derived addresses（来源：Algorithm 1）。

Bucketization 将 keywords 按频率排序，并按 bucket size `bkt` 分组，使同一 bucket 内 keywords 的 padded response volume 相同。随机 padding identifiers 被追加到 list 末尾；真实 response volume 存入 encrypted metadata，查询后由客户端过滤掉 padding 文档（来源：正文，Section 3.2；Algorithm 1）。

### 3.3 The Query Procedure of DDR-SSE-FP

Query 包含 metadata retrieval、index retrieval 和 document retrieval。客户端先从 encrypted metadata 得到 true response volume `TFw` 和 padded response volume `PFw`，再运行 `ΠI.Query` 得到 `PFw` 个 identifiers。之后对 identifiers 排序，生成 pseudorandom `b` 和 `r`，按 split rule 生成文档副本地址，从服务器取回 ciphertexts 并解密，最后移除 padding identifiers 对应的文档（来源：Algorithm 2）。

### 3.4 Grey-box Modification

DDR-SSE 利用部分 volume-hiding index-only SSE 的 adjustable padding 性质，在 query 时动态指定 padding 到 `PFw`，而不必完全 black-box 使用。该优化不改变 setup procedure 和 leakage，但提升效率。论文还讨论了更省 storage 的变体：不在 setup 中显式存 padding identifiers，而是在 query 时本地 pseudorandom padding；作者没有把它作为主方案，因为安全证明会更复杂（来源：Algorithm 3；正文，Section 3.4）。

作者还比较了其他 leakage suppression 技术：[18] 的 multiple-of-x padding 和 [10] 的 power-of-x padding 不保证多个 keywords 有相同 padded response volume，因此更容易受 volume leakage attacks 影响；PANCAKE 虽也使用 duplication 和 randomized accesses，但目标是抑制 query equality leakage，与 DDR-SSE 正交（来源：正文，Section 3.4）。

### 3.5 System-Wide Leakage of DDR-SSE

Setup leakage 为 `LSetup(DB,bkt)=(|W|, |W{DBbkt}|, |DB|)`：分别泄漏 keyword 数量、bucketized inverted index 大小、文档数量。文档部分因为每个 raw document 存两份，所以 setup 泄漏文档数 `|DB|`（来源：正文，Section 3.5）。

Query leakage 包括 query equality、bucketized query response volume，以及 reduced and pseudorandomized access pattern。Algorithm 4 给出了 leakage function：重复查询复用历史 access pattern，非重复查询根据随机 `b` 和 `r` 在两份文档副本间生成访问集合。Theorem 2 证明 DDR-SSE 在该 leakage profile 下满足 system-wide security（来源：Algorithm 4；Theorem 2）。

Table 1 总结了 asymptotic performance：客户端存储为 `O(λ0+2λ1+λ2)`，服务器存储包括 metadata、两份 encrypted documents 和 XorMM-style encrypted index；query communication 和 computation 均随 bucketized response volume `|DBbkt(w)|` 线性增长（来源：Table 1）。

### 3.6 Instantiation and Performance Analysis

论文用 XorMM 作为 volume-hiding index-only SSE 的具体实例，因为它是 server storage 较小的 state-of-the-art 方案。与 SWiSSSE 相比，DDR-SSE 不需要 client stash，因此 client storage 更小；两者的 communication 和 computation 都与 query response volume 线性相关（来源：正文，Section 3.6；Table 1）。

## 4. System-Wide Leakage Cryptanalysis of DDR-SSE for Static Databases

本节分析 DDR-SSE 的 leakage，并把 [40] 的强 query reconstruction attack 改造成针对 DDR-SSE 的版本。目标是验证 uniformized co-occurrence leakage 是否仍会被攻击利用。实验使用 Enron email corpus（来源：正文，Section 4）。

### 4.1 Discussion of the Leakage Profile

DDR-SSE 仍泄漏 query equality，但这是多数 SSE 方案共有的泄漏。其 volume leakage 被 bucketization 降低为 bucketized response volume，同一 bucket 内 `bkt` 个 keywords 具有相同 padded volume。

核心是 access pattern leakage。若 naive scheme 中两个查询真实 co-occurrence count 为 `c`，DDR-SSE 中 observed co-occurrence count 近似均匀分布在 `0` 到 `c` 之间；并且该值由密钥和 keyword 确定，不是可通过重复查询平均掉的 noise。Theorem 3 给出分布公式，并说明 observed counts 对真实 co-occurrence counts 的信息量显著减少（来源：Theorem 3；正文，Section 4.1）。

对于 variable-length documents，实际实现把大于 4KB 的文档切成 4KB chunks，每个 chunk 继承原始文档 keywords。这会改变 setup/query leakage 中的文档数和 keyword-document pairs，但作者用 Section 4.2 的实验说明这种额外泄漏没有破坏 DDR-SSE 的安全性（来源：正文，Section 4.1；Appendix B.2）。

### 4.2 System-Wide Leakage-Abuse Attacks

攻击设定非常强：攻击者知道真实数据库 `DB`、bucket size `bkt`、查询 transcript，甚至知道 queried keywords 的集合；目标是恢复查询顺序中的具体 keywords。作者强调这比常见 leakage-abuse attack 更强，因为现实攻击通常只能获得与目标统计接近的 auxiliary database（来源：正文，Section 4.2）。

实验流程：使用 Enron emails，GZIP 压缩后若超过 4KB 则切 chunks，所有 documents pad 到 4KB；bucket sizes 为 50、100、200、400；每次发起 1,200 queries，keywords 从 100、95、90、85、80、75 percentile 频率区间选择；每个实验重复 10 次并报告平均 query reconstruction rate（来源：正文，Section 4.2；Figure 2）。

结果显示：`bkt=50` 或 `100` 不足以防御 query reconstruction；`bkt=200` 和 `400` 在 80-100 percentile 查询范围内 reconstruction rate 低于 20%，作者据此认为 DDR-SSE 在该设置下安全。75 percentile 处攻击率上升，作者解释为强攻击假设下攻击者知道 exact database，较小 response volume 使 candidate filtering 更有效（来源：Figure 2；正文，Section 4.2）。

### 4.3 The Other State-of-the-Art Attacks

作者还把 SAP、IHOP 和 Jigsaw 改造成适配 DDR-SSE 的版本，并与 no defense 和 CLRZ 比较。SAP 利用 search pattern 和 volume leakage；IHOP 利用 search pattern 和 access pattern leakage；Jigsaw 更有效利用 query equality leakage（来源：正文，Section 4.3）。

对 DDR-SSE，作者先对 auxiliary database 做 bucketization，再把 off-diagonal auxiliary co-occurrence entries 设为原始值的一半，用来适配 DDR-SSE 的 co-occurrence uniformization。结果显示 SAP 和 IHOP 对 DDR-SSE 的 attack accuracy 低于 10%，Jigsaw 约 20%，显著低于针对 CLRZ 的攻击效果（来源：Figure 3；正文，Section 4.3）。

## 5. Performance Evaluation of DDR-SSE

### 5.1 Experimental Setup

实现采用 Java 单线程，PRF 使用 HMAC-SHA-256，symmetric-key encryption 使用 AES-128-CBC。客户端和服务器在同一程序中实现，没有网络层；作者认为网络延迟不是主要 overhead，这样可以更准确测量密码与数据结构开销。实验机器为 AMD EPYC 7543P 32-Core Processor，950GB RAM（来源：正文，Section 5.1）。

文档预处理使用 Natural Language Toolkit 抽取 keywords，移除 English stop words 和频率高于 5% 的 keywords。emails 经 gzip 压缩，大于 4KB 时切成 chunks；baseline pad 到 4KB，并额外测试 8KB 和 16KB document size。实验 bucket size 设为 `bkt=400`（来源：正文，Section 5.1）。

### 5.2 Benchmarks

Setup time：4KB chunks 下 DDR-SSE setup 用时 447 seconds，其中 430 seconds 用于 XorMM setup；metadata 和 encrypted documents setup 只需 0.3 seconds。8KB 和 16KB chunks 下总 setup time 分别为 448 seconds 和 502 seconds。encrypted documents 构建时间随 chunk size 增长，4KB、8KB、16KB 分别为 16、56、62 seconds（来源：正文，Section 5.2）。

Server storage：实验数据包含 400K documents before chunking 和 20M keyword-document pairs。encrypted metadata 为 1MB，encrypted search index 为 1.3GB，encrypted documents 在 4KB/8KB/16KB 下分别为 3.1GB/6.2GB/12.5GB，总 server storage 分别为 4.4GB/7.5GB/13.8GB（来源：正文，Section 5.2）。

Query response time：DDR-SSE 在 4KB、8KB、16KB documents 下的 end-to-end query throughput 分别为 39K、35K、31K documents/s。作者指出瓶颈主要是 pseudorandom search tokens 的文档检索，而不是解密，因此文档变大后 throughput 下降不剧烈（来源：Figure 4；正文，Section 5.2）。

与 SWiSSSE 比较：在 400K documents、4KB chunks 下，SWiSSSE server storage 为 3.6GB，DDR-SSE 为 4.4GB；SWiSSSE client stash 最多可到 10MB，而 DDR-SSE client storage 为 64B。SWiSSSE setup 为 170 seconds，DDR-SSE 为 447 seconds；SWiSSSE search throughput 为 8.4K documents/s，DDR-SSE 为 39K documents/s；SWiSSSE 还需要每次 query 后约 1 second 的 auxiliary write-backs（来源：正文，Section 5.2）。

与 ORAM/PIR 比较：EnigMap 在 100K documents、0.5KB documents 上 document retrieval throughput 约 8K documents/s，比 DDR-SSE 慢一个数量级且文档更小。Spiral Batch PIR 取回 512 个 8KB documents 需 846 seconds，取回 512 个 16KB documents 需 1,290 seconds，对应 0.61 和 0.40 documents/s，比 DDR-SSE 慢 4-5 个数量级（来源：正文，Section 5.2）。

## 6. Extensions and Future Work

Multi-server DDR-SSE 可以把两份 encrypted documents 分别放在两个不串通服务器上：地址 `F(skF,id||0)` 的副本放 server 1，地址 `F(skF,id||1)` 的副本放 server 2；若再结合 DORY 等 multi-server encrypted inverted index，每台服务器只能看到整体 access pattern 的一部分，因此 leakage 更少。作者将详细 leakage analysis 留作未来工作（来源：正文，Section 6）。

Dynamic DDR-SSE 方面，作者设想在 encrypted inverted index 和 encrypted documents 中预置 dummy entries；insert 替换 dummy entries，delete 把 real entries 转为 dummy entries，并使 search 对同一 keyword 的 access pattern 不受 updates 影响。但 arbitrary updates 下的 dynamic DDR-SSE 仍困难，因为 volume-hiding 与 dynamism 存在冲突，尤其 maximum query response volume 会随更新改变（来源：正文，Section 6）。

## Ethical Considerations

作者认为 DDR-SSE 是 privacy-enhancing cryptographic scheme，可提高外包 encrypted document search 的实用性和安全性。实验使用 Enron email corpus，理由包括缺乏替代真实数据集、该数据集已被前人广泛用于攻击实验、长期公开、可请求移除数据、论文不报告具体邮件内容且结果只依赖统计性质（来源：正文，Ethical Considerations）。

论文也讨论潜在社会影响：DDR-SSE 比 ORAM/PIR 更高效，同时相比 SWiSSSE 有更简单的 leakage profile，有助于降低 secure encrypted computation 的采用门槛，并让安全分析更清晰（来源：正文，Ethical Considerations）。

## Open Science

作者公开了 DDR-SSE 实现和针对 DDR-SSE 的 cryptanalysis attack implementation，Zenodo DOI 为 `10.5281/zenodo.17965794`（来源：正文，Open Science）。

## Appendix A. Additional Related Work

Appendix A 进一步比较 ORAM 和 PIR。ORAM 可降低 access pattern leakage，但通常每取回一个文档需要一轮交互，导致 round complexity 与 retrieved documents 数量线性相关且延迟高；DDR-SSE 查询只需两轮交互，带宽需求更低。PIR 可避免 access pattern leakage，但 single-server computational PIR 每次 document retrieval 需要访问所有文档；DDR-SSE 的访问数只与 result set size 线性相关，代价是保留部分 leakage（来源：Appendix A）。

## Appendix B. System-Wide Leakage Cryptanalysis: Additional Proofs, Results, and Discussion

### B.1 Proof of Theorem 3

Appendix B.1 证明 Theorem 3。核心思路是把两个 keyword 的匹配文档集合视为随机分布的集合，分析 split points `r0,r1` 和 bits `b0,b1` 造成的 observed co-occurrence count。Lemma 1 说明相关随机变量 `s0,s1` 均匀分布；Lemma 2 给出 joint distribution，并指出在 `s0=s1` 时存在有界 bias。Figure 5 用 “same side” 和 “opposite side” 两种情况说明 observed co-occurrence count 的生成方式（来源：Appendix B.1；Figure 5）。

### B.2 Variable-length Documents

Appendix B.2 说明 variable-length documents 的处理会使 setup leakage 泄漏切分后的 keyword-document pairs 和文档数；对于包含被切分文档的 keyword，其 query response volume 和 access pattern 会变大。但作者认为 DDR-SSE 的安全性来自 bucketization、duplication 和 pseudorandomized document retrieval，Section 4.2 的实验已直接在 variable-length preprocessing 后的数据上验证这一点（来源：Appendix B.2）。

### B.3 Trade-offs for Bucketization

Appendix B.3 总结 bucket size 的安全/效率权衡：在 Enron 400K emails 上，DDR-SSE 应使用至少 200 的 bucket size。更大的 bucket size 可增强抗 leakage-abuse attack 能力，但增加通信成本；不过 XorMM encrypted inverted index 使用 power-of-two 大小，在未跨越下一 power of two 之前，增大 bucket size 不会增加 index storage，只会小幅增加通信成本（来源：Appendix B.3）。

### B.4 Leakage: DDR-SSE vs SWiSSSE

作者指出 DDR-SSE 看起来在 leakage-abuse attack 抵抗上优于 SWiSSSE，但两者实验不可直接比较：DDR-SSE 的攻击使用 exact leakage，而 SWiSSSE 的攻击分析不得不采用 pessimistic leakage assumptions。结论是两者提供不同 leakage trade-offs，适合不同场景（来源：Appendix B.4）。