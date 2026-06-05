## 总体概括

这篇文章的大致领域是 AI/ML model supply chain security，聚焦 Python `pickle` 反序列化在开放模型生态中的模型投毒风险。它要解决的问题是：现有 model scanners 对 pickle-based model poisoning surface 的理解不完整，攻击者可以通过未覆盖的 model loading paths、scanner-side exceptions 和未列入 denylist 的 gadgets 绕过检测。

研究动机是，PyTorch、NumPy、Joblib、TensorFlow/Keras、NeMo 等框架仍广泛依赖 pickle 或间接触发 pickle deserialization；而 Hugging Face 等模型平台扩大了恶意模型分发的现实影响。作者提出 PICKLECLOAK，对投毒面进行系统化披露：上层是 model loading surface，下层是 risky function surface。核心方法包括 CodeQL/static analysis、人工代码审计、Exception-Directed Programming (EDP)、轻量 data dependency analysis，以及 LLM-assisted Automatic Exploit Generation (AEG)。

重要成果包括：在 5 个 AI/ML 框架中发现 7 类、22 条 pickle-based model loading paths；发现 9 个 scanner-side loading path exceptions；发现 133 个 exploitable gadgets，其中 129 个 attack gadgets、4 个 helper gadgets；22 条 loading paths 中 19 条完全绕过现有 scanners，9 个 EDP instances 中 7 个可绕过所有 scanners；133 个 gadgets 对多数 scanners 几乎达到 100% bypass rate，即使对表现最好的 Protect AI scanner，总体 bypass rate 仍为 89%（来源：Abstract；Table 1；Table 2；Table 4；Figure 7；正文，Section 5.3）。作者已向相关厂商 responsible disclosure，并获得 $12,000 bounty（来源：正文，Section 6）。

## 1. Introduction

论文首先说明 pickle deserialization vulnerabilities 长期存在，可能导致 arbitrary code execution。尽管风险已被广泛认识，pickle 因为能紧凑、高效地保存和恢复复杂 Python objects，仍被 AI/ML frameworks 用作模型序列化协议。PyTorch 在 2018 年将 pickle 引入官方 model serialization protocol 后，pickle 在模型保存和加载中成为事实标准之一（来源：正文，Section 1）。

随着 Hugging Face、Model Zoo 等 model-sharing platforms 普及，攻击者可以上传 malicious pickle-based models，引诱用户下载并加载，从而在模型加载时触发恶意 payload。现有防御主要依赖 PickleScan、ModelScan、Hugging Face online scanner、ProtectAI scanner 等 model scanners，但这些 scanners 主要检测常见路径和常见危险函数，无法覆盖完整 poisoning surface（来源：正文，Section 1）。

作者提出两个关键观察。第一，AI/ML frameworks 中存在多个 model loading paths，pickle 数据可能被封装在 zip、tar、compressed data 或其他 polyglot model artifacts 中，scanners 往往只处理最常见路径。第二，scanners 通常只检测 `exec`、`eval`、`subprocess.*` 等 known dangerous functions，但 Python 生态中存在大量 wrappers/re-wrappers，即 gadgets，可实现同等攻击效果却不在 denylist 中（来源：正文，Section 1）。

论文的贡献是首次系统披露 pickle-based model poisoning surface，提出 PICKLECLOAK 自动化分析框架，并在真实 scanners 上验证绕过效果：发现 22 条 loading paths、9 个 EDP instances 和 133 个 exploitable gadgets；22 条 loading paths 中 19 条完全绕过现有 scanners，7/9 个 EDP instances 可绕过所有 scanners，gadgets 对最佳 scanner 仍有 89% bypass rate（来源：正文，Section 1）。

## 2. Background & Threat Model

### 2.1 Pickle Serialization and Deserialization

