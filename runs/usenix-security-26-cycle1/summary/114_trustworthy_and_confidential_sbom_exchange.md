## 总体概括

这篇文章的大致领域是 software supply chain security 中的 Software Bill of Materials (SBOM) 交换、访问控制与完整性验证。它要解决的问题是：SBOM 能提升供应链透明度，但企业和受监管软件供应商往往不愿公开 SBOM 中的 intellectual property、dependency/version、vulnerability 等敏感元数据；同时，现有 SBOM 分发方式难以在跨组织重分发后继续保证 confidentiality、integrity 和 interoperability。

作者提出 Petra，一个 confidential SBOM exchange system。Petra 的核心做法是把 SPDX/CycloneDX 等格式的 SBOM 转换为 format-agnostic 的 SBOM tree，用 Ciphertext-Policy Attribute-Based Encryption (CP-ABE) 和 AES/CP-ABKEM 做 selective redaction，再用 Merkle SBOM tree 和 membership/sameness proofs 保证被删减 SBOM 与原始 SBOM 的对应关系可审计。Petra 还定义了 producer、generator、distributor、consumer、verifier、KMS 等角色，使 redacted SBOM 可以在供应链中组合与重分发。（来源：Figure 1、Figure 2、Figure 3）

实验上，Petra prototype 在 3,380 个 SBOM 上评估；数据集覆盖 1 到 5,002 个 packages，平均 242、median 122、standard deviation 408 packages per SBOM（来源：正文，Section 6.2）。实现包含少于 1,600 行 Python 和少于 190 行 Rust（来源：正文，Section 6.1）。作者报告 redacted SBOM tree 平均存储开销低于 13%，对 medium-sized SBOM（12MB）的示例策略开销分别为 12% 和 51%；encryption/decryption 时间趋势基本一致，其中 intellectual property policy 的平均偏差为 120.05 ms，weaknesses policy 的平均偏差为 1.16 ms（来源：Section 6.2.1、Figure 5、Figure 6）。与 Protobom 相比，Protobom 平均生成的节点数少 93%，反映 Petra 为 fine-grained access control 和 compositional relationship 保留了更细粒度结构（来源：正文，Section 6.2.3）。

## 1. Introduction

论文首先指出 SBOM 因 Log4Shell、SolarWinds 等供应链事件和法规要求而变得重要，但实际采用受到三类障碍限制：data confidentiality、trustworthy SBOM data、interoperable exchange。现有做法多依赖 NDA、license、secure repository 或 publish-subscribe 系统，通常只服务直接消费者，难以处理 downstream redistribution、transitive dependencies 和跨供应商组合。

Petra 的贡献是把“软件组件会被组合和重分发”这一事实扩展到 SBOM 本身。系统层面，Petra 定义抽象 SBOM exchange roles 和 protocols；数据层面，Petra 用 SBOM tree 表示组件及元数据关系，使 redacted SBOM 仍可搜索、合并，并能追踪 dependency origin（来源：Figure 1、Figure 2）。

Petra 的 confidentiality 依赖 selective redaction：供应商可以对不同 SBOM tree 节点设置不同访问策略，即使该 SBOM 被放入另一个供应商的 SBOM 中也保留原访问控制。Integrity 依赖 Merkle SBOM tree：它既支持对 redacted SBOM 的篡改检测，也支持 redacted 与 plaintext SBOM 的 sameness proof。作者强调 Petra 不解决 SBOM completeness/accuracy 的语义验证，而是把 cryptographic integrity 作为 trustworthy SBOM 的基础。

## 2. Related Work

### 2.1 Software Supply Chain Security & SBOMs

这一节把 Petra 放在软件供应链完整性与透明度工作的背景下。in-toto、TUF、CHAINIAC、Sigstore、Binary Transparency 等系统关注构建、发布或二进制分发的完整性，而 Petra 关注 SBOM 内容在 confidentiality 与 transparency 之间的平衡。

作者还讨论 SBOM adoption 的现实问题：Linux Foundation 2022 study 中仅 18% 组织广泛使用 SBOM；另一个 GitHub 开源项目研究只找到 186 个使用 SBOM generation tools 的项目（来源：正文，Section 2.1）。现有 SBOM 标准与工具如 SPDX、CycloneDX、ProtoBOM、bomctl、CycloneDX SBOM Exchange API、GUAC、DBOM 等主要解决格式转换或元数据交换，但通常不能在 SBOM 被重分发后继续提供 fine-grained confidentiality、auditable redaction 和 composition integrity。

