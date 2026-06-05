## 总体概括

这篇文章的大致领域是 Cyber Threat Intelligence (CTI)、Security Information and Event Management (SIEM) 检测规则生成，以及面向安全任务的 Large Language Models (LLMs)。

它要解决的问题是：Cyber Threat Reports (CTRs) 中包含大量攻击行为、shell commands 和上下文语义，但这些信息通常是 high-level、非结构化、面向人类分析员的文本；而 Sigma rules 是 machine-level、可部署到 SIEM 的检测逻辑。直接让通用 LLM 从 CTR 生成 Sigma rules 会遇到语义断层、命令变体泛化不足、Sigma 语法和字段约束不熟悉等问题。

研究动机是：作者分析认为 Yara 和 Snort 不适合主要从 CTR 文本生成，因为 Yara 需要代码级特征，Snort 依赖短生命周期网络 IoCs；相比之下，Sigma 面向日志行为检测，尤其适合 shell command execution。作者分析 1,239 条开源 Yara rules 后发现只有 2 条能从对应报告中获得全部必要检测细节，同时其数据集中超过 94% 的 CTR 含有完整 shell commands 和上下文描述，因此 CTR-to-Sigma 是更合理目标（来源：正文，Section 1）。

作者的核心方法是 SIGMERGE，一个端到端 CTR-to-Sigma 框架。它采用 semantic descent 思路，把任务分为三个层级：high-level 的 CTR 文本信息抽取、intermediate-level 的外部安全知识增强 attack description、machine-level 的 Sigma rule generation（来源：Figure 1, Figure 3）。三个主要模块分别是：Information Extraction、Attack Description Generation、Sigma Rule Generation。

重要成果包括：作者构建 7 个数据集，使用 23 个指标、16 个 baselines 和 13 个 LLMs 进行评估，并做了 10 个与真实 SIEM 集成的 case studies；SIGMERGE 在 TTPs extraction、command extraction、attack description generation 和 Sigma rule generation 上均优于 baselines，并已有 4 条 novel Sigma rules 被官方 Sigma repository 接受（来源：Abstract；Table 1；正文，Section 1）。

## 1. Introduction

论文首先说明 CTRs 在现代防御中的价值：它们记录攻击意图、行为和命令，是识别新兴威胁的重要情报来源。但现有 CTR 分析工作多输出 entity、attack graph 或 MITRE ATT&CK TTPs，主要服务人类分析员，不能直接生成机器可执行的检测规则。

作者讨论三类规则的适用性：Yara 依赖代码级签名，Snort 依赖 IP、protocol 等短生命周期网络指标，Sigma 则面向安全日志中的行为检测，特别是 shell command execution，因此更适合从 CTR 生成。作者指出 Sigma rule generation 的核心困难包括三点：rule suitability、semantic disconnect、domain-specific constraints。

SIGMERGE 的贡献包括：首次系统分析 CTR-to-Sigma 的适用性；提出 semantic descent 三层框架；设计评估 Sigma rules 的结构正确性与字段级准确性指标；构建 7 个标注数据集；在 23 个指标、16 个 baselines、13 个 LLMs 上评估；在 10 个真实报告上复现实验并接入 SIEM；向官方 Sigma repository 贡献并被接受 4 条规则（来源：正文，Section 1）。

实验摘要中给出的关键结果包括：TTPs extraction 相对 baselines 在 tactics 和 techniques 上分别提升 75.50% 和 86.52%；command extraction F1 为 98.93%；attack description generation semantic similarity 达 89.76%；Sigma rule generation 相比 DeepSeek-V3 rule completeness 提升 33.17%，并有 2.85× speedup（来源：正文，Section 1）。

## 2. Background and Motivation

### 2.1 CTRs-to-Sigma Translator

这一节给出背景：CTRs 记录真实攻击活动，包括 attacker actions、executed commands 和 operational intent。GreyNoise 报告称 80% 的 malicious activity surges 会比相关 CVE disclosure 最多早 6 周出现，说明 CTR 往往包含早期威胁线索（来源：正文，Section 2.1）。

