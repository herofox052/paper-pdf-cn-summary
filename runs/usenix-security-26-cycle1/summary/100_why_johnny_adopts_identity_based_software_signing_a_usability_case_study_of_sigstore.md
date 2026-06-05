## 总体概括

这篇文章的大致领域是 software supply chain security 中的 software signing usability，聚焦 identity-based software signing 工具 Sigstore。它要解决的问题是：legacy key-managed signing tools（如 OpenPGP/GPG）长期存在 key management、signer identification 和 adoption 障碍，而 identity-based signing 虽通过 OIDC、short-lived keys 和 transparency log 降低部分负担，但其真实可用性和组织采用因素尚缺乏实证研究。作者通过对 17 名 industry security practitioners 的 semi-structured interviews，研究 Sigstore 的可用性优势、弱点、工具迁移路径和组织部署语境（来源：Abstract；Section 4.4）。核心发现是：Sigstore 的 ease of use、OIDC keyless identity、short-lived certificates、CI/CD compatibility 和 transparency log 推动采用；但 private/air-gapped deployment、Rekor privacy、rate limits、documentation、enterprise support、integration gaps 和组织风险政策仍限制采用，尤其影响大型或受监管组织（来源：Table 3；Table 4；Section 5）。

## 1. Introduction

论文指出，现代软件复用造成复杂 supply chains，攻击者可能引入未授权代码；software signing 能提供 provenance，即 actor authenticity 和 artifact integrity，是当前最强的 provenance 保证之一。问题在于 signing 的安全效果依赖工具可用性：OpenPGP 等 traditional tools 因 key management 和 verification 难用而阻碍 adoption。Sigstore、OpenPubKey、SignServer 等 identity-based systems 使用 short-lived keys 和 external identity providers 自动化这些流程，但其 usability 对 adoption 的实际影响仍未知。

作者将 Sigstore 作为 identity-based signing 的代表案例，访谈 17 名经验丰富的 security practitioners，提出三项贡献：报告 Sigstore 的困难与优势；分析 practitioners 的 signing tool choices 如何随时间演化；讨论 organizational deployment contexts 如何影响 usability concerns（来源：Section 1）。

## 2. Background & Related Works

### 2.1 Software Signing

Software signing 将 maintainer 的 cryptographic signature 与 software artifact 绑定，用于保证 artifact authorship 和 integrity。实现方式受 artifacts、root-of-trust design（如 PKI）和 ecosystem policies 影响。

#### 2.1.1 Software Signing Tools

论文将 signing tools 分为两类：legacy key-managed tools（如 GPG）依赖 long-lived asymmetric keys，要求 signer 自行管理 key，并常通过其他 signer endorsement 建立 trust；identity-based signing tools 自动化 key management，通过 OIDC/OAuth provider 将 signer identity 与 short-lived ephemeral certificates 绑定。Sigstore、OpenPubKey、SignServer 属于后一类，通常也结合 append-only logs 提供 transparency 和 auditability（来源：Section 2.1.1）。

#### 2.1.2 Tooling Effects on Signing Adoption

已有研究表明 tooling 会影响 signing adoption 和 signature quality；例如 dedicated tools 与更高质量 signatures 相关。但既有研究只高层次指出 usability 重要，缺少关于 identity-based signing 工具哪些设计让其可用或不可用的具体证据。本文的差异在于直接考察 Sigstore 的 formative usability，并把发现转化为设计建议（来源：Section 2.1.2）。

### 2.2 Usability Studies in Software Signing

#### 2.2.1 Usability — Definition and Evaluation Approaches

作者将 usable tool 理解为其功能能有效支持预期目的并实现 product goals。研究采用 formative evaluation，而非 summative evaluation；前者用于给正在成熟的系统提供改进反馈。作者最终用 Cresswell 的 four-factor TPOM framework 解释数据：Technological、Social/Human、Organizational、Macroenvironmental（来源：Figure 1；Section 2.2.1）。

#### 2.2.2 Empirical Studies of Signing Usability

