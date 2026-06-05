## 总体概括

这篇文章的大致领域是软件供应链安全，具体关注 PyPI malicious package detection。它要解决的问题是：现有静态/动态/ML 检测工具往往依赖粗粒度语法规则或统计特征，导致高 false positive rate，难以区分“相同 API 调用在恶意上下文与良性上下文中的不同意图”。

研究动机来自一个核心观察：现有检测工具的 false positives 与 false negatives 本身包含可挖掘的行为知识。作者提出 `P Y G UARD`，通过对检测失败样本进行 knowledge mining，把代码上下文抽象为 action sequence，再用 hierarchical pattern mining 提取可区分 benign/malicious 的 behavioral patterns，并结合 RAG 与 LLM contextual reasoning 进行检测。

主要成果包括：从 18,137 个 PyPI packages 中挖掘出 304 个 discriminative behavioral patterns，其中 278 个 deterministic patterns、26 个 justifiable patterns；在原始测试集上达到 99.50% accuracy、99.90% precision、99.08% recall，仅 2 个 false positives 和 19 个 false negatives；在 obfuscated code 上仍有 98.28% accuracy；真实部署中发现 219 个此前未知的恶意 PyPI packages，并被 PyPI 官方确认移除；跨生态迁移到 NPM 后达到 98.07% accuracy（来源：Table 5、Table 8、Table 10、Table 11，正文 Section 4、6）。

## 1. Introduction

PyPI 是 Python 生态核心包仓库，托管超过 400,000 个 packages，并有数十亿年下载量；开放生态使其容易受到 typosquatting、dependency confusion、code injection 等供应链攻击。已有研究在 2023 年发现 116 个恶意 packages 被下载超过 10,000 次，Lazarus 等攻击者也使用过 typosquatting packages（来源：正文，Section 1）。

作者指出，现有 static analysis、dynamic analysis、machine learning 方法虽然可以检测恶意包，但 false positive rate 很高。论文称当前 PyPI 检测系统会错误标记约三分之一的合法 packages，false positive rate 为 15-30%，可能导致分析员每周手工检查超过 4,000 个 false alerts（来源：正文，Section 1）。

论文的关键洞察是：检测失败不是噪声，而是可系统提取的知识。作者提出三阶段思路：先分析现有工具在 curated dataset 上的 false positives 与 false negatives，抽取 fine-grained execution sequences；再用 LLM 生成 semantic descriptions 并通过 gradient support thresholds 做 sequential pattern mining；最后用 RAG-enhanced detection 将这些 pattern knowledge 用于上下文推理。论文声称贡献包括：系统分析 18,137 个 PyPI packages，提取 304 个 discriminative behavioral patterns；构建 LLM-driven semantic abstraction；实现 `P Y G UARD`；并验证真实部署与跨生态迁移能力（来源：正文，Section 1）。

## 2. Preliminaries

### Problem Definition

论文把当前检测抽象为 rule matching：对 package `p`，只要任意规则 `ri` 匹配 API calls、resource manipulations 或 suspicious names，就判定为 malicious。问题在于这些规则通常缺乏 fine-grained analysis 与 discriminative power，容易把结构或依赖相似的 benign packages 误判为 malicious（来源：正文，Section 2）。

### Motivating Example

论文用 benign package `gen_wrappers` 与 malicious package `gmgeoip` 作例子。两者都使用 `urllib.parse.urlencode` 和 `base64.b64encode/decode` 等 API，但前者用于合法 image processing，后者用于 exfiltrate sensitive system information。Bandit4Mal、OSSGadget、GuardDog 都把 benign `gen_wrappers` 误判为恶意，原因是它们简单把 “shady-links” 判为 malicious。这个例子说明 API-level similarity 会掩盖真实 intent，需要引入上下文语义判断（来源：Figure 1，正文 Section 2）。

## 3. Behavior Pattern Mining

论文提出四阶段 behavior pattern mining：收集 suspicious code，构建 behavioral taxonomy，抽象 action/action sequence，最后挖掘可区分 benign 与 malicious 的 representative subsequences。论文定义了三个核心术语：`Action` 是语义原子操作，如 `create_socket`；`Action Sequence` 是执行流中的 action 有序列表；`Pattern` 是多个 action sequences 中共享的、能揭示 benign/malicious 差异的 common subsequences（来源：Figure 2，正文 Section 3）。

### 3.1 Suspicious Code Collection

