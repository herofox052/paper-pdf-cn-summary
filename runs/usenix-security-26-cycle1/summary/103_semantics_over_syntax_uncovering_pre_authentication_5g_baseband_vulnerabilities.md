## 总体概括

这篇文章的大致领域是 5G UE baseband 安全测试，重点是 5G Standalone 中认证和完整性保护建立之前的 RRC 配置消息处理。

它要解决的问题是：现有 OTA fuzzing、emulation 和 reverse engineering 工作多关注 ASN.1 语法错误、内存破坏或随机/grammar-based mutation，而忽略了“语法合法但语义不一致”的 RRC 消息。这类消息能通过 ASN.1 parsing，却违反 3GPP specification 中的 field constraints 或 cross-field dependencies，从而把 baseband 推入非法状态，引发 assertion failure、modem crash 或 attach failure。

研究动机是：pre-authentication 阶段的 downlink RRC messages 明文且无 integrity protection，附近攻击者可用 rogue gNodeB 和 SDR 发送 crafted messages；如果 UE 对 specification-level semantic constraints 缺少防御性检查，就可能在认证前被触发 DoS。

作者提出 Constraint-Guided Semantic Testing（CONSET）：先把 RRC 消息解码为 IE tree 和 flat field table，再从 3GPP 标准中抽取四类约束：Field Value Range、Field Presence、Intra-IE Dependency、Inter-IE Dependency。前两类从 TS 38.331 确定性提取；后两类用 evidence-bound LLM 从 TS 38.331 与 TS 38.2xx 的自然语言规范中推断，并归一化为 DSL，再生成语法合法但语义违规的最小测试用例。

重要成果包括：在 commercial smartphones 上发现 7 个 previously unknown flaws，其中 3 个 high-severity CVEs，影响 64 个 chipset models 和超过 542 款 commercially available smartphones；在 OpenAirInterface（OAI）UE 2025.w05 上定位 29 个 unique crash sites，其中 4 个已 upstream 修复，另有 1 个 OAI issue 获得 CVE-2025-63356（来源：Abstract；正文，Section 1；Section 6.2；Section 6.3）。CONSET 的 LLM extraction 处理 11,005 个 field pairs，产出 217 个 candidate DSL rules，其中 66 个 intra-IE、151 个 inter-IE，耗时约 1.38 小时、36.43M tokens（来源：正文，Section 5）。

## 1. Introduction

作者指出，现代 5G UE 在认证和完整性保护建立前会处理一系列 downlink RRC configuration messages。已有 OTA 研究表明，附近攻击者可通过 software-defined radio 发送 crafted messages；但既有测试主要围绕 syntax-level mutation 或 memory corruption，而本文关注的 blind spot 是 semantic inconsistencies：消息 ASN.1 结构合法，但字段值、field presence 或跨字段关系违反 3GPP 规范。

论文将 semantic constraints 分成四类：Field Value Range、Field Presence、Intra-IE Field Dependency、Inter-IE Field Dependency。前两类可从 TS 38.331 的 ASN.1 schema 中确定性获得；后两类分散在 TS 38.331 和 TS 38.2xx family 的规范文本中，需要理解自然语言、cross-document references、field aliases、release guards 和 conditional optionals。

CONSET 的核心贡献是把这些规范约束转成 executable testing objectives：用 LLM 在 evidence-bounded 条件下推断 cross-field constraints，用 DSL 表示规则，再生成 syntactically valid 但 semantically invalid 的最小编辑消息。实验显示，该方法在 commercial smartphones 上发现 7 个新漏洞，其中 3 个 CVEs；在 OAI UE 上触发 29 个 unique crash sites，4 个已修复（来源：正文，Section 1）。

## 2. Background

### 2.1 5G Pre-Authentication Attack Surface

5G 系统包含 radio access network、core network 和 UE。本文聚焦 UE baseband 中的 NR stack，包括 PHY/MAC、RLC/PDCP、RRC，以及上层 NAS。认证前，UE 会以 plaintext 且无 integrity protection 的方式处理部分 downlink RRC messages；rogue gNodeB 因此可以注入 syntactically valid inputs（来源：Figure 1；正文，Section 2.1）。

这一攻击面重要在于：攻击者不需要合法 cryptographic keys，只需诱导附近 UE camp 到 fake cell，就能在 pre-authentication window 发送控制面消息。本文的测试目标正是 RRC 层的 field-level semantic consistency。