作者提出三个观察，对应 SIGMERGE 的三层设计：第一，CTRs 中常嵌入完整 shell commands，但命令可能因系统、版本或混淆而形式多样，因此需要精确抽取命令和 TTPs；第二，同一攻击目标可由多种命令实现，单靠 literal command 容易生成脆弱规则，因此需要 CWE、CAPEC、CoA、Mitigation 等 external security knowledge；第三，通用 LLM 容易生成语法错误或字段不完整的 Sigma rules，因此需要 retrieval-augmented generator 注入 Sigma domain expertise。

### 2.2 Shell Commands Analysis

作者定义 shell command 是由 utility、options、parameters 组成的命令行指令，其恶意性依赖上下文。例如同一个命令在管理任务和攻击任务中可能语义不同。

TTPs 使用 MITRE ATT&CK taxonomy。论文强调 command 的意图通常由前置 TTP context 决定，单独分析命令会产生歧义。Attack Descriptions 则补充 TTPs 缺少的防御维度：CWE 解释 weakness，CAPEC 描述 attack pattern，CoA 描述 detection observable，Mitigation 描述防御策略。这些知识共同构成 intermediate representation。

### 2.3 A Real-World Motivating Example

作者用一个禁用 Windows Defender GUI 的真实 CTR 片段说明 SIGMERGE 的处理流程：从 CTR 中抽取 T1562.001 和 TA0005，以及命令 `powershell.exe Uninstall-WindowsFeature -Name Windows-Defender-GUI`；再检索 CAPEC、CWE、Mitigation、CoA 等知识生成 attack description；最后生成 Sigma rule，并可转换为 Elastic KQL query（来源：Figure 2）。

这个例子说明 SIGMERGE 不只是解释命令，而是把 CTR text 转换成可部署到 SIEM 的检测逻辑。

## 3. Threat Model

论文定义三类实体：Attacker、Security Analyst、Defender。

Attacker 可以进行 reconnaissance、initial access、command execution 等攻击行为，并留下 host/network monitoring 可捕获的痕迹，但不能篡改 CTR 或干扰 analyst/defender workflow。Security Analyst 通过标准取证流程重建攻击行为，作者假设 analyst 产生的 CTR 是可信且忠实反映攻击行为的。Defender 接收 CTR，希望把报告转化为可部署到 SIEM 的检测规则，但不手工重建攻击或编写 Sigma rules；SIGMERGE 负责从 CTR 中处理命令证据并生成可转换为 Splunk 或 Elastic query 的 Sigma rules。

## 4. SIGMERGE: Detailed Construction

这一节是论文方法主体。Figure 3 给出整体架构，包括 Module A: Information Extraction、Module B: Attack Description Generation、Module C: Sigma Rule Generation（来源：Figure 3）。

### 4.1 Problem Formulation and Overview

作者形式化三个子问题。

Information Extraction 中，CTR 被表示为句子集合，系统对每个句子抽取 MITRE ATT&CK tactics、techniques，以及 shell command set。Attack Description Generation 中，系统基于当前句子和此前抽取到的 techniques，从外部知识库中检索 CoA、CWE、CAPEC、Mitigation，并生成结构化 textual attack description。Sigma Rule Generation 中，系统从 command-to-Sigma corpus 构建 ParamCache，在生成时检索 top-k 相似命令对应的 adapter parameters，以增强 base LLM 并输出 Sigma rule。

### 4.2 Information Extraction

该模块解决 Challenge I，包含 TTPs extraction 和 command extraction。

TTPs extraction 使用 multi-subsequence modeling framework。模型先用 BERT 获取 token embeddings，再对每个 token 构造局部 subsequence window，通过 dual-attention、forward/backward memory propagation、gated interaction unit (GIU) 捕获 attack elements 的组合语义，最后预测 tactic 和 technique distributions（来源：Figure 3；正文，Section 4.2）。