作者用 GuardDog、Bandit4Mal、OSSGadget、PyPI Malware Checks 作为静态过滤器，在约 18K packages 上定位 suspicious code。它们输出 file path、line number、matched pattern type 等信息；重复检测同一位置时只保留一个实例。随后作者把这些检测结果与 ground truth 中的全部 malicious code snippets 合并，以避免漏掉 false negatives，得到包含 true malicious cases 与 false positive cases 的 suspicious code snippets（来源：正文，Section 3.1）。

对每段 suspicious code，作者读取完整 Python source file，并让 LLM 基于检测位置提取 data dependencies 与 control dependencies，例如变量定义、赋值、数据流、条件、循环和调用链。这里 LLM 只负责 context extraction，malicious/benign 标签来自 ground truth，而不是 LLM 判断（来源：正文，Section 3.1）。

### 3.2 Context-aware Behavioral Modeling

作者先构建 behavioral taxonomy，用来描述 code execution behaviors 与 intentions。对 8,543 个 malicious packages，去重后得到 2,283 个 unique malicious code snippets，从中识别 13,834 个 actions，去重为 837 个 distinct actions。LLM 生成 495 个初始 descriptions，经三位专家合并为 327 个 unique API behavioral categories（来源：Table 1，正文 Section 3.2）。

具体流程包括：先用 LLM 处理 alias imports、dynamic imports、nested function calls 等 obfuscation，再为每个 action 生成 20 words 以内的中性行为描述；然后用 hybrid Card Sorting，让 LLM 优先复用已有 “cards”，减少相似行为描述的分裂；最后由三名 domain experts 独立审核、去除无意义描述并合并语义相似类别，至少两人同意才采纳（来源：Table 1，正文 Section 3.2）。

### 3.3 Context-to-Action Sequence Mapping

在得到代码上下文与 API taxonomy 后，论文把具体代码实现映射为抽象 behavioral sequences。例如 `urllib.request` 和 `requests.get` 都可能映射到 data leak pattern 中的 `network_communication`。这样做的目的不是匹配具体 API，而是保留执行逻辑与行为意图，使不同实现方式下的同类恶意行为可被同一 pattern 捕获（来源：正文，Section 3.3）。

### 3.4 Hierarchical Pattern Discovery

作者使用 PrefixSpan 做 hierarchical sequence pattern mining，分三阶段挖掘模式。Phase 1 挖掘 deterministic patterns：只出现在 benign 或只出现在 malicious sequences 中的 subsequences，提供 100% classification confidence。Phase 2 挖掘 justifiable patterns：对剩余未覆盖 sequences，选择 class bias ≥ 0.9 的 patterns，用于需要上下文判断的边界情况。Phase 3 用 greedy set cover 合并 pattern，减少 PrefixSpan 产生的大量重叠子模式（来源：Algorithm 1，正文 Section 3.4）。

在实验设置中，support thresholds 为 `{30, 25, 20, 15, 10, 7, 5, 3, 2}`，distinction threshold `τ=0.9`。Phase 1 发现 115,960 个 pure patterns，覆盖 72.44% sequences；Phase 2 增加 47 个 ≥90% class bias patterns，额外覆盖 23.41%；合并前共 116,007 个 patterns、覆盖 95.85% action sequences。Phase 3 将其压缩到 304 个 patterns，减少 99.74%，仍保持 92.60% sequence coverage，其中 278 个 deterministic patterns、26 个 justifiable patterns（来源：正文，Section 4.2）。

## 4. Study

该部分围绕 RQ1 分析挖掘出的 patterns 的分布、覆盖和复杂度，判断它们是否适合作为检测知识。

### 4.1 Dataset Construction

作者构建了大规模 PyPI 数据集：malicious packages 来自 Guo et al. 的 curated collection，包含 9,552 个 unique packages、10,906 个 versions；benign packages 从最近一个月 PyPI download statistics 中选择 11,988 个高下载量 packages，并用 OSV 与 Snyk 确认没有已知恶意包。每个 package 只选一个随机版本以减少冗余。完整数据按 80/20 分割，18,137 个 packages 用于 pattern analysis，4,757 个保留作 unbiased evaluation（来源：正文，Section 4.1）。

### 4.2 Experimental Setup