### 2.2 RRC Specification and Semantic Constraints

5G NR RRC messages 由 TS 38.331 定义，并用 ASN.1 Packed Encoding Rules（PER）编码。ASN.1 能约束语法结构、类型域和 optional components，但许多 UE 行为正确性依赖规范自然语言中的 semantic constraints，例如 Need codes、conditional presence、intra-IE dependencies 和 cross-IE relationships。

因此，一条 RRC 消息可能完全通过 ASN.1 parsing，却违反规范语义。例如字段之间的 identifier 不匹配、optional field 缺失后没有按 Need M/Need R 维护或清除旧值。这类问题可能导致 UE implementation 中的 logic-level failure。

### 2.3 Implementation Flaws in 5G Baseband

作者回顾了两类已知 baseband flaw：memory corruption vulnerabilities 和 non-standard-compliant vulnerabilities。前者来自 unsafe C/C++ memory handling，如 buffer overflow、heap corruption、integer truncation；后者来自实现与 3GPP 标准不一致，如错误处理 mandatory IEs、duplicates 或 invalid headers。

本文强调第三类更细的 logic-level semantic inconsistency：消息语法合法，但违反 field constraints 或 cross-field relations。现有 5Ghoul、LLFuzz 等 OTA fuzzers 没有显式建模 field-to-field semantic consistency，因此难以系统性发现本文研究的漏洞类别。

## 3. Overview

### 3.1 Scope of Our Work

本文范围限定为 5G Standalone 中 integrity protection 启用前的 downlink RRC configuration messages，目标是 UE stack。测试包括 commercial smartphones 的 OTA delivery 和 open-source UE 的 simulation，重点流程是 RRC connection establishment。

不在范围内的内容包括 base station、core network、NAS 后续过程、user-plane traffic、已启用 integrity protection 后的消息，以及 confidentiality/integrity violation。论文主要研究 availability-related flaws，如 crashes 和 attach failures（来源：正文，Section 3.1）。

### 3.2 Threat Model

威胁模型是假设攻击者运行 rogue gNodeB，使用 USRP B210 等 off-the-shelf SDR 和 open-source software，通过更强 downlink signals 诱导 UE camp 到 fake cell。攻击者没有合法密钥，因此只能攻击 pre-authentication 阶段的 plaintext、无 integrity-protected RRC messages（来源：Figure 2；正文，Section 3.2）。

作者指出，本文发现的 semantic inconsistencies 与具体 injection mechanism 正交，因此也适用于更强的直接 OTA injection 或 message modification 攻击模型。

### 3.3 Challenges and Approaches

#### 3.3.1 Bridging ASN.1 Structure with Semantic Constraints

挑战是 ASN.1 decoder 要么暴露 low-level bitstream，要么暴露 high-level object tree，都不适合 constraint-guided mutation。CONSET 引入 dual-abstraction representation：hierarchical IE tree 保存 ASN.1 结构，flat table 枚举 leaf fields，并记录 canonical paths、current values、presence flags 和 ASN.1 domains。这样 mutation engine 可以精准定位字段并保持 re-encoding 合法。

#### 3.3.2 Extracting and Representing Specification Constraints

RRC 约束包括 numeric ranges、presence conditions 和跨 IE dependencies。range 和 presence 可从 TS 38.331 确定性提取；intra-/inter-IE dependencies 分散在 TS 38.2xx 自然语言中。CONSET 用 evidence-bound LLM 读取 curated evidence packs，并通过 deterministic gates 过滤 unsupported inference，最终把规则归一化为 DSL。

#### 3.3.3 Generating Executable Test Cases

约束本身不能直接成为测试。CONSET 的 mutation engine 按 DSL 生成 minimal edits：range 取边界外值，presence toggles optional fields，dependencies 用合法但不匹配的字段赋值破坏关系。每个 test case 保持 ASN.1 schema compliance，并只对应一个 violated semantic rule，便于归因。

## 4. Design

### 4.1 Message Decoding and Representation

CONSET 把每条 RRC 消息解码成两种表示：hierarchical IE tree 和 flat field table。前者保留 ASN.1 grammar、optionals 和 extension markers；后者记录 leaf fields 的当前值、presence 和 TS 38.331 ASN.1 domains。该设计用于支持 field-level mutation，同时保证 re-encoding 后消息仍符合 Unaligned PER 语法（来源：Figure 3；正文，Section 4.1）。

### 4.2 Constraint Acquisition