Command extraction 针对真实 shell commands 语法不规则、边界难识别的问题。作者使用 LoRA fine-tuning 将 base LLM 调整为专用 extractor `Lc`。训练数据来自 Atomic Red Team、Metta 和 PowerShell，并通过 LLM rewriting 扩展不同句式、命令位置和多命令场景（来源：正文，Section 4.2；Table 1）。

### 4.3 Attack Description Generation

该模块解决 Challenge II，分为 Knowledge Retrieval、Description Generation、Self-Correction。

Knowledge Retrieval 根据已抽取的 techniques 从外部知识库中检索 CoA、CWE、CAPEC、Mitigation，然后用 `Lbase` 过滤掉与当前句子语义不匹配的条目。Description Generation 使用 Figure 4 的 attack description template，包含 Background、Content of Alert (CoA)、Weaknesses (CWE)、Attack Pattern (CAPEC)、Mitigation 等字段（来源：Figure 4）。

为保证输出遵循模板，作者构造 AttackDesc-DPO preference dataset，并用 Direct Preference Optimization (DPO) fine-tune `Ldesc`。Self-Correction 模块进一步处理 hallucination，包括 extrinsic errors 和 intrinsic errors：它把生成文本解析成模板字段，再调用字段 validator，例如用 CWE knowledge base 验证 CWE 是否存在、描述是否一致，最后重新组装为 verified description（来源：正文，Section 4.3）。

### 4.4 Sigma Rule Generation

该模块解决 Challenge III，核心是 ParamCache-based RAG。作者首先从官方 Sigma GitHub repository 构建 command-to-Sigma corpus `CS = (cz, dz, sz)`，每个 tuple 包含 shell command、attack description 和 golden Sigma rule。随后为每个原始命令生成语义等价 variants 和自然语言 queries，并训练 lightweight LoRA adapter，把命令到 Sigma 的映射知识编码进参数 cache（来源：正文，Section 4.4）。

生成时，SIGMERGE 根据输入 command 检索 top-k 相似 adapter parameters，聚合后注入 `Lbase`，得到增强的 `Ls`，再结合 command 和 verified attack description 生成最终 Sigma rule。该设计避免把大量 examples 直接塞进 prompt，而是把 Sigma syntax、log fields、attack behavior patterns 等知识内化到参数中。

## 5. Experiment Setup

### Datasets and Models

作者把 SIGMERGE 分解为 7 个任务和对应数据集：Tactic Extraction、Technique Extraction、Command Extraction、Knowledge Retrieval、Description Generation、Self-correction、Sigma Rule Generation（来源：Table 1）。

TTPs extraction 使用 ATT&CK 和 Atomic Red Team 数据：ATT&CK 的 train/dev/test 为 11,134/1,392/1,392，Atomic Red Team 为 3,861/483/483。CommandX 用于 command extraction，train/test 为 8,715/2,179。External Knowledge 总计 613 条 technique-knowledge mappings，无训练集。AttackDesc-DPO 为 37,828/8,106/8,106，AttackDesc-SC 为 28,339/6,073/6,073。ShellCom2Sigma 为 869 train 和 153 test（来源：Table 1）。

所有 LLM components 使用 Qwen3-1.7B，以控制成本并保证可部署性（来源：正文，Section 5）。

### Baselines

TTPs extraction 对比 16 个 baselines，分为 TTP-specific description methods、pretrained/fine-tuned language methods、unsupervised methods、general text classification models。包括 AutoMap、rcATT、XLNet、XLM-RoBERTa、BERT、DistilBERT、CyBERT、CTI-BERT、SciBERT、SecureBERT、Raconteur、CMAS、GAProtoNet、BiAttention、BMRU 等（来源：正文，Section 5）。

其他任务还对比 ChatGPT-5.1、Claude Sonnet 4.5、DeepSeek-V3、DeepSeek-R1、GLM4、Qwen3 variants、QwenPlus 等 LLMs。所有模型使用官方默认 top-p 和 temperature，并使用 3-shot prompt，且不 fine-tune baseline models（来源：正文，Section 5）。