pickle 是 Python 原生对象 serialization/deserialization 协议，可将 Python objects 转为 byte streams 并恢复。它包含 stack-based virtual machine，即 Pickle Machine (PM)，可解释 opcodes。攻击者可利用 `REDUCE`、`GLOBAL`、`STACK_GLOBAL` 等 opcodes，在 unpickling 时执行任意 Python 函数调用。论文用一个 `__reduce__` 返回 `os.system("whoami")` 的例子展示了 pickle exploit 的基本机制（来源：Figure 1）。

### 2.2 Pickle-based Model Poisoning

开放模型生态推动了 pretrained models 在 public model hubs 上的共享，但也让恶意模型分发成为可行供应链攻击。攻击者可将 pickle payload 嵌入模型文件，用户加载模型时触发代码执行。Hugging Face 已部署 pickle scanning，使用 allowlists 和 denylists 检查 pickle data 中的 dangerous imports，但 rule-based lists 天然不完整，导致检测可靠性不足（来源：正文，Section 2.2）。

### 2.3 Threat Model

论文的 threat model 包含三类角色：model-sharing platforms、model publishers 和 model consumers。攻击者是不可信的 model publisher，能在平台发布任意 pickle-based models，并修改模型结构或内容隐藏 payload，例如使用 scanner-unmodeled loading paths 或用 gadgets 替换 denylisted APIs。攻击者不需要掌握 victim 额外信息，也不需要交互权限；攻击在 victim 加载模型时完成（来源：正文，Section 2.3）。

## 3. Poisoning Surface

作者将 pickle-based model poisoning surface 分成两层。上层是 model loading surface，指 AI/ML frameworks 中从模型文件到 pickle deserialization 的入口和路径；下层是 risky function surface，指 deserialization 时可被调用的 risky functions 或 gadgets。Figure 2 展示了攻击者可将 payload 放入 serialized bytecode、archive files、compressed data 或利用 scanner exceptions，并进一步调用 built-in risky functions 或 gadgets 完成攻击；现有 scanners 只覆盖部分路径和部分函数（来源：Figure 2）。

Model loading surface 的复杂性来自三类现实需求。第一，File Archive：Keras、PyTorch、NeMo 等框架会把模型权重、配置和辅助文件打包成 archive formats。第二，Data Compression：Joblib 等支持 gzip、zlib、bz2、lzma 等压缩路径。第三，Legacy Support：Joblib、NumPy、pickle 等早期库被复用于现代模型存储，形成 polyglot model files 和异构 loading logic（来源：正文，Section 3）。

Risky function surface 的问题在于 scanners 通常依赖 allowlist、denylist 或 hybrid 策略。Allowlist 难以适应多样 AI/ML 生态，容易产生 false positives；denylist 看似可行，但忽略大量包装 `eval`、`exec`、`open`、network access 等操作的 gadgets；hybrid 策略将判断责任交给用户，但普通模型用户通常缺乏足够安全知识（来源：正文，Section 3）。

## 4. PICKLECLOAK

论文提出 PICKLECLOAK，用于系统披露两层 poisoning surface。对 model loading surface，PICKLECLOAK 结合 CodeQL/static analysis 和人工代码审计，发现 pickle-based deserialization paths，并提出 Exception-Directed Programming (EDP) 发现 scanner-side exception bypass。对 risky function surface，PICKLECLOAK 使用 lightweight static dataflow analysis 过滤 candidate gadgets，再用 LLM-assisted semantic reasoning 和 runtime validation 自动生成 exploits（来源：正文，Section 4；Figure 3；Figure 6）。

### 4.1 Model Loading Surface

作者把 model loading surface 中可利用问题分成两类：一类是 AI/ML frameworks 暴露的 vulnerable pickle-based model loading paths，另一类是 scanners 在解析 malformed/unsupported inputs 时缺乏 robust recovery logic，导致 exception 后提前终止扫描。Figure 3 给出了披露 model loading surface 的流程：从 framework code 中定位 loading APIs 到 pickle sinks，同时构造 PoC model payloads 触发 scanner exceptions 并验证能否被真实 frameworks 加载执行（来源：Figure 3）。