#### 4.2.1 Semantic Constraint Taxonomy

作者定义四类语义约束：

Field Value Range Constraints：单字段数值范围或 enumerated domain，通常来自 ASN.1 type definitions 或 specification tables。

Field Presence Constraints：optional IE fields 的存在/缺失语义，尤其是 TS 38.331 中的 Need codes，例如 Need M 表示 maintain previous value，Need R 表示 remove previous value。

Intra-IE Dependency Constraints：同一 IE 内多个字段之间的 index bounds、reference bindings 或 logical value relations。

Inter-IE Dependency Constraints：不同 IEs 或 protocol sublayers 之间的 consistency、range alignment 和 state dependencies。

其中前两类来自 TS 38.331；后两类来自 TS 38.331 与 TS 38.213、TS 38.214、TS 38.321、TS 38.322、TS 38.211 等规范文本（来源：正文，Section 4.2.1）。

#### 4.2.2 Deterministic Constraint Extraction

对 Field Value Range，CONSET 从 TS 38.331 中确定性提取 numeric bounds，并映射到 decoded message 的具体 field instance。对 Field Presence，系统提取 optional IE fields 的 Need M/Need R annotations，并通过删除对应字段生成测试，检查 UE 是否正确 maintain 或 clear prior value。

#### 4.2.3 LLM-based Dependency Constraint Acquisition

对 intra-IE constraints，系统从 299 个 candidate IEs 中用 greedy set cover 选出 83 个 target IEs，覆盖 96.38% message fields，并生成 7,019 个 field pairs。对 inter-IE constraints，系统通过 Id/ID 命名模式识别 32 个 reference fields，枚举 3,178 个 cross-IE reference relationships，并通过 greedy selection 达到 94.56% coverage（来源：正文，Section 4.2.3）。

Evidence extraction 使用关键词扫描规范文本，包括 “shall”、“must”、“required”、“if”、“when”、“only if”、“depends on”、“correspond”、“match”等，并提取上下文窗口。字段匹配处理命名变体，但不会仅凭 abbreviation 解析，以降低歧义。

DSL 将约束按 scope 分成 intra-IE 和 inter-IE，按语义分成 ValueDependency 与 RangeAlignment。ValueDependency 支持 EQ、NE、IN、MAP、MOD、MATCH 等；inter-IE 还包括 CrossReference、Association、Conditional 等 predicate。LLM 输出必须经过 field binding、literal validation、canonicalization 三类 deterministic checks；无法明确映射或不满足 ASN.1 domain 的输出被标为 NO_RULE（来源：Figure 4；Figure 5；正文，Section 4.2.3）。

#### 4.2.4 Rule Application and Minimal Edits

给定 decoded message 和 DSL rule，CONSET 规划只修改相关字段的 minimal change。所有 candidate edits 都检查 ASN.1 domains，保证消息可由 pycrate 重新编码。若无法在 domain 内生成 satisfying 或 violating assignment，则跳过该 pair。每个 accepted edit 会记录 field paths、values 和对应 constraint，便于后续归因。

### 4.3 Test Case Generation

CONSET 生成三类主要测试：range tests 把 bounded integer field 设置为 min-1 或 max+1；presence tests 删除 Need M/Need R optional fields；dependency tests 通过合法但不一致的字段值破坏 DSL predicate。示例中，若 SearchSpace.controlResourceSetId 与 ControlResourceSet.controlResourceSetId 原本都为 2，系统可把前者改为合法值 1，同时保持后者为 2，从而制造 inter-IE mismatch（来源：正文，Section 4.3）。

### 4.4 Test Case Execution

执行分为 simulation 和 OTA 两条路径。对 open-source UE，系统用 GDB 捕获 assertion failures、backtraces 和 unique crash sites；对 commercial smartphones，系统通过 SDR-based testbed OTA 发送 test cases，并用 ADB/logcat 监测 modem crashes、resets、persistent misconfigurations、attach failure 等现象。

## 5. Implementation

实现使用 5G SA testbed，并把 5Ghoul downlink hook interface 移植到 2025 line 的 OpenAirInterface（OAI）。hook 插入在 message construction 之后、lower-layer scheduling 之前，因此 registration 和 connection procedures 对 OAI UE 与 commercial devices 保持一致。所有 seed messages 来自 unmodified OAI gNB（来源：正文，Section 5）。