### 2.2 Privacy-preserving Data Exchange

作者比较了 PIR、Homomorphic Encryption、Secure Multiparty Computation、TEE 等 privacy-preserving 方案，并解释为什么选择 ABE/CP-ABE：Petra 不需要依赖在线服务来重新分发 SBOM，而是通过 KMS 和属性密钥发放来控制访问。与使用 blockchain、verifiable credentials 和 ABE 的并行 SBOM exchange 工作相比，Petra 目标是和现有工具、软件供应链组件集成，不要求专门 blockchain 基础设施。

## 3. System and Threat Model

本节定义 Petra 的抽象 SBOM exchange system、威胁模型和设计需求。作者采用 NTIA 对 SBOM 的定义：SBOM 是明确描述软件 artifact 的 components、relationships 和相关 metadata 的记录，基础字段包括 supplier name、component name、component version、unique identifiers、dependency relationships 和 SBOM author（来源：正文，Section 3）。

### 3.1 SBOM Exchange Roles and Processes

Petra 的角色包括 Software Producer、Generator、Distributor、Consumer、Verifier 和 Key Management Service (KMS)。Producer 负责创建 artifact 并制定 redaction policy；Generator 基于 artifact 和 dependency 信息生成 SBOM、执行 redaction 并保留访问策略；Distributor 存储或随软件分发 SBOM；Consumer 获取 artifact 和 SBOM，并可能作为 downstream producer 继续组合；Verifier 负责验证格式、内容和未被篡改；KMS 负责认证主体、绑定 attributes、发放/撤销/过期密钥（来源：Figure 1）。

### 3.2 Threat Model

论文把威胁标记为 T1–T7。Integrity 侧包括：producer/generator/distributor 篡改 SBOM data (T1)、split view attack (T2)、redistribution 过程中的 DoS/腐坏 (T3)。Confidentiality 侧包括：未经授权的 SBOM data leak (T4)、dictionary attack (T5)、消费者间 collusion 解密无权访问的信息 (T6)、基于部分可见信息推断隐藏字段 (T7)。作者信任 verifier 和 KMS 正确执行认证、密钥发放、撤销与过期，但把 maliciously crafted SBOM、malicious component detection、generator 工具错误和 redaction policy 是否过严排除在范围外。

### 3.3 Design Requirements

功能需求包括 Relational SBOM Representation (F1)、SBOM Composability (F2)、Indexability (F3)。Confidentiality 需求包括 Semantic confidentiality (C1) 和 Collusion Resistance (C2)。Integrity 需求包括 Sameness (I1)、Redistribution Congruence (I2)、Non-equivocation (I3)。这些需求直接对应 Petra 后续的 SBOM tree、CP-ABE redaction 和 Merkle proof 设计。

## 4. Foundational Data Structures

本节介绍 Petra 的三阶段数据结构：先把文本 SBOM 转成 SBOM tree，再做 attribute-based redaction，最后构建 Merkle SBOM tree 以支持完整性与 sameness 检查。

### 4.1 SBOM Tree

Petra 把 SBOM 看成关于 artifact 的 claims 集合，并拆成两类节点：Complex nodes 表示复合 claim，例如 dependency 的一组 metadata；Field nodes 表示单个字段 claim，例如 license、name、version。SBOM tree 的根节点是 SBOM node，包含可索引的唯一标识。这个结构保留 dependency 与 metadata 的关系，支持把一个 SBOM 插入另一个 SBOM 中作为 complex node，从而满足 F1/F2（来源：Figure 2）。

### 4.2 Attribute-Based Redaction

Petra 使用 Ciphertext-Policy Attribute-Based Encryption (CP-ABE) 做 selective redaction。每个节点附带 access policy；消费者的 decryption key 绑定其 attributes。为了降低 CP-ABE 成本，Petra 使用 CP-ABKEM：为每种 distinct node access policy 生成随机 AES key，用 AES 加密对应节点，再用 CP-ABE 加密 AES key。这样同时获得 CP-ABE 的 fine-grained access control 和 AES 的效率（来源：Figure 2b）。

Petra 不加密 complex node 的 child references，因为系统需要暴露结构关系来支持 composition 和 sameness verification。作者承认这会泄露一定结构信息，但字段值仍由非确定性加密保护。

### 4.3 Merkle SBOM Trees