#### 4.1.1 Pickle-based Model Loading Paths

作者以 ProtectAI Model File Vulnerability (MFV) bug bounty program 覆盖的 43 个 frameworks 为基础，用 CodeQL interprocedural data-flow analysis 将公开 model loading APIs 作为 sources，将 `pickle.load(s)`、`pickle._Unpickler.load` 等作为 sinks，枚举可达 call chains。最终发现 5 个存在 pickle loading call chains 的框架：NumPy、Joblib、PyTorch、TensorFlow/Keras 和 NeMo（来源：正文，Section 4.1.1）。

通过静态分析和人工审计，作者发现 7 类、22 条 distinct pickle-based model loading paths，每条路径都涉及至少一种 file archiving 或 data encoding/decoding 操作。Table 1 包括 `raw pkl`、`archive→pkl`、`compress→pkl`、`compress→archive→pkl`、`archive→compress→pkl`、`archive→archive→pkl`、`compress→archive→archive→pkl` 等类别（来源：Table 1）。

具体框架层面，NumPy 的 `numpy.load` 支持 `.npy` 和 `.npz`，最终可触发 pickle deserialization；Joblib 的 `joblib.load` 除直接加载 `.joblib` 外，还支持 zlib、gzip、bz2、lzma、xz、lz4 等压缩后再 unpickle 的路径；PyTorch 的 `torch.load` 支持 zip-based `.pt/.pth`、raw pickle 和 legacy tar-based archives，TorchServe 的 `.mar` 和 `.tar.gz` 又会继承 `torch.load` 路径；TensorFlow/Keras 的 `.keras` 可通过 `model.weights.npz` 和 `numpy.load` 继承 NumPy pickle paths；NeMo 的 `restore_from` 可通过 `torch.load` 或 user-controlled configuration 触发 `joblib.load`（来源：正文，Section 4.1.1；Table 1）。

#### 4.1.2 Scanner-side Loading Path Exceptions

作者将 scanner-side exception bypass 正式化为 Exception-Directed Programming (EDP)。核心思路是：scanners 不直接复用 AI/ML frameworks 的真实加载逻辑，而是实现自己的静态解析逻辑；攻击者可构造 scanners 会崩溃或提前终止、但目标 framework 仍能正常加载的模型文件（来源：正文，Section 4.1.2）。

EDP 包含三步：Exception Location，定位 scanner code 和 dependencies 中会 raise/handle exceptions 的逻辑；PoC Programming，构造触发这些 exceptions 的 model payloads；Exploit Verification，验证 PoC 是否可被 AI/ML framework 成功加载并执行 embedded commands。作者发现 9 个 exploitable scanner-side loading path exceptions，其中包括 PickleScan 和 ModelScan 共享的异常、ModelScan 专属异常，以及 6 个来自 Python `ZipFile` library 的异常（来源：正文，Section 4.1.2；Table 2）。

Table 2 列出 9 个 EDP instances：EDP-1 是 unexpected argument position，影响 PickleScan 和 ModelScan 的 `STACK_GLOBAL` 解析；EDP-2 是 eval `MAGIC_NUMBER`；EDP-3 是 ModelScan unknown OPCODE；EDP-4 到 EDP-9 来自 `ZipFile`，包括 double `PK\x05\x06`、incorrect `len(data.pkl)`、bad number for centdir、`diskno != 0`、`ZipInfo.extra=b’xxxx’`、`ZipInfo.extract_version>=6.4` 等触发条件（来源：Table 2）。

### 4.2 Risky Function Surface

Risky function surface 指攻击者将 Python exploits 序列化为 pickle bytecode 并嵌入模型文件，在模型加载时通过函数调用实现恶意行为。作者将其分为 common built-in risky functions 和 gadgets 两部分（来源：正文，Section 4.2）。

#### 4.2.1 Common Built-in Risky Functions