消息 decode/re-encode 使用 pycrate 的 RRC ASN.1 library。value range 和 presence probes 来自 TS 38.331；cross-field dependency extraction 使用 GPT-4o，temperature=0.0。RRC analysis 中，pipeline 处理 11,005 field pairs，包括 1,482 intra-IE pairs 和 9,523 inter-IE pairs，LLM 产出 217 candidate DSL rules，其中 66 intra-IE、151 inter-IE；总 token 约 36.43M，包含 35.09M input 和 1.34M output，耗时约 1.38 小时（来源：正文，Section 5）。

## 6. Evaluation

### 6.1 Experimental Setup

实验机器为 Intel Core i5-12400（6 cores, 12 threads）、48GB RAM、Ubuntu 22.04；LLM extraction 使用 OpenAI API。OTA testbed 使用 USRP B210，实验在无外部 cellular coverage 的实验室中进行，commercial phones 配置为 PLMN MCC 001/MNC 01（来源：正文，Section 6.1；Figure 11）。

评估对象包括 commercial smartphones 的 OTA 测试和 OAI UE 的 simulation。作者聚焦 RRCSetup，因为它发生在 authentication/ciphering 前，并包含丰富 configuration IEs，可触发多个 subsystem。phone failure 的 oracle 包括 adb logcat 中 modem crash/restart、data path freeze、无法 attach 或保持连接；OAI failure 要求 process crash/assert 并有 reproducible backtrace（来源：正文，Section 6.1）。

### 6.2 Commercial Smartphone Vulnerability Discovery

作者测试 10 款 commercial 5G smartphones，覆盖 4 个 chipset families，并通过 Android logcat 监控 modem crash、loss of connectivity 和错误签名（来源：正文，Section 6.2；Appendix Table 5）。

结果发现 7 个 commercial smartphone flaws。MediaTek 上，value range violations 在多个 IEs 中产生 fatal error；MediaTek 还因 intra-IE violations 在 csi-MeasConfig 和 pusch-Config 中触发 crash，并获得 CVE-2025-20644、CVE-2025-20666、CVE-2025-20703，均为 patched。Qualcomm 上，inter-IE tag-Config、ControlResourceSet/SearchSpace 以及 intra-IE srs-Config 触发 modem assertions 或 fatal errors，其中部分 confirmed、rewarded/on patching 或 under review（来源：Table 1）。

 confirmed flaws 影响 64 个 chipset models 和超过 542 款 commercially available smartphones；若设备崩溃后无法重新连接，用户会失去 calls、data sessions 和 emergency communications，通常需要 manual reboot 恢复（来源：正文，Section 6.2；Figure 6）。

### 6.3 OAI UE Vulnerability Discovery

在 OAI UE 上，CONSET 覆盖四类 constraint classes，共识别 29 个 unique crash sites。Table 2 展示 8 个 representative cases：Value Range 在 csi-MeasConfig 导致 MAC common layer segmentation fault，在 pucch-Config 导致 UE MAC assertion；Presence 在 srs-Config 导致 UE power control null pointer/segmentation fault，在 pdsch-servingcellconfig 导致 assertion；Intra-IE 在 srs-Config 和 csi-MeasConfig 中触发 PHY/MAC crash；Inter-IE 在 csi-MeasConfig 和 pdcch-Config 中触发 MAC assertion（来源：Table 2）。

按 constraint class 统计，OAI distinct crash sites 分布为：Value 16、Presence 5、Intra-IE 8、Inter-IE 3（来源：Table 3）。作者与 OAI maintainers 进行了 responsible coordination；截至提交，4 个 fixes 已 merged，1 个 issue 获得 CVE-2025-63356（来源：正文，Section 6.3）。

### 6.4 Constraint-guided Testing vs Enumeration Baselines

作者在 OAI simulation 中比较 CONSET 与 exhaustive pairwise enumeration baseline。两者都操作 RRCSetup，并使用 pycrate re-encoding 和相同 oracle。baseline 枚举两个目标字段的 ASN.1 domains；CONSET 先抽取规范约束，再生成少量 targeted edits。

在 6,000 个 sampled field pairs 上，CONSET 生成 1,458 inputs，耗时 0.76 days；enumeration 生成 30,600 inputs，耗时 15.94 days。若完整枚举 seed RRCSetup 中 939 个字段的全部 pair，约需 2.25 × 10^6 runs 和 1.17 × 10^3 days（来源：正文，Section 6.4）。作者结论是，constraint-guided testing 输入更少、更易归因，也更适合现实 OTA campaign；enumeration 的一些 failure 来自 not implemented/unsupported assertions，更像 developer kill switches 而非 security-relevant issues。