既有 “Why Johnny Can’t Encrypt” 系列研究显示 PGP/OpenPGP 类工具在 key verification、transparency、signing 等方面存在 usability barriers。但这些研究多面向 email/messaging 等 communication contexts 和非专家用户，且集中在 legacy key-managed signing。本文声称是首个针对 identity-based software signing tools 的 usability study（来源：Section 2.2.2）。

## 3. Knowledge Gaps & Research Questions

论文识别的 gap 是：缺乏对 software signing tools 的 formative usability assessment，尤其没有研究 identity-based signing tools。研究问题为：RQ1 询问 identity-based signing tools 的 usability strengths 和 weaknesses 如何影响实践采用；RQ2 询问 practitioners 为什么随时间 adopt、retain 或 replace signing tools（来源：Section 3）。

## 4. Methodology

### 4.1 Rationale for Case Study

作者选择 case study，因为 Sigstore 是一个具有独特价值、可访问数据且参与风险较低的研究对象；case study 能深入分析具体工具在真实使用环境中的 adoption 和 usability factors，而不是做浅层跨工具比较（来源：Section 4.1）。

### 4.2 Case Study Context – Sigstore

#### 4.2.1 Sigstore in Practice

Sigstore 提供 keyless signing：developers 使用 GitHub、Google 等 OIDC identities 认证，而不需要生成和分发 long-lived keys。Sigstore 在 2021 年公开发布后 13 个月内记录了 46 million artifact signatures，并被 PyPI、Maven、NPM、Autodesk、Verizon、Yahoo 等生态或公司采用（来源：Section 4.2.1）。

#### 4.2.2 Sigstore Components & Workflow

Sigstore 的核心组件包括 Cosign、Identity Provider、Fulcio、Rekor、Monitors and Verifiers。工作流是：signer 从 OIDC provider 获取 short-lived token；Fulcio 验证 token 并签发 one-time signing certificate；Cosign 使用 certificate 给 artifact 签名；Rekor 记录 certificate 和 signature；verifier 查询 Fulcio/Rekor 验证 signer identity、certificate status 和 signature integrity（来源：Figure 2；Section 4.2.2）。

#### 4.2.3 Commonality with other Identity-Based Tools

Sigstore 与 OpenPubKey、AWS Signer、SignServer 共享 signer identity management 和 automated key handling 等核心特征；但许多工具不内置 certificate authority 或 transparency log。因此作者把 Sigstore 作为 focal case，同时认为部分观察可迁移到类似 identity-based signing tools（来源：Section 4.2.3）。

### 4.3 Instrument Design & Development

研究采用 semi-structured interviews，以获得长篇、上下文丰富的实践者观点。访谈协议来自 grey literature、Sigstore blogs、usage reports，以及关于 signing primitives 和 empirical signing studies 的 snowball review。最终 protocol 包含 demographics、supply chain risk/signing context、tool usability、adoption rationale、implementation details、challenges 和 switching considerations（来源：Table 1；Section 4.3）。

### 4.4 Data Collection

研究对象是 current/prospective Sigstore users，以及负责 signing compliance 或 infrastructure 的 expert practitioners。作者通过 purposive 和 snowball sampling 招募，初始邀请来自 2023 KubeCon organizing committee / In-toto Steering Committee contacts，最终分析 17 名参与者，来自 13 个公司组织；13 人所在组织使用 Sigstore，2 人使用 internally developed tools，2 人使用 Notary v1 或 PGP signing。访谈通过 Zoom 进行，每次约 50 分钟，并提供 $100 gift card。作者还尝试 follow-on survey，5 个月招募后收到 13 份完成问卷，其中 7 份足够分析，但因样本质量有限未作为主证据（来源：Table 2；Section 4.4）。

### 4.5 Data Analysis