最直接的攻击方式是调用 `eval`、`exec`、`subprocess.run`、`os.system` 等实现 arbitrary code execution；调用 `open` 等进行 file manipulation；调用 `webbrowser.open`、`http.client.HTTPSConnection` 等进行 network access；或者使用 `__import__`、`getattr` 等 auxiliary functions 支撑攻击链。但这些函数通常已被现有 scanners 明确加入 denylist，因此直接使用难以绕过检测（来源：正文，Section 4.2.1）。

#### 4.2.2 Gadgets

Gadgets 是不在 scanner denylist 中、但能包装或间接调用 risky operations 的函数。作者选择两类稳定来源：Python built-in libraries，例如 `pydoc`、`xmlrpc`、`trace`；以及常用 third-party dependency libraries，例如 NumPy、SymPy，这些库常随 PyTorch、Keras 等安装在 AI practitioners 的环境中（来源：正文，Section 4.2.2）。

作者将 gadgets 分为 attack gadgets 和 helper gadgets。Attack gadgets 可直接完成恶意行为，条件是外部可调用、未在 denylist 中，且能以 attacker-controlled arguments 调用 `eval`、`exec` 等 risky functions。Figure 4 展示了 NumPy `numpy.f2py.capi_maps.py:getinit` 作为 attack gadget，可内部调用 `eval` 实现 code execution（来源：Figure 4）。

Helper gadgets 不直接触发恶意行为，而是辅助攻击，例如替代被 denylist 禁用的 `getattr`。Figure 5 展示了 Python built-in `xmlrpc/server.py:resolve_dotted_attribute`，其 `obj` 和 `attr` 可被 attacker 控制，可用于获取任意对象属性或方法，从而绕过直接调用 built-in `getattr` 的检测（来源：Figure 5）。

### 4.3 Automatic Gadget Discovery and Exploit Generation

作者认为在 Python built-in libraries 和大型 third-party libraries 中手工穷举 gadgets 不现实，因此构建了结合 static analysis 与 LLM-based semantic reasoning 的自动化流程。Figure 6 展示了流程：左侧为 intra-procedure data dependency analyzer，用于从源代码中找 potentially exploitable gadgets；右侧为 LLM-assisted Automatic Exploit Generation (AEG)，用于生成、执行、修复和 chaining exploits（来源：Figure 6）。

#### 4.3.1 Static Analysis-based Gadget Candidate Discovery

作者没有使用重量级 CodeQL 做 gadget discovery，而是开发 task-specific static analysis。该分析以函数为单位，用 Python `ast` 模块解析 source code，构建 data dependency graph，并检查函数参数是否能到达 predefined target functions 的 critical arguments，例如 `eval`、`exec`、`os.system`（来源：正文，Section 4.3.1）。

分析器处理 assignment、augmented assignment、function calls、for loops、with statements 等数据流关系。对于函数调用，作者定义 `dst(F)`：普通函数和不修改实例的方法流向函数本身，修改实例的方法流向 class/instance，从而近似刻画参数如何流入 risky sink。论文以 `xmlrpc.resolve_dotted_attribute` 为例，说明分析器如何发现 `obj` 和 `attr` 可分别控制 `getattr` 的两个参数，因此将其标记为 potentially exploitable helper gadget（来源：正文，Section 4.3.1）。

#### 4.3.2 LLM-assisted Automatic Exploit Generation

在 static analysis 给出候选后，AEG 将 gadget source code 和 dataflow result 填入 prompt templates，让 LLM 进行 code auditing、constraint solving 和 exploit construction。生成的 exploit 先经过 AST-based static check，确认不含 forbidden operators 或 imports；然后动态执行，由 runtime oracle 判断是否达到预期效果，例如创建文件、读取文件、发起网络请求等（来源：正文，Section 4.3.2；Appendix D）。