### 6.5 Sanity check: Evidence vs Schema in Rule Extraction

作者评估 evidence 对 LLM 提取 intra-IE field-dependency rules 的影响。固定模型、prompt、temperature 和 post-processing，只改变 evidence：Full Evidence 包含 TS 38.331 ASN.1、field descriptions 和 TS 38.213/38.214/38.321/38.322 snippets；No CrossDocs 只含 TS 38.331；ASN.1-only 只含目标 IE 的 ASN.1 block。

在 1,482 个 intra-IE field pairs 上，Full Evidence 产出 57 个 valid DSL rules；No CrossDocs 产出 9 个；ASN.1-only 产出 0 个。有效 intra-IE DSL rules 中 86.4%（57/66）依赖 cross-document prose，说明 TS 38.2xx 的行为规范对提取 executable semantic constraints 至关重要（来源：正文，Section 6.5）。

## 7. Case Studies

### Field Value Range Constraints Violation

案例字段 startPosition 在 3GPP TS 38.331 Page 827 中的 ASN.1 domain 为 0..5。CONSET 只修改该字段，生成 -1 和 6 两个 out-of-range assignments。pycrate ASN.1 encoder 在安全标志启用时仍接受这些值，因为 constraint object 未设置导致 bound checking 被绕过；OAI UE 解码后没有做 post-decode range validation，使 invalid value 传播到后续计算并 crash（来源：Figure 7；正文，Section 7）。

在 commercial smartphones 上，作者对某 IE 设置 out-of-range value，Wireshark 和 ASN1VE 仍能 parse packet 但提示 warning。两台 MediaTek devices 出现多个 distinct crash points，logcat 记录 modem exception traces 和 abort messages；设备无法 attach，直到 manual reboot。该问题被 MediaTek triage 为 high severity，并分配 CVE-2025-20644（来源：正文，Section 7；Table 1）。

### Field Presence Constraints Violation

作者选择 optional field spatialRelationInfo，从 otherwise valid downlink RRC message 中只删除该字段并发送给 OAI UE。结果是 OAI UE 立即 crash，且 100% reproduction。分析表明，缺少 spatialRelationInfo 导致内部配置状态不一致，后续处理失败；这说明实现隐式依赖标准中的 presence semantics，却未防御性处理 decode 后的语义违规（来源：Figure 8；正文，Section 7）。

### Intra-IE Field Dependency Constraint Violation

在 srs-Config IE 内，nrofSymbols 和 startPosition 受 TS 38.211 §6.4.1.4.1 联合约束：令 Nsymb^SRS 表示 nrofSymbols，loffset 表示 startPosition，规范要求 loffset ≥ Nsymb^SRS - 1，以保持 time-domain mapping 与 slot structure 一致。CONSET 将该关系归一化为 DSL，并把 nrofSymbols 从 n1 改为 n4，保持其他 SRS-Resource 配置不变，从而破坏 intra-IE semantic dependency。该消息在 testbed 中稳定触发 UE crash（来源：Figure 9；正文，Section 7）。

在 Qualcomm commercial smartphone 上，作者还破坏 srs-Config 内另一条 intra-IE dependency，设备复现进入 modem crash，logcat 显示 modem exception traces，且 reboot 前无法 reattach（来源：正文，Section 7；Table 1）。

### Inter-IE Field Dependency Constraints Violation

PDCCH configuration 中，TS 38.213 §10.1 要求每个 SearchSpace 通过 controlResourceSetId 与 ControlResourceSet 关联。原始 RRC message 中两处 controlResourceSetId 一致，例如均为 2；CONSET 把 SearchSpace.controlResourceSetId 改为 11，同时保持 ControlResourceSet.controlResourceSetId 为 2，制造 inter-IE mismatch。该消息在 OAI UE 上可复现 crash（来源：Figure 10；正文，Section 7）。

在 Qualcomm-based device 上，不一致的 SearchSpace 和 ControlResourceSet controlResourceSetId 触发 scheduler receive path assertions，表现为 inter-IE dependency bug（来源：正文，Section 7；Table 1）。

## 8. Discussion and Limitations

### 8.1 Constraint Modeling Scope and Completeness