四个静态工具在 18,137 个 study packages 上扫描 suspicious locations。四个工具同时漏掉的 malicious packages 只有 64/8,543。Table 2 显示工具差异很大：Bandit4Mal 有 3,899 TP、7,699 FP、4,633 FN；GuardDog 有 6,640 TP、447 FP、757 FN；OSSGadget 有 7,529 TP、8,113 FP、1,001 FN；PyPI Warehouse 有 8,332 TP、8,422 FP、208 FN。OSSGadget 标记了 4,955,383 个 detection positions，GuardDog 仅 11,420 个，说明敏感性阈值差异明显（来源：Table 2）。

去重后作者得到 956,131 个 unique detection positions，并通过 GPT-4.1 抽取上下文，最终收集 5,813 个 false positive contexts 与 7,458 个 malicious code snippets，共 13,271 个 snippets。再从中识别 13,834 个 API calls，构建 327 个 behavioral categories，映射出 2,431 个 action sequences，平均长度 4.2，其中 1,350 个 benign sequences、1,081 个 malicious sequences（来源：正文，Section 4.2）。

### 4.3 Pattern Extraction Evaluation

为验证 action sequence extraction 质量，作者随机选取 500 个 code snippets，由三名安全专家标注 malicious behavior related actions 和完整 action sequence。结果显示，3,608 个 individual actions 中有 3,432 个被正确映射，action-level accuracy 为 95.12%；错误主要是 hallucinated actions 174 个（4.82%）和 wrong-type mappings 2 个（0.06%），没有 missing actions。sequence level 上 461/500 snippets 完全正确，即 92.2%；专家一致性为 97.2%，Fleiss’ Kappa 为 0.8778（来源：正文，Section 4.3）。

### 4.4 RQ1: Distribution Analysis

最终 pattern set 包含 278 个 deterministic patterns（91.4%）和 26 个 justifiable patterns（8.6%）。在 deterministic patterns 中，192 个只识别 benign behaviors，86 个只覆盖 malicious behaviors，比例约为 2.2:1，作者解释为 legitimate functionalities 更分散，而恶意攻击向量更集中。26 个 justifiable patterns 中，12 个 strong benign dominance，11 个 mixed characteristics，3 个 malicious dominance（来源：正文，Section 4.4）。

覆盖率方面，malicious-only deterministic patterns 覆盖 948/1,081 个 malicious action sequences，即 87.7%；benign-only patterns 覆盖 813/1,350 个 benign sequences，即 60.2%；justifiable patterns 额外覆盖 200 个 action sequences，占总 sequence space 的 8.2%（来源：正文，Section 4.4）。复杂度方面，malicious-only patterns 平均 2.8 actions，benign-only patterns 平均 3.2 actions；典型恶意模式包括 reverse shell sequence `[create_socket, establish_tcp_connection, dup_socket_stdin, dup_socket_stdout, dup_socket_stderr]`，以及信息收集模式 `[get_env_var, get_clipboard_text, copy_to_clipboard]`（来源：正文，Section 4.4）。

## 5. P Y G UARD

`P Y G UARD` 把前面挖掘出的 behavioral patterns 转换为实际检测系统。系统把 278 个 deterministic patterns 用于直接分类，把 26 个 justifiable patterns 交给 RAG-enhanced contextual reasoning 判断，从而把静态 pattern knowledge 与 LLM 的上下文分析结合起来（来源：Figure 2，正文 Section 5）。

### 5.1 Knowledge Base Construction

知识库包含两层：pattern knowledge layer 和 case knowledge layer。pattern layer 保存每个 pattern 的 semantic interpretation 与 classification properties；对 deterministic patterns，保存 malicious-only 或 benign-only 的稳定行为特征；对 justification patterns，保存用于区分 benign/malicious 的 contextual distinction rules。case layer 保存每个 pattern 覆盖的 action sequences 与原始 code snippets，并用 `text-embedding-3-large` 预计算 3072 维 embedding 以支持 similarity search（来源：正文，Section 5.1）。

知识抽取时，LLM 会分析每个 pattern 覆盖的 sequences。对 deterministic patterns，LLM 综合共同特征；对 justification patterns，则把 covered sequences 分为 benign instances 与 malicious instances，比较 data flow destinations、network endpoints、execution triggers 等上下文因素，生成 distinction rules。索引层面，系统使用 hash-based indexing、subsequence indexing 与 FAISS vector indexing，分别支持 exact pattern matching、partial pattern detection 与 semantic similarity retrieval（来源：正文，Section 5.1）。

### 5.2 Detection Pipeline