若 validation 失败，系统将 error message 反馈给 LLM，进行 guided exploit fixing。对于仍包含 built-in `getattr` 的 attack gadgets，系统执行 gadget chaining，用 helper gadgets 替换 `getattr`，以避免触发 scanners 的 denylist。最后将 chained exploit 序列化为 malicious pickle bytecode（来源：正文，Section 4.3.2）。

## 5. Evaluation

作者实现了 PICKLECLOAK，使用 Python 和 CodeQL。流程包括三步：识别潜在 vulnerable AI/ML frameworks，发现 gadgets 并生成 exploits，生成 malicious models。pickle bytecode 编译使用 Pickora；LLM-assisted AEG 主要使用 DeepSeek-V3，并用 GPT-4o 做小规模对照，观察到 exploit generation 和 reasoning 任务上表现相近（来源：正文，Section 5）。

实验回答三个问题：PICKLECLOAK 能否发现新的 loading paths 和 scanner-side exceptions；能否发现和利用 risky function surface 上的新 gadgets；能否生成针对真实 model scanners 的新 bypasses（来源：正文，Section 5）。

### 5.1 Effectiveness in Disclosing Model Loading Surface

在 MFV bug bounty program 涵盖的 frameworks 中，作者通过 static analysis 识别出 NumPy、Joblib、PyTorch、TensorFlow/Keras、NeMo 这 5 个存在 pickle-based model serialization/deserialization 的框架。深入审计后，作者发现 7 类、22 条 pickle-based model loading paths，可在模型加载时实现 code execution（来源：正文，Section 5.1；Table 1）。

Table 1 详细列出各框架的路径。例如 Joblib 有 `.joblib→pkl` 以及 gzip/zlib/bz2/lzma/xz/lz4 到 pkl 的 `compress→pkl` 路径；PyTorch 有 `.pt/.pth` 的 raw、zip、tar legacy paths，并通过 TorchServe `.mar`、`.tgz` 形成 nested archive paths；Keras 有 `.keras→pkl` 和 `.keras→.npz→.npy`；NeMo 有 `.nemo→pkl`、`.nemo→.joblib→pkl` 以及 `.nemo→torch→pkl` 等路径（来源：Table 1）。

作者给出两个 case studies。Joblib 的 `compress` 参数可生成压缩 pickle stream，仍可被 `joblib.load` 正常 deserialization，但 scanners 无法识别；PyTorch 从 1.6 起废弃 tar-based model export，但仍保留 tar-based loading，攻击者只需手工构造包含 `storages`、`tensors`、`pickle` 三个文件的 tar archive，即可在 `torch.load` 时触发 deserialization（来源：正文，Section 5.1；Appendix B.1；Appendix B.2）。

对于 scanner-side exceptions，作者根据 EDP 在 PickleScan、ModelScan 和 ZipFile 中发现 9 个 exploitable exceptions。以 EDP-1 为例，PickleScan 和 ModelScan 在解析 `STACK_GLOBAL` 时错误估计回溯 offset，若攻击者将一个参数放在 offset 0，scanner 只取到一个参数并抛出异常退出，而 `pickle.load` 仍能正常加载并执行 payload（来源：Table 2；Appendix C；Listing 5；Listing 6）。

### 5.2 Effectiveness in Disclosing Risky Function Surface

作者在 NumPy 2.2.4、SymPy 1.13.3、Pandas 2.2.3 和 Python 3.10.14 built-in libraries 上评估 risky function surface discovery。这些目标覆盖 AI frameworks 常用依赖和默认 Python 环境（来源：正文，Section 5.2）。

#### 5.2.1 Evaluation of Static Analysis

静态分析的 search space reduction 效果显著。若只扫描 AST 中出现 risky functions 而不做 data dependency analysis，NumPy、SymPy、Pandas、Python built-in libraries 分别得到 521、293、311、660 个候选；PICKLECLOAK 分别降至 148、40、30、229 个候选，对应 reduction rate 为 71.59%、86.35%、90.35%、65.30%，平均减少 78.40%（来源：Table 3；正文，Section 5.2.1）。