### Implementation

实现使用 Python 和 PyTorch。TTPs extraction 使用 Adam，batch size 64，learning rate 1e-5，subsequence size `k` 在 validation set 上调参，early stopping patience 为 20 epochs。其他任务使用 LlamaFactory fine-tuning，learning rate 5e-5，2 epochs，batch size 2，gradient accumulation 8，cosine scheduler。所有实验在单张 NVIDIA A6000 48GB、CUDA 12.2 上完成（来源：正文，Section 5）。

### Evaluation Metrics

Information Extraction 使用 Micro-Precision、Micro-Recall、Micro-F1、LRAP、Hamming Loss；command extraction 使用 Precision、Recall、F1 和 per-sentence inference time。

Attack Description Generation 使用 ROUGE-1/2/L、BLEU-1–4、METEOR、BERTScore。Sigma Rule Generation 设计了 Structural and Value Matching、Keyword Matching、Condition Matching (C-Acc)、Composite Score (C-Score)、Efficiency。C-Score 权重为 Exact 0.3、Partial 0.2、C-Acc 0.3、Macro-F1 0.2，强调 Sigma rule 的结构完整性和逻辑正确性（来源：正文，Section 5）。

## 6. Evaluation

### 6.1 Information Extraction Result

TTPs extraction 结果显示，SIGMERGE 在 tactics 和 techniques 两类任务上均取得最高 F1。Tactic extraction 中，SIGMERGE 在 ATT&CK 上 Mic-F1 为 89.94，在 Atomic-Red-Team 上 Mic-F1 为 98.18；Technique extraction 中，SIGMERGE 在 ATT&CK 上 Mic-F1 为 79.27，在 Atomic-Red-Team 上 Mic-F1 为 98.53（来源：Table 2；Table 3）。

Command extraction 中，SIGMERGE 在 CommandX-1/2/M 上 F1 分别为 99.52、99.33、99.38，time 分别为 0.47s、0.87s、0.75s，优于 13 个 LLM baselines，尤其在 multi-command 场景优势明显（来源：Table 4）。

TTPs extraction 的 window size ablation 显示，性能对 subsequence length `k` 敏感；tactic classification 通常在 `k = 3` 最好，technique classification 在文本更丰富的 ATT&CK 上偏好 `k = 4`，在 Atomic-Red-Team 上偏好更短上下文（来源：Figure 6）。

### 6.2 Attack Description Generation Result

AttackDesc-DPO 测试集上，SIGMERGE 在所有指标上取得最高结果：ROUGE-1/2/L 为 83.95/80.16/83.16，BLEU-1/2/3/4 为 74.31/72.42/70.47/68.65，METEOR 为 89.76，BERTScore-F1 为 89.12（来源：Table 5）。

Self-correction 在 AttackDesc-SC 上显著提升生成质量：相较 Raw Data，SIGMERGE 的 ROUGE-1 从 42.36 提升到 81.27，ROUGE-2 从 36.74 提升到 76.83，METEOR 从 52.48 提升到 86.73，BERTScore-F1 从 71.42 提升到 88.80（来源：Table 6）。

top-p 和 temperature 分析表明，当 `p = 0.6` 且 `τ = 0.7` 时，ROUGE-1/2 和 BLEU-1–4 达到峰值；ROUGE-L 在 `p = 0.8`、`τ = 0.3` 时最高。作者解释为适度随机性有助于同义表达探索，而模板和知识图保持语义与结构稳定（来源：Figure 5）。

### 6.3 Sigma Rule Generation Result

在 ShellCom2Sigma 数据集上，SIGMERGE 明显优于 None-RAG 和 Standard-RAG。SIGMERGE 的 Stru&Val Exact 为 60.85，Partial 为 70.46，Keyword Macro-P/R/F1 为 76.60/75.00/75.78，C-Acc 为 90.65，C-Score 为 74.69，平均时间为 2.56s（来源：Table 7）。