检测未知 package 时，系统先提取每个 Python file 中的 sensitive APIs 与执行上下文，并映射为 action sequence `snew`。如果 `snew` 匹配 deterministic pattern，就直接分类：malicious-only pattern 判为 malicious，benign-only pattern 判为 legitimate；若同时匹配 benign 与 malicious deterministic patterns，则因存在任意 malicious pattern 而判为 malicious（来源：正文，Section 5.2）。

如果没有 deterministic match，或只匹配 justifiable patterns，系统会做 similarity-based retrieval。它分别计算 behavioral similarity 与 code context similarity，从 benign 与 malicious case sets 中各取 top-k，相似案例数量 `k=5`。随后 LLM 接收目标代码、action sequence、matched pattern、distinction rules、相似 benign/malicious cases 及相似度，判断目标代码是否满足恶意上下文规则，并输出 benign/malicious classification、confidence score 与解释性 reasoning（来源：正文，Section 5.2）。

## 6. Evaluation

论文评估五个问题：RQ2 准确性、RQ3 ablation、RQ4 实用性、RQ5 cross-ecosystem generalization，并与 state-of-the-art tools 比较（来源：正文，Section 6）。

### 6.1 Dataset

评估使用四个数据集。Original Test Dataset 是 20% holdout，包含 2,394 benign 与 2,363 malicious PyPI packages。Latest Packages Dataset 包含 1,001 recent benign PyPI packages 和 1,097 个来自 OSV、截至 2024 年 7 月收集的 malicious packages；该时间晚于 GPT-4.1 与 GPT-4.1-mini 的 2024 年 6 月 1 日 knowledge cutoff，以降低 data leakage。Obfuscated Dataset 用 Intensio Obfuscator 转换 1,019 benign 与 1,050 malicious packages，包含变量重命名、control flow flattening、string encoding。NPM Dataset 包含 953 benign 与 809 malicious JavaScript packages（来源：Table 3，正文 Section 6.1）。

### 6.2 Baseline Selection

作者选择 open-source 且 active maintenance 的 baseline。Rule-based static analysis 包括 Bandit4Mal、OSSGadget、GuardDog、PyPI WareCheck；Hercule 使用 CodeQL 静态分析；SAP-DT、SAP-RF、SAP-XGB 使用 package metadata 与 code structure features；Cerebro 使用 behavior abstraction 与 BERT；SocketAI 是 LLM-based detection，使用 GPT-4.1 与 GPT-4.1-nano，并按 file-level 检测后上升为 package-level 判定（来源：Table 4，正文 Section 6.2）。

### 6.3 RQ2: Accuracy

在 Original Test Dataset 上，`P Y G UARD` 达到 99.50% accuracy、99.90% precision、99.08% recall、99.49% F1，只有 2 FP 与 19 FN。相比之下，GuardDog 为 94.12% accuracy、141 FP、101 FN；SocketAI 为 90.95% accuracy、161 FP、250 FN；Bandit4Mal 仅 33.37% accuracy，且有 1,927 FP、1,080 FN；PyPI WareCheck 有 2,117 FP（来源：Table 5）。

在 Latest Dataset 上，`P Y G UARD` 保持 97.37% accuracy、99.37% precision、94.14% recall，仅 5 FP、49 FN；GuardDog recall 从原始数据集的 94.42% 降到 68.12%，显示规则对新攻击适应性不足（来源：Table 5，正文 Section 6.3）。在 Obfuscation Dataset 上，`P Y G UARD` 有 98.28% accuracy、97.58% precision、99.02% recall、25 FP、10 FN；SAP-RF recall 从 78.05% 降到 46.88%，Cerebro accuracy 降到 78.00%，说明语法/ token 特征在 obfuscation 下不稳（来源：Table 5）。

作者分析 `P Y G UARD` 的 19 个 false negatives：8 个是 dependency confusion，分析对象本身不含恶意代码但导入恶意依赖；6 个运行时从 remote repositories 安装代码；5 个把 payload 放在 non-Python files 中。这些都超出其 Python code behavioral analysis 设计范围（来源：正文，Section 6.3）。

### 6.4 RQ3: Ablation

知识增强显著改善静态工具。对 Evaluation Dataset，OSSGadget + Knowledge 将 accuracy 从 50.01% 提升到 89.91%，precision 从 48.13% 到 90.55%，FP 从 2,000 降到 192；Bandit4Mal + Knowledge 将 accuracy 从 33.37% 提升到 70.53%，precision 从 34.72% 到 81.28%，FP 从 1,927 降到 232（来源：Table 6）。在 Latest Dataset 与 Obfuscation Dataset 上也有类似提升，例如 OSSGadget + Knowledge 在 obfuscation 上从 50.95% accuracy 提升到 90.51%（来源：Table 6）。