作者先做 interpretive-exploratory thematic analysis，再将 emergent themes retrospectively 映射到 TPOM usability framework。两名 analysts 参与早期 memoing 和 codebook creation；共形成 506 coded memos，整理为 36 个 code categories。之后随机选择未分析 transcript 做 reliability check，percentage agreement 为 89%，随后继续编码剩余 transcripts，并新增 10 个 codes，其中只有 3 个带来新 insight。code saturation 在第 12 次访谈后出现，每次访谈 median 为 15 codes（来源：Section 4.5；Figure 6）。

## 5. Results

### 5.1 RQ1: Strengths & Weaknesses of Sigstore

#### 5.1.1 Sigstore Strengths

Sigstore 的主要优势集中在 Technological 和 Macroenvironmental factors。Technological strengths 包括 ease of use（8 subjects）、short-lived keys/certificates（3 subjects）、signer ID management/OIDC keyless authentication（4 subjects）、compatibility with new technologies（4 subjects）、transparency log（3 subjects）、bundling signatures with provenance attestations（2 subjects）、service reliability（1 subject）。Macroenvironmental strength 是 free/open-source（2 subjects）（来源：Table 3）。

作者强调，ease of use 是最常被提到的优势，尤其是 signing/verification workflow 简单、能通过 GitHub Actions 接入 CI/CD、减少 key distribution。OIDC identity 让 signer identity 管理替代传统 key management；short-lived certificates 降低长期 key 泄露风险；Rekor transparency log 提供 auditability；FOSS 和 public deployment 降低入门门槛（来源：Section 5.1.1）。

#### 5.1.2 Sigstore’s Weaknesses

Sigstore 的弱点主要是 enterprise adoption limitations 和技术成熟度问题。Table 4 总结的困难包括 transparency log constraints（6 subjects）、performance & rate limits（6 subjects）、technical documentation（6 subjects）、integrations & tooling（3 subjects）、support & maintenance（3 subjects）、private instance infrastructure/cost（2 subjects）、Fulcio/timestamping workflow（1 subject）、software libraries（1 subject）、log monitoring burden（1 subject）、regulated organization suitability（1 subject）、community maturity/support（1 subject）（来源：Table 4）。

关键问题包括：public Rekor log 可能暴露敏感 artifact metadata；air-gapped/offline 场景难以使用 transparency log；private Sigstore instance 部署文档不足、社区经验不足、infra 成本较高；large enterprise 面临 rate limiting 和 latency；GitLab/Jenkins、attestation storage、unsupported technologies 等 integrations 不足；Fulcio 的 CA/OIDC intermediary design 和早期 timestamping support 被个别参与者批评；缺少易用 client libraries 导致需要 shell out to CLI（来源：Section 5.1.2）。

#### 5.1.3 Impact of Issues on Sigstore Component Use

参与者使用组件并不均衡：9 人使用 Cosign，9 人使用 Fulcio，9 人使用 OIDC keyless signing/identity manager，8 人使用 Rekor，4 人使用 Gitsign，只有 2 人使用 customized components 和 local Sigstore deployments。Rekor 同时是 adoption driver 和 issue hotspot：8 名 Rekor users 中 3 人仍在 pilot phase。作者还指出，访谈中很少提到 log witnessing 或 monitoring，暗示 practitioners 可能尚未充分理解 transparency ecosystem 的完整使用方式（来源：Section 5.1.3）。

#### 5.1.4 Effects of Organization and Signing Tools on Identified Usability Concerns

Figure 4 显示，不同组织规模的痛点有共性也有差异。large 和 small organizations 都集中报告 private/air-gapped deployments、transparency-log constraints 和 customized/private instance documentation 问题；large organizations 还更常关注 support 和 maintenance；medium/large organizations 更容易遇到 rate limits 和 latency，因为 CI/CD concurrency 更高。large organizations 更可能保留 internal/proprietary solutions 或推迟完全采用 Sigstore，而 small/medium organizations 更容易使用 plain Sigstore 或 hybrid 过渡（来源：Figure 4；Section 5.1.4）。

### 5.2 RQ2: Why Practitioners Change Tools

#### 5.2.1 Drivers of Adoption Among Sigstore Users