相比之下，DeepSeek-V3 None-RAG 的 C-Score 为 36.30，time 为 5.80s；Claude Sonnet 4.5 在 Standard-RAG 20-shot 下 C-Score 为 37.69，time 为 20.37s；QwenPlus Standard-RAG 15-shot 的 C-Score 为 42.15（来源：Table 7）。这说明仅靠 prompt examples 难以稳定学到 Sigma syntax、fields、conditions 等 domain constraints，而 ParamCache-RAG 更适合编码可复用规则知识。

### 6.4 Module-Level Ablation Study

模块级消融研究分析了外部知识和 Sigma generation 策略的贡献。对于 Attack Description Generation，在 None-RAG 设置下，单独使用 CoA 的 C-Score 提升最大，从无外部知识的 29.72 提升到 37.59；CWE 提升最小，为 31.92。使用 CWE+CAPEC+Mitigation+CoA 后 C-Score 为 38.57；进一步加入 DPO 和 SC 后提升到 41.25（来源：Table 8）。

对于 Sigma Rule Generation，Standard-RAG 在 15-shot 时 C-Score 为 45.06，高于 None-RAG；ParamCache-RAG 随 shots 增加持续提升，20-shot 时 C-Score 为 61.90。加入 warm-up fine-tuning 后，SIGMERGEWarm(20) 达到 Exact 60.85、Partial 70.46、C-Score 74.69（来源：Table 8）。

作者总结：Attack Description Generation 主要缓解 semantic gap，尤其提升 detection values 的覆盖；Sigma Rule Generation 更直接解决 domain-specific constraints，显著提升 operators、fields、conditions 的结构正确性。

### 6.5 False Positive and False Negative Analysis

作者基于 Section 6.6 的 10 个 case studies 和 ground-truth Sigma rules 构造 200 个 malicious samples 与 600 个 benign samples，并在虚拟机和 SIEM 上验证。总计收集 21,236 条 system logs。SIGMERGE 生成规则的 false-negative rate 为 12.0%，false-positive rate 为 7.17%；对应 positive accuracy 为 88.0%，negative accuracy 为 92.83%（来源：Table 9；正文，Section 6.5）。

### 6.6 Case Study on Real-World CTRs

作者在 10 个来自 DFIR 平台的真实 CTRs 上评估实用性。这些报告覆盖 6 个 MITRE ATT&CK tactics：privilege escalation、initial access、persistence、discovery、execution、defense evasion。实验在 Windows 10 VM 中复现，使用 QingTeng Agent 收集 process events，并导出到 Elastic SIEM 验证；共生成 4,559 条 log events（来源：正文，Section 6.6）。

结果显示：10 个 case 中 9 个 reported commands 可复现；8 个 case detection success；10 个 generated Sigma rules 全部 valid；所有 case 的 TTP coverage 均匹配 ground-truth ATT&CK timeline。失败案例包括 Case 2 Gootloader，由于规则条件过严；Case 5 ProxyShell，由于环境依赖。各 case 的 total time 约 12.03s 到 19.60s（来源：Table 10）。

### 6.7 Case Study on SIGMERGE vs. Raconteur

作者比较 SIGMERGE 和 Raconteur 对命令解释风格如何影响 Sigma generation。Raconteur 的目标是帮助分析员理解 shell command behavior，而 SIGMERGE 的目标是从 CTR 生成可自动部署的 Sigma rules。由于 Raconteur 未公开数据集和训练流程，比较仅使用其项目网站上的 5 个 examples，并展示其中 2 个代表案例（来源：正文，Section 6.7；Figure 7）。