LLM ablation 表明 domain-specific behavioral knowledge 比单纯模型能力更关键。GPT-4.1 alone 在 Evaluation Dataset 上有 96.72% accuracy，但在 Obfuscation Dataset 上降到 68.58%，产生 637 FP；GPT-4.1-Mini + Knowledge 在 Evaluation Dataset 上达到 99.51% accuracy，甚至略高于完整 `P Y G UARD` 的 99.50%，说明 304 个 behavioral patterns 提供了纯语言理解难以稳定提取的信号（来源：Table 7）。不同 LLM backend 测试中，DeepSeek-V3 在 Latest Dataset 上达到 97.74% accuracy，高于 GPT-4.1 的 97.37%；Qwen3-8B 达到 95.24% accuracy，说明系统不依赖 proprietary APIs（来源：Table 8）。

### 6.5 RQ4: Usability

作者在 2024 年 3 月至 6 月把 `P Y G UARD` 部署到 PyPI.org 新包检测。三个月内 PyPI 发布 8,249 个 new packages，系统检测出 233 个 suspicious packages，其中 219 个 previously unknown malicious packages、共 287 versions 不在 OSV 或 Snyk 中。研究团队人工验证后提交给 PyPI，219 个 packages 全部被官方确认并移除，收到 253 封 official acknowledgment letters；同期 baseline tools 在合法 packages 上产生超过 7,342 个 false positives（来源：Table 9，正文 Section 6.5）。

这些新发现恶意包三个月内被下载 39,420 次，其中 37,584 次（95.1%）通过 sdist 下载；下载地域中，美国占 66.5%，中国 8.4%，德国 7.4%，新加坡 3.2%。攻击触发方式上，94.4% 是 install-time attacks，常见于 `setup.py` 或 `CustomInstallCommand`；4.2% 是 import-time attacks，常放在 `__init__.py`；其余为 run-time attacks。恶意行为分布中，command execution 出现在 188 个 packages，占 82.8%；information theft 14 个，code obfuscation 13 个，reverse shell 7 个，占 3.1%（来源：Figure 3，正文 Section 6.5）。

作者还分析 PyPI downstream mirrors，发现超过 4,500 个 malicious packages、7,200 个 versions 残留在主要镜像中。Tencent Mirror 有 1,225 个 packages/1,650 versions，Douban Mirror 有 1,219/1,649，Tsinghua Mirror 有 1,039/2,010，BFSU Mirror 有 1,034/2,005；Huawei 与 Aliyun 只有少量残留。作者称这些残留恶意包已被下载超过 200,000 次，并通知镜像维护者，Tsinghua 与 Tencent 已确认并移除（来源：Table 10，正文 Section 6.5）。

效率方面，`P Y G UARD` 对没有 sensitive APIs 的文件不分析；有 sensitive APIs 的文件通常需要 1-3 次 LLM queries。平均每个 package 用时 34.09 秒，慢于 Bandit4Mal 1.50 秒、OSSGadget 4.13 秒、GuardDog 25.10 秒，但快于 SocketAI 164.67 秒和 Hercule 578.69 秒。成本为每包 0.023 美元，低于 SocketAI 的 0.156 美元；使用 DeepSeek-V3 等 open-source models 可消除推理成本（来源：正文，Section 6.5）。

### 6.6 RQ5: Cross-ecosystem

作者把从 PyPI 挖掘出的 patterns 直接应用到 NPM Dataset，不做生态特定修改。NPM 数据集包含 953 benign 与 809 malicious packages，baseline 包括 GuardDog、OSSGadget、Cerebro 和 GPT-4.1。检测时，`P Y G UARD` 与 GPT-4.1 都分析 JavaScript files，只要任一文件被判为 malicious，整个 package 即判为 malicious（来源：正文，Section 6.6）。

跨语言结果显示，`P Y G UARD (RAG + GPT-4.1)` 达到 98.07% accuracy、98.26% precision、97.53% recall、97.89% F1、14 FP、20 FN。GuardDog 为 94.10% accuracy，OSSGadget 为 53.80%，Cerebro 为 87.32%，GPT-4.1 为 96.71%。相比 Cerebro，`P Y G UARD` accuracy 高 10.75%，recall 高 25.42%，FN 从 226 降到 20；相比 GPT-4.1，FN 从 43 降到 20（来源：Table 11）。