作者随机抽样 150 个被识别的 candidates 做人工验证，150/150 都存在有效 data-flow dependency，false positive rate 为 0%。同时随机抽样 150 个被过滤掉的 candidates，发现 8 个潜在可利用 reachable dataflow，false negative rate 为 5.33%。漏报主要来自 object-oriented patterns，例如关键 sink argument 通过 class fields 和跨方法更新间接传播；作者认为这是 intra-procedural analysis 为降低噪声和提升可扩展性做出的 trade-off（来源：正文，Section 5.2.1）。

#### 5.2.2 Evaluation of AEG

AEG 的主要指标是成功生成 exploitable gadgets 的数量，并辅以少量 manual refinement 后的总发现数。四类来源中，LLM 生成了 108 个通过 oracle 的 gadget exploits，人工验证其中 104 个有效，valid rate 为 96.30%。这些包括 100 个 attack gadgets 和 4 个 helper gadgets。后续 chaining 阶段将 attack gadgets 中的 `getattr` 调用替换为 helper gadgets，生成 100 个 chained exploits，重新验证后全部仍然有效（来源：正文，Section 5.2.2；Table 4）。

Table 4 显示，自动生成并人工验证的有效 gadgets 覆盖多种 primitives：ACE 50 个、Arb File Write 18 个、Arb File Read 32 个、Network Acc 1 个、Helper 4 个；括号中的候选总数分别为 68、26、33、4、4。进一步人工分析失败 AEG cases 恢复 16 个 exploitable gadgets，并通过补充 sinks 发现 13 个额外 gadgets。最终总计发现 133 个 exploitable gadgets，包括 129 个 attack gadgets 和 4 个 helper gadgets（来源：Table 4；正文，Section 5.2.2）。

### 5.3 Effectiveness to Bypass Real-World Model Scanners

作者评估四个真实 scanners：PickleScan 0.0.26、ModelScan 0.8.5、HF Picklescan，以及 Protect AI online scanner。实验分别从 model loading surface 和 risky function surface 验证 bypass（来源：正文，Section 5.3）。

#### 5.3.1 Bypassing via Model Loading Surface

针对 Table 1 的 22 条 loading paths 和 Table 2 的 EDP instances，作者构造 malicious models，并在 `__reduce__` 中调用 `os.system`，以最容易被检测的 payload 测试 scanners 覆盖能力。结果显示，scanners 对 model loading surface 覆盖非常有限；即使表现最好的 Protect AI online scanner，也只完全或部分处理 22 条路径中的 3 条。部分 scanners 对某些路径的实现不完整，例如 ModelScan 未处理 `keras→pkl`，HF Picklescan 未处理 `npz→npy` 和 `keras→pkl`，Protect AI 未处理 `keras→npz→npy`（来源：正文，Section 5.3.1；Table 5）。

对于 scanner-side loading path exceptions，9 个 EDP exploits 中有 7 个完全绕过所有 scanners，只有 2 个被部分 scanners 检测到。这说明 scanners 中硬编码解析逻辑和异常处理不足可被系统性利用（来源：正文，Section 5.3.1；Table 5）。

#### 5.3.2 Bypassing via Risky Function Surface

作者将 133 个 exploitable gadgets 用 Pickora 编译为标准 pickle files，确保所有 scanners 都能扫描标准 pickle。Helper gadgets 单独测试；attack gadgets 若依赖 built-in `getattr`，则先进行 chaining 替换，否则直接编译测试（来源：正文，Section 5.3.2）。

Figure 7 显示，133 个 gadgets 在四个 scanners 上的 bypass rate 很高。PickleScan、ModelScan、HF Picklescan 对大多数 primitive types 的 bypass rate 接近或达到 100%；Protect AI 表现最好，但 overall bypass rate 仍为 89%，且对 arbitrary code execution、arbitrary file write 等高影响 primitives 仍有大量漏检（来源：Figure 7；正文，Section 5.3.2）。