Petra 用 Merkle tree primitives 适配不规则 SBOM tree。Merkle root 可作为 redacted SBOM 的 content-addressable identifier，并支持 membership proof。Petra 先对 plaintext SBOM tree 的 commitments 做 Merkle hash，再对 attribute-based redacted tree 做第二次 Merkle pass，从而检测 redacted tree 篡改，并证明某个节点属于该 SBOM（来源：Figure 2c）。

### 4.4 Building Merkle Redacted SBOM Trees

具体构造中，Field nodes、Complex nodes、SBOM nodes 都分别有 plaintext commitment hash 和 redacted hash。redacted hash 绑定 redaction indicator、access policy、encrypted content 和 plaintext commitment。salt 用于缓解字段值 keyspace 小导致的 dictionary attacks。SBOM node 还签名整个 redacted structure 和 per-policy encrypted AES keys，以支持 authentication、indexability 和 integrity checking（来源：正文，Section 4.4；Figure 3）。

## 5. Petra Processes

本节说明 Petra 的协议流程，包括 setup、generation、distribution、consumption/verification 和 redistribution/composition，整体流程由 KMS、generator、producer、distributor、consumer 协作完成（来源：Figure 3）。

### 5.1 Redaction Setup

KMS 在启动时运行 CP-ABE setup，生成 public parameters 和 master key，并为 generator、producer 生成签名密钥。Consumer 通过 OIDC 等方式向 KMS 认证身份和 attributes，KMS 发放绑定 attributes 和 expiry time 的 secret decryption key。当前实现中 temporal attributes 的粒度为一个月（来源：正文，Section 5.1）。

### 5.2 Redacted SBOM Generation

Petra 依赖已有 SBOM generation tools，如 Trivy，生成 SPDX 或 CycloneDX 等 legacy SBOM，然后 generator 按 Algorithm 1 把 artifact 和 dependency SBOMs 组合成 PlainSBOM，计算 sameness proof，按 policy 加密，再 Merkelize 并签名（来源：正文，Algorithm 1/Section 5.2）。

access policy 被表示为 access tree，包含 threshold gates、user attributes 和 time window。Figure 4 的例子中，dependency version number 可由 FEDRAMP-approved vulnerability scanner、auditor 或 federal agency 在特定时间窗口访问（来源：Figure 4）。生成完成后，producer 通过 sameness proof 检查 redacted SBOM 是否遵守预期 policy，并 countersign redacted SBOM。

### 5.3 SBOM Distribution

Producer 把 redacted SBOM 和可解析索引值（例如 pURL）交给 distributor，使消费者可以发现目标 artifact 的 SBOM。Distributor 可验证 generator signature 和 producer countersignature，以确保只提供 authenticated SBOM（来源：正文，Section 5.3）。

### 5.4 SBOM Consumption & Verification

Consumer 首先验证 producer countersignature 和 generator signature；随后用自己的 SKA 解开有权限访问的 AES keys，遍历 redacted SBOM tree，只解密满足 policy 的节点，其他节点保持 encrypted。最后，consumer 可对指定字段 f 计算 membership proof，检查 generator 是否遗漏了信息；有完整权限的 trusted verifier 可以解密全量 redacted SBOM 并验证 sameness 与 redistribution congruence（来源：正文，Algorithm 2/Section 5.4）。

### 5.5 Re-distribution & Composition

Petra 支持把一个 redacted SBOM 放入另一个 SBOM 中，这是软件依赖和 downstream redistribution 场景的关键。对于不是当前 generator 生成、而由 producer 提供的 dependency SBOM，Petra 在 composed SBOM 的 sameness proof 中纳入被插入 redacted SBOM 的 root proof 值，再把更新后的 proof 嵌入父 SBOM 的 Merkle 结构中。这样上层 producer 可验证 composed SBOM，而不需要知道被插入 SBOM 的 plaintext（来源：正文，Section 5.5）。

## 6. Implementation and Evaluation

### 6.1 Implementation

Petra 的 SBOM parsing 和 tree construction 用 Python 实现，CP-ABE 和其他 cryptographic routines 用 Rust 实现，并通过 Maturin 与 PyO3 绑定。实现使用 vendor-provided SBOM libraries 支持 SPDX 和 CycloneDX translation。总代码量少于 1,600 Python LoC 和少于 190 Rust LoC（来源：正文，Section 6.1）。