Sigstore users 采用 Sigstore 的驱动因素包括 community contribution ties、Sigstore functionalities、regulations/standards、user community/trust、以及对 GPG/Notary 等旧工具的不满。Figure 3 显示，6 名参与者从 no signing 转向 Sigstore，3 名从 GPG/PGP 组合转向 Sigstore，2 名从 Notary 转向 Sigstore，2 名从 proprietary/internal tools 转向 Sigstore，4 名未采用 Sigstore（来源：Figure 3）。

旧工具问题包括：GPG 的 key management、steep learning curve、低 adoption 和现代技术集成差；Notary 的 customer demand、compatibility 和 update frequency 问题；proprietary tools 的 setup complexity。Sigstore 的 OIDC identity、transparency log、container/cloud/SLSA integrations，以及 CNCF 等 foundation governance 增强了信任与采用意愿。EO-14028 等 regulations/standards 也加速了部分组织采用（来源：Section 5.2.1）。

#### 5.2.2 Considerations from Non-Sigstore Users

未采用 Sigstore 的理由多为 organizational 而非 purely technical。Table 5 显示，internal tool users 提到 third-party security risk、organizational use cases、centralized code signing、open-source policy；Notary-v1 user 提到 tool owned by organization；PGP user 提到 Sigstore privacy concerns 和对 Sigstore maintainers 的 trust concerns（来源：Table 5）。

这些 non-users 仍受到 identity-based ideas 的吸引，例如希望把 identity-based features 加入 internal tools，或借鉴 open-source identity-based workflows。但 public instance privacy、第三方开源维护风险、组织 policy 和 compliance posture 阻止了直接迁移（来源：Section 5.2.2）。

#### 5.2.3 Effects of Organizational Context

作者用 Push-Pull-Barrier 框架解释 adoption。Push factors 是旧工具问题，Pull factors 是新工具吸引力，Barriers 是阻碍采用的因素。Figure 5 显示 large organizations 的 barriers 最多，但也同时有 push 和 pull factors。迁移常是 phased introduction：例如 PGP → Sigstore、Notary v1 → Sigstore/Notary v2、internal/proprietary → Sigstore 或 hybrid。作者认为 switching 主要由 human/social push 驱动，如对 legacy workflows 的 frustration；Sigstore features 和 regulation pressure 是次级 pull（来源：Figure 5；Section 5.2.3）。

## 6. Discussion

### 6.1 TRLs and Identity-Based Signing Tools

作者用 Technology Readiness Level（TRL）视角解释 Sigstore maturity。short-lived ephemeral keys、OIDC-based signer identity、GitHub Actions workflows 收到跨组织正面评价，说明这些能力成熟度较高；private/self-hosted deployments 和 regulated environments friction 较多，说明仍需 documentation、reference architectures 和 support pathways。Sigstore 证明 identity-based signing 可规模化运作，但 enterprise deployment models、integrations 和 operational guardrails 是下一阶段成熟度挑战（来源：Section 6.1）。

### 6.2 Transformative Potential

Sigstore 不只是 OIDC-key binding；它还集成 Rekor transparency log，并兼容 attestations、container registries 和 CI/CD workflows。作者认为其 adoption 与 friction 并存，使 Sigstore 成为 identity-based signing 的 living testbed。它已被 Maven、PyPI、Kubernetes 等生态使用，并推动 privacy-preserving transparency 和 diversified identity provisioning 等研究方向（来源：Section 6.2）。

### 6.3 Usability Lessons for ID-Based Signing

作者提炼出若干设计教训：需要 maintained cross-platform integrations，覆盖 CI/CD、registries 和 orchestration platforms；需要 inter-platform standards，统一 transparency events 和 identity assertions；需要更自动化、可靠的 verification workflow；需要 privacy-preserving transparency 机制。Rekor privacy 是突出问题：报告 Rekor concerns 的 6 名参与者中，有 5 名将 privacy 视为重要问题（来源：Section 6.3）。作者还强调 usability 会限制 realized security：如果 transparency log 难以在 corporate/air-gapped contexts 中使用，组织可能禁用或绕过该功能，从而失去 auditability（来源：Section 6.3）。