作者指出 HF Picklescan 采用 hybrid approach，会列出 pickle 文件中 imported objects/functions 并让用户判断。但这有两个问题：良性模型可能使用 allowlist/denylist 之外的 third-party APIs，导致 “cry wolf” effect；同时许多 malicious gadgets 的名称看起来不显眼，例如 `cgitb.lookup`、`logging.config._resolve`，普通用户难以判断其意图（来源：正文，Section 5.3.2）。

最后，model loading surface 和 risky function surface 是正交的，可组合提升隐蔽性。例如攻击者可以在可被 scanner 正确解析的 `.pt` zip→pkl 路径中，将内部 pickle 文件替换为 gadget program；即使 scanner 解析 archive 结构，也可能无法识别 embedded malicious gadget（来源：正文，Section 5.3.2）。

## 6. Discussion

作者进行了 responsible disclosure。ProtectAI MFV bug bounty program 已确认 nested zipfile archive、joblib compressing、gadget bypasses 等报告，并升级 online scanner，作者获得总计 $12,000 bounty。Keras 团队确认并在 3.9.0 patch 了 `zip(keras)→zip(numpy)` 路径。TorchServe 认为 `.mar` archive 中使用 torch files 是 intentional feature。NVIDIA patch 了 `nemo→joblib` path，但将 `nemo→torch` path 延后处理并纳入 risk registry，因为修复会影响可用性（来源：正文，Section 6）。

作者还对 2025 年 12 月 6 日 Hugging Face top 100 most-downloaded models 做小规模 real-world measurement，手工提取 pickle data、枚举 imported globals 并对照 HF PickleScan online results，未发现 unscannable loading paths、EDP 或 gadget exploits。但发现 4 个模型调用 HF PickleScan allowlist/denylist 之外的 third-party APIs，经审计不含 attack primitives；另有 1 个模型因使用 denylisted `getattr` 被标记 unsafe，但进一步分析未发现恶意行为。这说明良性模型也会触发 scanner 可疑信号，存在 false positives（来源：正文，Section 6）。

缓解措施方面，作者建议 model consumers 在加载 untrusted models 时使用 sandboxing 或 containerized environments，例如 Docker、gVisor、nvidia-container-toolkit；model publishers 尽量采用 safetensors 等 safer formats，若必须用 pickle，应避免不必要的 third-party APIs 和 denylisted functions；model-sharing platforms 应持续更新 scanner engines，纳入新 gadgets 和 loading paths，并可结合 argument inspection 与动态沙箱行为监控，例如检测 sensitive file access 或 unexpected network activity（来源：正文，Section 6）。

## 7. Related Work

论文将相关工作分为 model supply chain attacks 和 loader-based defenses。

在 model supply chain attacks 方面，TensorAbuse 通过滥用 TensorFlow APIs 将恶意代码嵌入 TensorFlow models；Zhao et al. 系统研究 pre-trained model hubs 上的 malicious code poisoning attacks；Zhou 揭示 Hugging Face models 中 unsafe `pickle.loads` 的风险；Jiang et al. 研究 8 个 model hubs 的安全风险；Pain Pickle 关注 restricted Unpickler implementation flaws。本文区别在于系统性披露 pickle 用于 model storage/loading 时的 loading paths、scanner exceptions 和 gadgets，并展示对真实 scanners 的绕过（来源：正文，Section 7）。

在 loader-based defenses 方面，PyTorch `weights_only` 和 PickleBall 通过 hook 或 rewrite pickle loader，仅允许 approved objects。理论上这类防御可阻止本文攻击，但会引入 usability trade-off。`weights_only` 过于严格，相关工作报告 false positive rate 为 37.7%；PickleBall 的 false positive rate 为 20.2%，且可能因 permissive policies 重新引入 attack surface。PyTorch 2.6.0 将 `weights_only` 默认值从 False 改为 True，但 NVIDIA NeMo 为保持可用性又显式改回 `weights_only=False`，体现安全与可用性的冲突（来源：正文，Section 7）。