作者解释，`process manipulation`、`network communication`、`data exfiltration` 等行为语义跨语言一致，虽然具体 API 不同，但攻击逻辑相似。因此 PyPI-derived behavioral knowledge 可以迁移到 JavaScript malware detection。不过 `P Y G UARD` 的 FP 比 Cerebro 多，因为 NPM 有如 npm script hooks 等语言特定语义，不完全被 PyPI-derived patterns 覆盖（来源：正文，Section 6.6）。

## 7. Limitation and Threats to Validity

论文承认 `P Y G UARD` 依赖知识库，但支持 incremental updates：新攻击技术出现时可加入新 patterns，不需重建整个 knowledge base。作者认为实际更新频率不高，因为多数新 malware 复用已有 behavioral patterns（来源：正文，Section 7）。

方法的主要边界是 code-level detection。它不能识别 malicious code 位于被引用依赖中的 dependency confusion，也不能检测 remote repository installation 或 embedded non-Python files 中的威胁。攻击者可能插入 benign sequences 试图规避，但作者认为由于匹配的是 minimum subsequences，且不要求连续出现，这种策略效果有限（来源：正文，Section 7）。

LLM hallucination 是潜在威胁。作者的缓解方式包括：优先使用 deterministic pattern matching；在无法直接匹配时，从知识库检索相似案例作为 few-shot examples，使 LLM reasoning 受真实样本约束。作者还讨论了 prompt injection 与超长上下文风险，认为只抽取相关代码上下文而非整文件可降低攻击面，必要时可结合现有 LLM defenses（来源：正文，Section 7）。

## 8. Related Works

### Malicious Code Detection

相关工作覆盖 static analysis、dynamic monitoring 与 deep learning。Python 安全方面，PyXhon 结合静态分析和动态监控做函数调用跟踪与风险评估；PyComm 使用 statistical attributes 与 string sequences；PBDT 结合 call attributes、text statistics、opcode sequences 做 backdoor detection。深度学习方向包括 MSDT、ScriptNet，以及针对 PowerShell、JavaScript 等脚本语言的检测框架（来源：正文，Section 8）。

### Other Security Issues of PyPI Packages

PyPI 还面临 typosquatting、source code consistency、cross-ecosystem threats 等问题。TypoGard 使用 lexical similarity 与 package popularity 检测 typosquatting；py2src 与 LastPyMile 关注 PyPI packages 与 GitHub source code 的一致性；Cerebro 与 Ruian 做跨生态恶意包检测；Amalfi、PPD、Ea4mp 等使用 feature engineering、anomaly detection 或 metadata/behavior combination。作者认为这些方法仍常依赖简单规则或 black-box ML，难以同时处理 obfuscation 与 false positives（来源：正文，Section 8）。

## 9. Conclusion

论文总结称，`P Y G UARD` 是一个 knowledge-driven framework，把检测失败转化为 behavioral knowledge。它从 18,137 个 PyPI packages 中挖掘 304 个 discriminative patterns，并把知识集成进检测系统，在原始测试集上实现 99.50% accuracy、仅 2 个 false positives；在 obfuscated code 上保持 98.28% accuracy；在 NPM packages 上达到 98.07% accuracy。作者认为这种 semantic approach 可将 false positives 降低约 99%，同时保持对 evolving threats 的高性能检测（来源：正文，Section 9）。

## A. Ethical Considerations

作者按 USENIX Security guidelines 做 stakeholder-based ethical analysis。利益相关方包括 package registry maintainers、developers/end users、malicious package authors 与 security researchers。为降低对 PyPI 的负载，作者下载 benign packages 时设置 5 秒间隔；约 12,000 个 benign packages 的一次性收集量低于 PyPI 2.1 billion daily downloads 的 0.0006%（来源：正文，Appendix A）。

真实部署中，每个检测到的潜在恶意包都由研究团队人工验证，再通过 PyPI 官方安全平台提交；219 个 reported malicious packages、287 versions 全部被 PyPI maintainers 确认并移除，作者收到 253 封 official acknowledgments。作者没有在移除前公开恶意包信息，并在 PyPI 确认移除后才通知 downstream mirrors（来源：正文，Appendix A）。

## B. Open Science

论文声明遵守 USENIX Security open science policy，代码与实验数据集发布在 Zenodo DOI `10.5281/zenodo.17929520`（来源：正文，Appendix B）。