作者认为四类 taxonomy 覆盖了 3GPP specifications 中常见的 field-level semantic patterns，并与 baseband implementation logic 对齐。但它不覆盖所有可能约束，例如 cross-protocol、temporal、capability-based 或 protocol-state-dependent constraints。当前 DSL 主要表达单条消息内的 field-level constraints，无法完整表达依赖先前 capability negotiation、protocol state、timers 或 message ordering 的规则。

此外，部分 3GPP constraints 通过复杂表格或数学表达式描述，OCR 和解析不一定可靠，可能导致少量 constraints missed（来源：正文，Section 8.1）。

### 8.2 Applicability to Other Protocols

作者将 constraint extraction 初步应用到其他 ASN.1-based 5G protocols：NGAP（TS 38.413）和 F1AP（TS 38.473）。NGAP 提取到 Value 92、Presence 174、Intra-IE 55、Inter-IE 18；F1AP 提取到 Value 277、Presence 211、Intra-IE 45、Inter-IE 11（来源：Table 4）。

这说明 CONSET 的 extraction、DSL representation 和 mutation logic 具有 protocol-agnostic 潜力。但完整测试 NGAP 需要 5G core 与 N2 instrumentation，测试 F1AP 需要 CU-DU split multi-node gNB testbed，因此留作 future work。

### 8.3 LLM Hallucination Mitigation

作者限制 LLM 只用于 intra-/inter-IE field dependencies；numeric ranges 和 presence rules 都从 TS 38.331 确定性提取。LLM 输入是包含 ASN.1 block、field names 和 normative sentences 的 evidence slice；输出必须引用 source text，并通过 scope、citation、domain validity 等 deterministic gates。若证据不足，模型必须返回 NO_RULE。

ablation 显示 ASN.1-only 无法产出规则，cross-document prose 是必要 evidence；同时严格 admission criteria 用于抑制 unsupported inference。剩余风险包括 version drift 和 ambiguous naming，作者通过 version pinning、alias normalization 和 strict gates 缓解（来源：正文，Section 8.3；Section 6.5）。

## 9. Related Work

论文将相关工作分成三类。第一类是 Specification-Guided Analysis，如 Sherlock on specs、Bookworm Game、CellularLint 等，利用 specification text 发现 contradictions、ambiguities 或生成 conformance tests，但通常不系统建模 field-level cross-field semantic dependencies。

第二类是 5G/baseband implementation flaw discovery，包括 reverse engineering、emulation-based testing、OTA fuzzing、5Ghoul、LLFuzz、ChatAFL 等。这些方法能发现 syntax errors、parsing bugs、coverage-driven failures 或 lower-layer issues，但较少针对“语法合法、语义违规”的 RRC constraints。

第三类是其他 5G network components 的测试，如 RANsacked 和 CORECRISIS，分别面向 RAN-core ASN.1 interfaces 与 NAS-layer fuzzing。作者认为这些方法依赖 large-scale fuzzing 或 coverage feedback，在 black-box OTA UE baseband 场景中成本高，而 CONSET 通过 specification-derived semantic constraints 生成 targeted tests。

## 10. Conclusion

论文结论是：3GPP specification text 可以被转换成 executable rules 和 targeted tests，用于发现 5G RRC implementations 中的 logic-level semantic inconsistencies。CONSET 结合 TS 38.331 的 schema-defined constraints 和从 normative text 中挖掘的 cross-field dependencies，并用 DSL 表示，从而生成 syntactically valid but semantically inconsistent messages。

实验结果表明，CONSET 在 commercial smartphones 上发现 7 个 flaws，其中 3 个 CVEs；在 OAI UE 上识别 29 个 crash sites（来源：正文，Section 10）。作者认为这证明 semantic inconsistencies 是现有 OTA fuzzers 容易忽略的一类独立漏洞。

## 11. Acknowledgements

作者感谢 anonymous reviewers，并说明该工作部分受 NSF Grants No. 2228617、2120369、2129164、2148374、2226339 支持。

## Ethical Considerations

作者强调所有 OTA 实验均在 isolated laboratory 进行，不连接 commercial cellular infrastructure，只使用研究团队自有设备；未收集或观察 third-party traffic 或 personal data。测试可能造成 modem crashes、attach failures 等 DoS 条件，但作者仅在 dedicated test devices 上确认复现，并通过 reboot 或 reflashing 恢复。