### 6.4 Contrast to Prior Work

与 prior work 不同，本文不是面向 novices 的 in-vitro encryption usability study，而是面向 expert practitioners、真实 organizational settings 和 software supply chain signing。与既有 secure communication tools 研究类似，本文也发现 integration 和 trust 重要；不同之处在于本文能观察 organizational/regulatory constraints 与 tool migration pathways。作者认为这些发现也可推广到其他 secure software engineering tools，尤其是 ease of use、compatibility、integration flexibility、tool community 和 regulation 对 adoption 的影响（来源：Section 6.4）。

## 7. Threats to Validity

Construct validity 风险来自将 Cresswell health IT framework 用于 software signing，作者通过 inductive theme validation 缓解。Internal validity 风险来自 codebook 主观性，作者用 multiple raters 和 89% agreement 缓解（来源：Section 4.5；Section 7）。External validity 风险包括样本偏向 Sigstore users、样本量较小、expert population 不能代表 novices，以及时间范围限制：访谈在 2023-11-01 至 2024-02-09 进行，Sigstore 后续已变化，但作者认为核心 workflow/components 未变（来源：Section 7）。Positionality 方面，一名作者是 Sigstore contributor；其未参与 research design 或 initial analysis，只在后期提供解释性 insight（来源：Section 7）。

## 8. Conclusion

论文结论是：identity-based systems like Sigstore 确实降低了 legacy key-managed signing 的 key management 和 signer identification 负担；但 adoption 仍由 usability strengths 与 deployment frictions 共同塑造。Identity-based workflows、ephemeral keys 和 CI/CD compatibility 提升可用性；integration gaps、transparency log privacy concerns 和 organizational constraints 仍是关键障碍，尤其对 large enterprises。作者建议 toolmakers 优先改进 official integrations 和 configurable privacy controls，以扩大 verifiable artifacts/attestations 的覆盖并提升 software supply chain security（来源：Section 8）。

## 9. Acknowledgments

作者感谢 17 名访谈参与者，并声明获得 Google、Cisco 和 NSF #2229703 支持；还感谢 figure preparation 和 reviewers feedback（来源：Section 9）。

## Ethical Considerations

研究涉及 17 名 security practitioners 和 13 个组织，潜在风险包括暴露组织 signing practices、deployment weaknesses 或 sensitive security posture。作者通过 informed consent、transcript anonymization、aggregate thematic reporting、data minimization、避免发布具体 system configurations 或 attack vectors 等方式降低风险；IRB 批准编号为 Purdue-IRB-2023-841（来源：Section 4；Ethical Considerations）。

## Open Science

作者根据 USENIX Security open science policy 共享 interview protocol、codebook 等 artifact，但不共享 raw transcripts 或 anonymized transcripts，因为参与者职位高、样本池小，存在 de-anonymization 风险。artifact repository DOI 为 `10.5281/zenodo.17969423`（来源：Open Science）。

## Appendix A. Code Saturation

Appendix A 用 Figure 6 展示 saturation analysis：按访谈顺序累计 unique codes，结果显示第 12 次访谈后不再出现新 unique codes，说明主题达到 saturation（来源：Figure 6）。

## Appendix B. Organizational Demographics

Appendix B 的 Table 6 补充组织人口统计：13 个组织中，小型组织（<100 employees）为 4 个/6 名 subjects，中型组织（<1500）为 3 个/4 名 subjects，大型组织（>1500）为 6 个/7 名 subjects；product areas 包括 digital technology、SSC Security、social technology、dev tools、telecommunications、cloud security、aerospace security、internet services、cloud + OSS security、cloud + dev tools（来源：Table 6）。

## Appendix C. Technical Report

Appendix C 指向扩展版 technical report，包含 traditional software signing workflow、完整 interview protocol、codebooks、code saturation analysis、被主文省略的 survey results、Sigstore component usage、expanded demographics，以及 adoption/consideration factor summaries 等材料（来源：Appendix C）。