artifact indexing 使用 Package URLs (pURLs)。KMS 基于 Sigstore 扩展，允许 Sigstore identity proofs via OIDC 同时携带 user attributes；基础属性包括 username 和 domain，例如 `foo@bar.com` 被拆成 `user:foo` 与 `namespace:bar.com`。KMS 还可根据 OIDC token claims 添加 workload identity 或 account-specific attributes（来源：正文，Section 6.1）。

### 6.2 Performance Evaluation

评估关注三类 overhead：regular SBOM 转 SBOM tree 的时间、redacted SBOM 相对 regular SBOM 的存储开销、以及 Redacted SBOM 中 encryption 与 property verification 的时间。实验环境为 2.10 GHz Intel Xeon E5620、256 GB RAM、Ubuntu 22.04.2 LTS Docker container、Rust 1.75.0 和 Python 3.10（来源：正文，Section 6.2）。

评估策略来自文献中识别的两类敏感 SBOM 信息：proprietary information 和 weaknesses information；它们分别映射到 dependency claims 与 vulnerability claims 等 SBOM claim types（来源：正文，Section 6.2；Appendix B）。数据集来自既有 SBOM quality literature，normalize 和 de-duplicate 后包含 3,380 个 SBOM，既有 generated SBOM，也有 in-the-wild SBOM collections；每个 SBOM 覆盖 1 到 5,002 个 packages，平均 242、median 122、standard deviation 408（来源：正文，Section 6.2）。

#### 6.2.1 Storage Overhead

作者测量不同 policy 下 Petra tree 相对非加密 SBOM 的大小。结果显示 redacted SBOM trees 平均存储开销低于 13%；对 medium-sized SBOM（12MB），两种 illustrative policies 的开销分别为 12% 和 51%。作者认为这对 confidential SBOM exchange 是可接受的，但也指出复杂 policy 会显著增加 ciphertext 和 tree size，可能使 Petra 不适合高度复杂的访问场景（来源：正文，Section 6.2.1）。

#### 6.2.2 Performance Overhead

作者分解测量 tree construction、encryption、Merkle hashing 等 processing passes。Figure 5 和 Figure 6 显示 intellectual property policy 与 weaknesses policy 下 SBOM encryption timing；decryption cost 与 encryption time 基本一致。intellectual property policy 的 decryption/encryption 平均偏差为 120.05 ms，weaknesses policy 为 1.16 ms（来源：Figure 5、Figure 6）。Figure 6 中少量 SBOM 出现 timing discontinuity，作者推测是超过 440K nodes 的大型 SBOM 触发 CPU cache capacity 之外的额外内存访问（来源：正文，Section 6.2.2）。

#### 6.2.3 Comparison with Protobom

Petra 与 Protobom 比较时，仅使用数据集中 Protobom 支持的 SPDX 2.3 SBOM。结果是 Protobom 平均生成的 graph nodes 比 Petra 少 93%。作者解释这不是单纯性能优劣，而是设计目标差异：Protobom 优先 format translation efficiency，Petra 则保留更细粒度的 compositional relationships，以支持 fine-grained access control（来源：正文，Section 6.2.3）。

### 6.3 Practical Evaluation

Petra 的设计来自与 Intel Labs 中管理 large-scale SBOMs 的 enterprise team 的研究合作。企业反馈强调 KMS 和 verifier 是实际部署的基础组件：它们使密钥发放和组织授权策略集中管理，减轻 producer/consumer 直接处理 cryptographic keys 的负担。但作者也指出，单独的 KMS/verifier 不足以提供 fine-grained access control，也不能让 SBOM 在重分发后继续独立验证；Petra 的分布式 decryption 和 verification 设计正是为了解决这一点（来源：正文，Section 6.3）。

## 7. Security Analysis

本节把 Section 3.2 的 T1–T7 威胁映射到 Petra 的完整性与机密性机制。总体上，攻击分为两类：generator/distributor 破坏 SBOM integrity 以误导消费者，以及 consumer 在无权限情况下试图获取 redacted 信息。

### 7.1 SBOM Integrity Attacks

对于 tampering with SBOM data (T1)，Petra 通过 sameness property、Merkle trees 和 membership proofs 让 plaintext 与 redacted SBOM 之间的结构变化可检测；但若消费者无权解密某些字段，其无法区分“字段被删除”与“策略更严格”的情况。对于 split view attacks (T2)，Petra 依赖 Merkle root、signature/countersignature 和可选 public transparency log，使不同消费者可发现同一 artifact 对应不同 SBOM root 的情况。对于 downstream redistribution corruption (T3)，redistribution congruence property 允许有足够访问权限的消费者检测重分发中的篡改（来源：正文，Section 7.1）。