对 commercial devices，作者遵循 responsible disclosure，向 vendors 私下报告 reproducing inputs 和 diagnostic evidence，并避免公开 exploit-ready payloads。对 OAI UE，作者向 maintainers 报告 reproducible crashes 和 traces，已有若干 fixes merged upstream（来源：Ethical Considerations）。

## Open Science

作者发布三类 artifacts：A1 是带 OAI gNB 的 simulation testbed，并将 5Ghoul-style downlink interception hooks 更新到 2025.w5 branch；A2 是 constraint-driven toolchain，包括 document slicing、field pairing、strong-cue filters、prompt template、batch drivers 和 pycrate-based ASN.1 UPER decode/encode utilities；A3 是 simulation 环境中的 test cases 和 exploit code。作者明确说明 OTA-specific exploits 被 withheld，公开 exploit code 只适用于 simulation，不能 over-the-air 使用（来源：Open Science）。

## Appendix A. Testbed and Tested Devices

OTA testbed 使用 USRP B210 作为 radio front-end，在 Ubuntu 22.04 laptop 上运行 OAI gNB；每台 smartphone 使用 customized SIM card，并通过 USB 连接 host PC 以启用 ADB（来源：Figure 11；Appendix A）。

Table 5 列出 8 款可见 tested smartphones：4 款 MediaTek devices（OnePlus Nord CE 2、Redmi K40、Vivo X90、Vivo X100）、2 款 Qualcomm devices（Asus ROG Phone 5s、OnePlus 13）和 2 款 Google Tensor devices（Pixel 6、Pixel 8a），并给出 CPU、baseband version 和 kernel version（来源：Table 5）。

## Appendix B. From Evidence to Rule: DSL Synthesis

Appendix B 进一步说明 evidence-to-rule 流程：对每个 target field pair，系统组装包含 exact ASN.1 block、canonical field names 和 3GPP verbatim snippets 的 evidence package。LLM 只能基于该 evidence 返回 NO_RULE 或 normalized DSL rule。规则必须有 clear normative cues、same-IE scope、trigger/effect、machine-checkable DSL form 和 citation；否则拒绝。

执行阶段中，engine 对 decoded message M 和 DSL rule r = A ⇒ C 规划 minimal edit，候选编辑要满足 ASN.1 domains，并通过 pycrate re-encode 成 M′。如果无法在当前实例内满足或违反 predicate，则跳过该 pair（来源：Appendix B）。

## Appendix C. Prompt for Evidence Bound DSL Induction

Appendix C 描述 prompt：输入包括 IE name、exact ASN.1 block、two target fields 和 short 3GPP snippets。输出是固定 JSON object，包含 result、type、dsl 和 citations。prompt 强制 evidence-only、normative wording check、same IE scope、explicit direction/trigger、machine-checkable DSL 和 units/enumerants normalization，以防止外部知识和不可执行文本进入规则（来源：Figure 12；Appendix C）。

## Appendix D. Findings from Specification and Implementation

作者指出，TS 38.331 中常见 “may only ...” 表述有歧义，不总是提供明确的 machine-checkable trigger。因此系统把这类描述作为 suggestive evidence，而非 definitive evidence，并要求 ASN.1 satisfiability 与 execution feedback。

在 OAI UE 中，一些 crash 来自 explicit assertions guarding unimplemented/unsupported features。作者扫描 OAI codebase 发现 67 个 “not implemented” assertions；这些 assertion-induced stops 被视为 robustness issues 或 developer kill switches，而不是 attacker-reliably-exploitable vulnerabilities。commercial smartphone OTA 测试中未观察到类似 assertion-driven terminations（来源：Appendix D）。

## Appendix E. Schema-Valid Mutation Baseline under OTA Constraints

作者解释为何不与 ChatAFL、RANsacked 做直接 apples-to-apples 比较：它们依赖 coverage feedback、persistent harness 或 explicit liveness signaling，而本文场景是 proprietary baseband 的 black-box OTA pre-authentication testing，coverage feedback 不可得，且每次测试有 radio reinitialization 和 device reset 成本。

因此作者实现 schema-valid mutation baseline，作为 grammar-aware mutation without semantic reasoning 的代理。按照 5Ghoul 风格，每个 OTA test case 固定 45 秒 timeout；24 小时 OTA budget 约对应 N ≈ 1551 个 transmitted test cases。统一 OTA budget 下，schema-valid baseline 只暴露有限 failure cases，而 CONSET 发现更多样、更可解释的 crash behaviors（来源：Appendix E）。