Case 1 中，Raconteur 针对 `mkfifo /tmp/oidj` 生成精确匹配特定 FIFO path 的规则；SIGMERGE 泛化到常见临时目录如 `/tmp/`，降低对 attacker-chosen names 的敏感性。对于 `nc ... | /bin/sh ...`，SIGMERGE 结合 ParamCache-RAG 和外部知识扩展到更多 shell interpreters 和 temporary file paths。Case 2 中，对于 `net user /add`，两者都能识别 `net` 和 `net1` 等变体；但对修改用户权限命令，SIGMERGE 还能覆盖 `Add-LocalGroupMember` 等 PowerShell 等价形式（来源：Figure 7；正文，Section 6.7）。

作者强调该比较不是简单排名，因为两个系统目标不同；结论是 SIGMERGE 更强调 behavior generalization 和 automated detection。

## 7. Related Work

### CTR analysis and outputs

已有 CTR 分析工作主要集中在 entity recognition、relation extraction、knowledge graph construction 和 TTP mapping。Extractor、MF、SecIE、cyNer 等从 CTR 中抽取 malware、files、processes 等实体；Jia et al. 构建 attack graphs；TRACE 连接 ATT&CK procedures、CWE 和 CoA；Open CyKG 构建 threat graphs；AttacKG 和 TTPDrill 做 ATT&CK 技术对齐与抽取。

LLM 出现后，AttackG+、ESP、LLM-TIKG、AECR 等方法增强了 CTR 结构化抽取能力。但作者认为这些方法仍停留在 descriptive outputs，例如 entities、graphs、TTPs 或 STIX relations，不能直接生成 machine-level executable rules。

### Datasets for CTR tasks

现有 CTR 数据集多面向 NER、relation extraction 或 TTP classification，来源包括 Symantec、Microsoft、DNRTI、MalwareTextDB 等。规则生成相关工作中，Cai et al. 标注 198 个 CTRs 为 STIX 格式以构建 Yara rules，但依赖代码级或动态分析特征；Schwartz et al. 从 20 个 AWS incident reports 中基于 network IoCs 生成 Sigma rules。作者认为这些数据集和任务与从 shell-command-rich CTRs 生成行为型 Sigma rules 仍有明显差距。

## 8. Conclusion

论文总结 SIGMERGE 是首个从 high-level CTR text 自动生成 machine-level Sigma rules 的端到端框架。它通过 semantic descent，把非结构化 threat intelligence 转化为可部署 SIEM detection logic。实验显示 SIGMERGE 在 23 个指标和 10 个真实 case studies 上有效且高效，生成规则可与 SIEM 平台集成，并已向官方 Sigma repository 贡献 4 条被接受的新规则（来源：正文，Section 8）。

未来工作包括把 CTR-driven rule generation 扩展到 vehicle forensics、malicious file analysis 等更广泛领域，并继续完善和发布 CTR-domain datasets、代码和资源。

## Ethical Considerations

作者识别三类 stakeholders：生成和使用 CTRs 的 security analysts，运行 SIEM detection pipelines 的组织，以及研究 threat-intelligence automation 和 security-oriented LLMs 的社区。

潜在收益是减少人工编写规则负担、提升规则一致性、加速 SIEM detections 部署。潜在风险是自动生成规则可能不准确或过宽，过度依赖自动化可能影响检测 pipeline 质量。作者强调 SIGMERGE 不处理或生成 exploit code，但输出规则仍需专业人员部署前验证。

缓解措施包括：SIGMERGE 只处理 analyst-authored CTRs 而非 raw system logs；所有生成规则部署前需要 human inspection；公开 artifacts 限于 open threat-intelligence repositories 中已有来源，不释放敏感 operational data。

## Open Science

作者表示项目资源通过 Zenodo 发布，地址为 `https://doi.org/10.5281/zenodo.17970580`，并提供文档和复现实验指南（来源：Open Science section）。

## A. Prompts & Examples

附录说明 prompts 和 examples 在线提供。A.1 包含 CommandX construction prompts 和 command extraction prompts；A.2 包含 T1562.001 的 retrieved knowledge 示例、knowledge filtering prompts、description generation prompts；A.3 包含从 commands 和 attack descriptions 生成 Sigma rules 的 prompt 示例（来源：Appendix A）。