### 7.2 SBOM Confidentiality Attacks

对于 unauthorized SBOM data leaks (T4)，Petra 通过 selective encryption 限制 transit 和 at rest 阶段的明文暴露。对于 dictionary attacks (T5)，Petra 在 sameness proof 中使用 random salt；当前实现的 nonce keyspace 为 256 bits，使攻击者即使枚举有限字段值，例如 SPDX license list 的 677 个 license，也难以穷举 salt 空间（来源：正文，Section 7.2）。

对于 collusion (T6)，CP-ABE 要求单个 decryption key 满足 policy 的 N:N attribute 组合，抵抗只有部分权限的消费者合谋。对于 inference attacks (T7)，Petra 区分 Intra-SBOM 与 Inter-SBOM inference：结构可能泄露某些 complex field 的存在模式，但 leaf nodes 使用 uniform、non-deterministic encryption；跨 SBOM 场景中，非确定性且 policy-dependent 的加密降低了节点相关性的可推断性（来源：正文，Section 7.2）。

## 8. Discussion

作者讨论 Petra 的限制与未来方向。首先，Petra 的 cryptographic guarantees 不依赖 SBOM 本身质量，但也不能保证 SBOM completeness 或 accuracy；提升 SBOM quality 可支持更丰富的 redaction policy。其次，Petra 可扩展到 VEX、OpenVEX、SLSA 等供应链元数据，但这些格式结构和语义差异会带来新的加密与一致性挑战。

对 software update history，作者认为当前 composition 机制不足以表达长期演化，需要支持 append、erase、replace 的底层结构，例如 Merkle2。对 policy updates post-publication，Petra 可只重加密 policy 改变的节点并更新相关 Merkle proofs；字段级 policy 变化不需要重新 redistribution，但结构变化仍需要重分发。对 semantic-aware policies，作者承认 Petra 当前把 SBOM 作为 non-semantic tree 处理，弱策略可能保留密码学正确性但降低 SBOM utility；未来可在 Petra 之上加入 semantic-aware SBOM translation。作者还讨论 consumer-defined policies 和进一步隐藏结构的 confidentiality properties，但指出这会增加部署复杂性。

## 9. Conclusion

论文提出第一个 formally-defined abstract SBOM exchange model，并在此基础上设计 Petra，实现 confidential SBOM exchange，同时保持与现有 SBOM 工具和分发努力的兼容性。Petra 通过 SBOM tree、CP-ABE selective redaction、Merkle sameness/membership proofs、KMS 和 verifier，把 confidentiality、integrity、composition、redistribution 放在同一个系统中处理。作者认为 Petra 可与行业和开源 SBOM distribution efforts 集成，并正在推动相关结构和流程进入开源项目（来源：正文，Section 9）。

## A. Ethical Considerations

作者认为 Petra 主要伦理收益是让 software producers 在保护 intellectual property 和 vulnerability information 的同时，仍通过 auditable SBOM exchange 提供 accountability。Petra 不应成为任意限制信息访问的工具，因为 authorized verifiers 仍可验证完整性；但它也不判断 redaction policy 是否过严，这仍属于 governance 和 compliance 责任。受影响方包括 producers、consumers、verifiers、generators、distributors 和 KMS：producers 获得更安全的 SBOM 分享方式，consumers 获得对 redacted SBOM faithful correspondence 的更强保证，verifiers 可在不要求全局公开的情况下进行审计，distributors 不需要保存 plaintext SBOM，KMS 管理密钥但不需要访问 SBOM contents（来源：正文，Ethical Considerations）。

## B. Open Science

作者声明 Petra artifacts 开源，包含 source code 和 evaluation，采用 Apache License 2.0，并提供 Zenodo DOI；实验使用的 bom-shelter dataset 也通过 Zenodo 发布（来源：正文，Open Science）。

## Appendix

### A. SBOM Example

Appendix A 给出 SPDX 格式的 hello package SBOM 示例，包含 source file `hello.c`、Makefile、compiled binary `hello`，所有文件使用 GPL-3.0-or-later license，并包含 checksums 与文件关系，说明 binary 由 source code 和 Makefile 生成（来源：Figure 7）。

### B. SBOM policies

Appendix B 给出两类 Petra policy：Figure 8 用于限制访问可能暴露 software artifact weaknesses 的信息；Figure 9 用于限制访问 artifact proprietary information（来源：Figure 8、Figure 9）。