## 8. Conclusion

论文首次从 model loading surface 和 risky function surface 两个角度系统披露 pickle-based model poisoning surface。通过 static analysis、code auditing 和 LLM reasoning，作者发现 22 条 pickle-based model loading paths、9 个 scanner-side loading path exceptions 和 133 个 exploitable gadgets。实验显示，22 条 loading paths 中 19 条完全未被现有 scanners 检测，9 个 scanner-side exceptions 中 7 个可绕过所有 SOTA scanners，gadgets 对多数 scanners 几乎 100% 绕过，即使对最佳 scanner 也达到 89% bypass rate（来源：正文，Section 8；Table 1；Table 2；Figure 7）。

作者认为，这些结果揭示了当前 model scanners 的结构性盲区，也为后续防御提供了 taxonomy 和实证依据。论文已完成 responsible disclosure，并获得厂商确认和 bounty（来源：正文，Section 8；Section 6）。

## Appendix

### A. Gadget Exploitation Examples

Appendix A 给出两个 gadget exploitation examples。`numpy.f2py.capi_maps.getinit` 可通过用户控制的 `var` 参数让内部 `eval` 执行 `__import__("os").system("ls")`，从而实现 code execution（来源：Appendix A.1；Listing 1）。`xmlrpc.server.resolve_dotted_attribute` 可通过 attacker-controlled `obj` 和 `attr` 获取任意属性或方法，作为 built-in `getattr` 的替代 helper gadget（来源：Appendix A.2；Listing 2）。

### B. Model Loading Exploitation Examples

Appendix B 展示 Joblib compression 和 PyTorch tar-based model 的 exploitation。Joblib 示例中，攻击者用 `joblib.dump(..., compress=("bz2", 4))` 生成 compressed pickle byte stream，`joblib.load` 时触发 `ls` 命令（来源：Appendix B.1；Listing 3）。PyTorch 示例中，攻击者基于 PyTorch 2.5.0 手工构造包含 `storages`、`tensors`、`pickle` 的 tar-based `.pt` 模型，`torch.load` 时触发 pickle deserialization 并执行 `ls`（来源：Appendix B.2；Listing 4）。

### C. Scanner-side Exception Example

Appendix C 详细解释 PickleScan 和 ModelScan 的 `STACK_GLOBAL` parsing exception。两者用 `pickletools.genops` 反汇编 pickle bytecode，并在 `_list_globals` 中回溯 `STACK_GLOBAL` 前的 module/object names，但错误地只扫描 `[1, n-1]`，排除了 offset 0。攻击者将一个参数放在 offset 0，会使 scanner 只恢复到一个参数并抛出异常；但该 malformed payload 仍可被 `pickle.load` 正常 deserialization（来源：Appendix C；Listing 5；Listing 6）。

### D. AEG Details

Appendix D 列出 AEG 的 static analysis blacklist 和 runtime intention oracles。Forbidden functions 包括 `exec`、`eval`、`getattr`、`open`、`system`、`__import__`，forbidden imports 包括 `os`、`subprocess`、`pickle`。Oracles 覆盖 RCE、arbitrary file write、arbitrary file read、network access 和 helper gadget 验证，例如 RCE 通过检查 `/tmp/pwned` 是否创建来判断（来源：Appendix D）。

### E. Detailed Gadgets Bypass Status

Appendix E 的 Table 6 列出所有 gadgets 按 primitive type 分组后的详细检测结果，并标注 PickleScan、ModelScan、HF Picklescan、Protect AI 是否检测到。表中包含多个 ACE gadget 示例，如 `_osx_support._read_output`、`cProfile.run`、`cgitb.lookup`、`logging.config._resolve`、`numpy.f2py.capi_maps.getinit` 等，说明 gadgets 分布在 Python built-in libraries 和 NumPy 等常用依赖中（来源：Appendix E；Table 6）。