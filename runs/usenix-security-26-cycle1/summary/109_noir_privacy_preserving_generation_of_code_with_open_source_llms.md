## 总体概括

这篇文章的大致领域是 privacy-preserving LLM code generation，关注在 cloud-hosted LLM 代码生成场景中保护 client 的 prompts、fine-tuning data 和 generated code。

它要解决的问题是：现有 LLM-powered code generation 服务中，cloud 可以观察用户 prompt、生成代码、prompt embeddings 或 split learning 过程中的 gradients，从而造成 intellectual property leakage、data security risk、prompt reconstruction 和 code reconstruction。作者指出，超过 80% 使用 cloud-hosted generative AI 的公司担心 IP leakage 和 data security，近 45% 报告过 unintended data exposure，并已有 proprietary code leakage 案例（来源：正文，Section 1）。

研究动机是：本地部署或维护完整 LLM 对多数企业成本过高；已有 privacy-preserving prompts、dx-privacy、prompt tuning 或 P3T 方法主要保护 classification 或 training membership，不直接保护 code generation 场景中的 prompt 内容和 generated code 内容。代码生成又比一般文本生成更敏感，因为小的 token 或 embedding 改动会破坏代码语义、语法和单元测试通过率（来源：正文，Section 1、Section 2）。

作者的核心方法是 NOIR：把 open-source LLM 拆成 client-side encoder、cloud-hosted middle blocks 和 client-side decoder。client 本地把 prompt 编码成 embedding 发给 cloud，cloud 只返回 enriched embeddings，client 再本地解码生成代码。NOIR 进一步提出 INDVOCAB、LTOKENIZER 和 STUNING：INDVOCAB 在 token embedding level 提供 ε-IND local differential privacy；LTOKENIZER 用 data-independent randomized tokenizer 隐藏 one-hot vector 与真实 token 的对应关系；STUNING 用 split tuning 对 encoder/decoder 以及可选 cloud LoRA 进行任务适配（来源：Figure 1、Algorithm 1、Figure 7）。

重要成果包括：在 Evalplus 的 MBPP 和 HumanEval 上，NOIR 的 Pass@1 分别达到 76.7 和 77.4；在 BigCodeBench 上达到 38.7，较 original LLM 仅下降 1.77%，同时显著优于 T2T 和 SnD 等 baselines 并抵抗 reconstruction 和 frequency analysis attacks（来源：Abstract）。作者还报告基于 Qwen2.5-Coder-32B-Instruct 的开源 coding agent 在 MBPP、HumanEval、BigCodeBench 上 Pass@1 分别为 83.6、85.4、47.2（来源：正文，Section 10）。

## 1. Introduction

论文首先指出 commercial LLM-powered code generation 虽然提升开发效率，但 cloud 可以看到 client prompts 和 generated code，进而推断商业系统中的具体功能、算法和技术实现。作者将目标定义为同时保护 prompt 和 generated code，而不仅是保护训练集 membership 或分类任务输入。

NOIR 的总体贡献包括四点。第一，它是面向 open-source LLM 的 privacy-preserving code generation framework，把 LLM 拆成 encoder、middle part 和 decoder，client 只暴露 prompt embeddings 而非 raw prompts 或 code。第二，它提出 STUNING，用 split learning fine-tuning 来缓解 privacy mechanism 带来的 utility loss。第三，它提出 INDVOCAB 和 LTOKENIZER，应对 embedding reconstruction、gradient reconstruction 和 frequency analysis attacks。第四，它在 CodeLlama-7B、CodeQwen1.5-7B-Chat、Llama3-8B-instruct 以及 MBPP、HumanEval、BigCodeBench 上做了系统评估，并报告在强隐私下保持较高 Pass@1 与低攻击成功率（来源：正文，Section 1）。

作者还强调成本优势：NOIR 使用 1-4 个 attention blocks 的轻量 client encoder/decoder，相比完整本地部署 LLM，可将 client inference/fine-tuning cost 降低约 10x；GPU memory、fine-tuning time 和等价 AWS hosting cost 随数据规模 sub-linear 增长（来源：正文，Section 1）。

## 2. Related Work

本节将 NOIR 与 privacy-preserving prompts 和 privacy-preserving prompt tuning 两类工作区分开。

Privacy-preserving prompts 方面，SnD、TokEmbPriv、Text2Text、RAPT 等方法通过 token replacement 或 embedding perturbation 实现 dx-privacy，但主要面向 classification 或 general NLP，而非 sequence-to-sequence code generation。作者认为这些方法会使同一个 token 在不同 prompts 中被不同噪声扰动，破坏 prompt、instruction、template 与 code 之间的相关性，导致生成代码功能性下降（来源：Table 1、正文，Section 2）。

Privacy-preserving prompt tuning 方面，DP-OPT 等 P3T 方法关注保护 prompt-tuning training set 中的数据点 membership，而 NOIR 关注保护 client prompts 和 generated code 的具体内容，并覆盖 fine-tuning 与 inference 两个阶段（来源：正文，Section 2）。

Table 1 总结了差异：TokEmbPriv、Text2Text、RAPT 和 Split-and-Denoise 都会改变或不一致地处理 prompt 中的 tokens 或 token embeddings，并提供 dx-privacy；NOIR 保持 tokens unchanged/consistent，同时提供 ε-IND（来源：Table 1）。

## 3. Preliminaries

本节给出论文后续使用的基本概念。

在 LLM-based code generation 中，prompt 被 tokenized 成 token sequence，再映射为 token embeddings；模型根据 prompt、instruction 和 template 生成 output code。作者固定 instruction 和 template，把 prompt x 视为主要输入，并使用 temperature h 控制生成多样性（来源：正文，Section 3）。

Differential Privacy 和 Local Differential Privacy 用于解释 NOIR 的隐私目标。经典 ε-LDP 要求任意两个输入经 randomized algorithm 后输出分布相近；NOIR 的场景不同，因为用户或组织在实际部署中可能信任 enterprise client，但不信任 cloud（来源：正文，Section 3）。

Split Learning 是 NOIR 的系统基础：client 保存前几个和后几个 attention blocks，cloud 保存中间 blocks。Reconstruction Attacks 包括 embedding-based Vec2Text 和 gradient-based BiSR，分别从 embeddings 或 back-propagated gradients 重构文本或代码（来源：正文，Section 3）。

## 4. NOIR: Overview, Feasibility, and Threats

本节定义 NOIR 的 CPC 目标：Raw Data Confidentiality、Encoded-Information Privacy 和 Code Confidentiality。Raw data 不应发送给 cloud；prompt/code 的 encoded information 不应被 cloud 解读；代码语法、语义和功能不应被 cloud reconstruct（来源：正文，Section 4）。

NOIR 的 general design 是把 open-source LLM θ 拆为 θe、θm、θd。client 使用 θe 编码 prompt，cloud 使用 θm 处理 embedding，client 使用 θd 生成 code。client 还本地保存 INDVOCAB 和 LTOKENIZER。cloud 可选择不更新 θm，也可只 fine-tune lightweight LoRA 以提升 utility（来源：Figure 1、Algorithm 1、正文，Section 4）。

作者认为该设定可行，因为 open-source LLM 性能已接近 closed-source models，service provider 可以为对 IP/security 敏感的客户提供 split service，且 client 只需运行轻量 encoder/decoder（来源：正文，Section 4）。

### 4.1 Threat Model

威胁模型是 honest-but-curious cloud。cloud 遵守协议但试图重构 training prompts、training output code 以及 inference-time generated code。攻击面包括 prompt embeddings、cloud middle block、原始 decoder、以及 split tuning 中 cloud 观察到的 back-propagated gradients（来源：Figure 2）。

PromptRA 使用 Vec2Text 或 BiSR 重构 prompt；CodeRA 可以从 prompt embeddings 接上 θm⊕θd、从 reconstructed prompt 喂给完整 LLM，或从 gradients 经 BiSR 重构 output code。论文不考虑 client 内部员工与 cloud 串通，因为这会直接暴露 raw data、INDVOCAB、LTOKENIZER、fine-tuned encoder/decoder 和 gradients，超出 NOIR 范围（来源：正文，Section 4.1）。

### 4.2 NOIR’s Defense

NOIR 的防御由两部分组成。INDVOCAB 把原始 vocabulary V 替换为 ε-IND-preserving vocabulary Ṽ，使每个 token embedding 被 adaptive randomized response 随机化，从而阻断 cloud 从 embeddings 还原真实 tokens。LTOKENIZER 则在 client 侧把每个 token 和 embedding 随机映射到 tokenizer index，使 cloud 即便从 gradients 看到 one-hot vector，也会映射到无意义的 cloud-side token（来源：正文，Section 4.2、Figure 7）。

Figure 3 展示了例子：无防御时，cloud 可从 prompt 重构出具有清晰含义的代码；使用 NOIR 后，cloud reconstructed code 变成无意义 token 序列，而 client 仍可得到正确代码（来源：Figure 3）。

## 5. Reconstruction Attacks

本节形式化 PromptRA、CodeRA 和 token-level privacy metrics，并用 defense-free environment 说明风险真实存在。

### 5.1 Prompt Reconstruction Attack

PromptRA 的目标是从 prompt embedding E 或 gradient ∇x,yθm 重构 prompt x。评估指标为 token-level Bleu 和 Rouge。论文设置成功阈值为 Bleu ≥ 20 或 Rouge ≥ 0.4，认为这代表 reconstructed prompt 有 clear gist；ASR 是攻击在全部 prompts 上的平均成功率（来源：正文，Section 5.1）。

作者说明这些阈值是实验评估用，在实际部署中 client 可以查看 reconstructed prompts/outcomes 的 security report，自行判断是否泄漏敏感信息（来源：正文，Section 5.1）。

### 5.2 Code Reconstruction Attack

CodeRA 的目标是重构 output code y。作者从三方面度量泄漏：Bleu/Rouge 衡量 information privacy；CodeBleu 衡量 code syntax 和 semantic similarity；Fusi 衡量与 ground-truth code 共享通过 unit tests 的功能性。Fusi 的定义是 reconstructed code 和 ground-truth code 同时通过的 unit tests 占 ground-truth code 通过 tests 的比例（来源：正文，Section 5.2）。

CodeRA 的成功阈值是 Bleu ≥ 20 或 Rouge ≥ 0.4，CodeBleu ≥ 20，或 Fusi > 0。作者强调 Fusi 更严格，因为代码只要一个 token 错误就可能无法通过测试，而 Bleu/Rouge/CodeBleu 仍可能较高（来源：正文，Section 5.2）。

### 5.3 Token-level Privacy Metrics

除 Bleu、Rouge、CodeBleu、Fusi 外，论文还报告 CRTx、CRTy，即 prompt/code 中正确重构 token 的比例；并报告 leak，用于判断 reconstructed code 中是否包含 imported packages、variable names、function names 等敏感信息（来源：正文，Section 5.3）。

### 5.4 Initial Assessment of PromptRA, CodeRA

作者在 defense-free environment 中使用 CodeLlama-7B、CodeAlpaca 和 MBPP 评估攻击。设置为 first attention block 作为 encoder，last four attention blocks 作为 decoder，其余 middle blocks 在 cloud；CodeAlpaca 约 18k data points，MBPP 有 974 data points（来源：正文，Section 5.4）。

无 fine-tuning 且 prompt 不含 test cases 时，PromptRA 在 MBPP training/test 上 Bleu 为 34.17/35.53，Rouge 为 0.66/0.67，privacy ASR 均为 0.96。prompt 含 test cases 时，PromptRA ASR 降至 0.50/0.54，但 CodeRA 仍很强：Bleu 74.32、Rouge 0.86、CodeBleu 67.87、Fusi 0.46，并产生超过 97% privacy ASR、98.25% code confidentiality ASR、46.5% code functionality leakage（来源：Table 2、正文，Section 5.4）。

即使 client fine-tunes 并隐藏 encoder/decoder，攻击仍然严重：prompt privacy ASR 可达 51%，无 test cases 的 prompt ASR 可达 95.5%，code privacy ASR 可达 99%，code confidentiality ASR 为 97%，code functionality ASR 平均为 45.75%。MBPP 上 CRTx=0.28、CRTy=1.0；BigCodeBench 上 sensitive information leak score 也高达 0.98（来源：Table 2、正文，Section 5.4）。

## 6. IND-preserving Vocabulary

本节提出 INDVOCAB，用 token embedding level 的 ε-IND 保护 prompt 和 code。核心思想是：不要每次 prompt 中出现 token 时独立加噪，而是对 vocabulary 中每个 token embedding 只做一次 adaptive randomization，形成一致的 IND-preserving embeddings。这样既让 cloud 难以区分真实 token，又保留 prompt、instruction、template 和 code 的相关性（来源：正文，Section 6）。

### 6.1 INDVOCAB

ε-INDVOCAB 定义为：任意两个 vocabulary tokens t 和 t' 的 embeddings 经 randomized algorithm M 后，其输出概率比至多为 e^ε。client 用 Ṽ={t,ẽt} 替换原始 vocabulary V，使 cloud 最多只能恢复 randomized embeddings，而不是 ground-truth token embeddings（来源：正文，Section 6.1）。

作者用 Adaptive Randomized Response, ARR 实现 INDVOCAB。ARR 对 token embedding 的每个 feature 独立决定保留原值或替换为其他 token 的相似 feature value，并让越相似的 feature value 被选中的概率越高。Theorem 1 给出 βi 和 εi 的约束，Theorem 2 说明对所有 features 组合后得到总 privacy budget ε=Σiεi（来源：Algorithm 1、正文，Section 6.1）。

作者强调 post-processing property：一旦 token embedding 被 IND 保护，同一 token 在多个 prompts 中出现不会额外消耗隐私预算，也不会削弱 ε-IND guarantee（来源：正文，Section 6.1）。

### 6.2 Prompt-Level Protection

作者把 token-level INDVOCAB 与 prompt-level reconstruction risk 联系起来。若 reconstructed prompt 和 ground-truth prompt 长度相同，Rouge-F1 和 Bleu 都等于正确重构 token 数 C 除以 prompt 长度 |x|。论文给出 upper-bounded probability，说明 cloud 重构达到 clear gist 阈值 ρ 的概率随 vocabulary size、prompt length 和 ε 变化（来源：正文，Section 6.2）。

在 ε=13、prompt length |x|=200、modern LLM vocabulary 超过 151k tokens、γ≤0.146 的条件下，clear-gist upper-bounded reconstruction risk 小于 5.5×10^-11；作者将其类比为猜测 8-character lowercase password 的量级。若 ε=9，保护更强；对于 20-word prompt，作者给出的 brute-force 时间估计达到 2.4e94 years（来源：正文，Section 6.2）。

### 6.3 Advantages of INDVOCAB

INDVOCAB 的优势是保持 tokens unchanged 并注入 negligible noise。T2T 会改变几乎所有 prompt/test case tokens，SnD 虽不改 token 但注入大量 embedding noise；NOIR 保持 token 不变且 embedding L1 distance 明显更小。实验中 SnD 的平均 L1-norm distance 约 645k，而 NOIR 为 98.06；NOIR 的平均 L1 distance 102.13 也显著小于 T2T，p-value < 3.3e-100（来源：Figure 4、正文，Section 6.3）。

在 bi-gram angular change 和 vocabulary token angular change 上，NOIR 也优于 T2T/SnD。Figure 5 显示 INDVOCAB 的 average bi-gram angular change 至少提升超过 33%，说明它更好保持 sequential token correlation 和 vocabulary-level angular correlation（来源：Figure 5）。

ARR 相比 Uniform Randomized Response 更偏向选择与原 feature 相似的替代值，因此在相同 IND protection 下更好保留 embedding utility（来源：Figure 6）。作者还比较 Gaussian、Laplace、Duchi、Piecewise、Hybrid、Three-outputs、Adaptive OME、XRand 等 LDP 机制，认为它们在 4096-dimensional embeddings 上会因 sensitivity 和 privacy budget accumulation 产生过大噪声；NOIR 的 ARR 通过使用 -Δ/m 调整概率，使 privacy budget 对 embedding size 更不敏感（来源：正文，Section 6.3）。

## 7. STUNING and LTOKENIZER

本节解决两个问题：INDVOCAB 会造成 encoder output distribution 与 cloud-hosted LLM input distribution misalignment；而 split tuning gradients 又可能泄漏 output tokens 的 one-hot vectors。

STUNING 使用 split tuning：client 用 decoder 输出 logits 和目标 token one-hot vector 计算 loss 与 decoder gradient，再把 gradient 传到 cloud middle block；cloud 计算 middle block LoRA gradient 后继续把梯度传回 client encoder；client 更新 θe 和 θd，cloud 可更新 θm 的 LoRA。这样可以在不共享 raw data 的情况下缓解 IND noise 放大的 misalignment（来源：Algorithm 1、正文，Section 7）。

作者强调 STUNING 的效率：client 只需 fine-tune one encoder attention block 和 four decoder attention blocks；cloud 可选择是否 fine-tune θm 的 LoRA，不更新 LoRA 也只带来约 2% utility drop（来源：正文，Section 7、Section 8 Q12）。

LTOKENIZER 用来防御 gradient-based CodeRA。它把 INDVOCAB 中每个 token 和 embedding 随机分配到 client-side tokenizer 的 index。比如真实 token “function” 被映射到随机 index γ，对应 one-hot vector [1γ]；cloud 使用自己的 open-source tokenizer 解释 γ 时会得到无关 token，例如 “jump”。cloud 猜中 client token index 的概率是 1/|V|，因此 one-hot vector 与 tokenizer mapping 受到保护（来源：Figure 7、正文，Section 7）。

作者还讨论 averaging attacks，认为在 cloud 无法获得 client tokens、raw embeddings、prompts、code 或内部辅助信息时，对 IND-preserving embeddings 做平均不会泄漏额外信息，因为 DP post-processing property 仍成立；内部人员串通仍不在威胁模型内（来源：正文，Section 7）。

## 8. Experimental Results

本节系统评估 privacy-utility trade-off、对 PromptRA/CodeRA/frequency analysis 的防御、不同 LLM 与数据规模、fine-tuning 成本和 latency。

实验配置包括 CodeLlama-7B、CodeQwen1.5-7B-Chat、Llama3-8B-instruct，vocabulary sizes 分别为 32k、92,416、128,256；默认使用 CodeLlama-7B。client 运行 one encoder block 和 four decoder blocks，其余由 cloud 托管；token embedding size m=4096；temperature h=0.25（来源：正文，Section 8）。

数据集包括 Evalplus 的 MBPP 和 HumanEval，以及 BigCodeBench。client 先在 CodeAlpaca 约 18k Python data points 上 fine-tune，再在 HumanEval 上评估；也在 MBPP 上作为 client private data 重新 fine-tune。ablation 中，作者用 Stack dataset 扩充 CodeAlpaca 到约 376k data points（来源：正文，Section 8）。

Baselines 包括 T2T、SnD、fClean 和 Clean。评估指标为 Pass@r，其中 n=2r；Pass@r 表示 r 个 generated code candidates 中至少一个通过所有 unit tests 的概率（来源：正文，Section 8）。

Q1 的结果显示，T2T 和 SnD 在 MBPP/HumanEval 上跨不同 ε 基本无法生成可通过测试的代码，Pass@1 为 0；NOIR 在 ε=13 时 Pass@1 为 41.71（MBPP）和 45.76（HumanEval），相对 defense-free upper bound 仅下降 0.26% 和 1.14%（来源：Figure 8、正文，Section 8）。

Q2 显示更强隐私会降低 Pass@1：ε=1 时 NOIR Pass@1 为 32.22（MBPP）和 31.1（HumanEval）。但生成多个候选可恢复 utility：ε=1 时 Pass@10 达到 50.01（MBPP）和 49.24（HumanEval），分别提升 55% 和 58.3%；更大 ε 下 Pass@10 甚至超过 defense-free Pass@1（来源：Figure 9、正文，Section 8）。

Q3 说明 Pass@r 的额外成本主要是为每个 prompt 多生成 r-1 个候选，并用 test cases 选择最佳代码；由于 decoder 轻量，client 本地计算成本较低，但通信和费用会随额外生成次数线性增加（来源：正文，Section 8）。

Q4 评估对 RAs 的防御。对 MBPP training set 中无 test cases 的 prompts，NOIR 在 ε=1 时把 PromptRA privacy ASR 从 defense-free 的 96% 和 51% 降到平均 7%，对应 92.7% 和 86.27% 改善；HumanEval code completion 中 PromptRA privacy ASR 为 0.0（来源：Figure 10、正文，Section 8）。对 CodeRA，NOIR 将 privacy 和 confidentiality ASR 在各 ε 下都降为 0%，Fusi ASR 也为 0.0%；MBPP 上 CRTx 和 CRTy 分别降到 0.028 和 0.108，显著低于 defense-free 的 0.28 和 1.00；sensitive information leak 为 0.038，而 defense-free 为 0.98（来源：Figure 11、正文，Section 8）。

Q5 显示 NOIR 抵抗 frequency analysis。token-based attack 在 32k vocabulary 中只能恢复 instruction template 中的 6 个 tokens：Write、a、Python、function、to、⟨|im_end|⟩；sequence-based attack 只能恢复 3 个 tokens：Write、a、Python。排除这些系统模板 tokens 后，privacy ASR 为 0.0（来源：Figure 12、正文，Section 8）。

Q6 比较不同 LLM。CodeQwen1.5-7B-Chat 在 NOIR 中对 MBPP 和 HumanEval 表现最好，但与 Clean model 仍有差距，作者认为原因是训练数据不足和 privacy budget 较小（来源：Figure 13、正文，Section 8）。

Q7 显示扩大训练数据和 ε 能显著提升 utility。把 CodeAlpaca 从约 18k 扩展到约 68k、106k、376k 后，NOIR 在 MBPP 上 Pass@1 从 39.2 提升到 59.3，使与 Clean CodeQwen1.5-7B-Chat 的差距从 42.3% 缩小到 12.7%。使用 376k data points 时，将 ε 提高后 Pass@1 从 54.8 提升到 65.2，接近 defense-free fClean 的 67.9，仅下降 3.9%。HumanEval 上 Pass@1 从 46.3 提升到 65.9；BigCodeBench “Instruct” 上 NOIR Pass@1 为 31.1，而 clean model 为 31.7，仅下降 1.8%；此时 CodeRA 和 PromptRA ASR 仍为 0.0（来源：Figure 14、正文，Section 8）。

Q8 说明扩大训练数据和 privacy budget 不会提高 RAs 成功率，Figure 15a 中 ASR 约为 0.0。作者解释 CodeQwen1.5-7B-Chat 的 instruction 与 prompt 更长、涉及更多 vocabulary tokens，因此 reconstruction probability upper bound 更低（来源：Figure 15、正文，Section 8）。

Q9 ablation 显示两个组件缺一不可：关闭 LTOKENIZER 并使用 open-source tokenizer 时，CodeRA 变得有效；关闭 INDVOCAB 并使用 open-source vocabulary 时，PromptRA 变得有效。因此 INDVOCAB 主要防 PromptRA，LTOKENIZER 主要防 CodeRA，组合后才能同时保证代码质量和安全（来源：Figure 15、正文，Section 8）。

Q10 评估 STUNING。只训练 decoder 或 shortcut model（移除 middle block θm，仅拼接 encoder 和 decoder）在 CodeLlama-7B、ε=13 下 Pass@1=0.0，说明 encoder、decoder 和 θm 的联合 split tuning 是必要的。对 encoder/decoder 使用 LoRA 收益很小；用 zeroth-order optimization fine-tune encoder 需要每个 data point 每次 training iteration 额外 50 次 inference，且没有明显性能收益（来源：正文，Section 8）。

Q11 评估 client cost。使用 A100-80GB GPU，在 CodeQwen1.5-7B-Chat 上从 18k 到 376k data points 扩大训练数据时，数据规模增加 20.89x，但 GPU memory 只从 49.92GB 增至 67.70GB，即 1.36x；AWS 费用从 $152 增至 $2,394（来源：Figure 16、正文，Section 8）。

Q12 说明 cloud 可以不 fine-tune θm 的 LoRA，以减少计算复杂度，utility 只下降约 2%（来源：正文，Section 8）。Q13 显示固定 encoder 为 one block 时，增加 decoder attention blocks 有助于性能；增加 encoder blocks 反而无益，因为 privacy noise 会在 latent space 中进一步传播（来源：正文，Section 8）。Q14 的 latency 结果显示，Qwen2.5-Coder-32B-Instruct 在同 cloud region 部署时，完整模型单机为 22.96 tokens/s，NOIR 为 21.49 tokens/s，说明 co-located client/cloud 场景下 latency overhead 较小（来源：正文，Section 8）。

## 9. Discussion

本节讨论 practicality、security auditing、general text generation 和未来方向。

Practicality 方面，作者承认 LLM vendors 未必有动力采用 split learning，但第三方 service providers 可以基于 open-source LLM 提供 NOIR，为对 data security 和 IP 敏感的企业收费。系统实践上需要 client-side encoder/decoder 与 cloud-hosted middle block 的无缝集成（来源：正文，Section 9）。

Security auditing 方面，作者指出更强 adversary 可能控制 cloud-side LoRA，通过多 prompts 上的 IND-preserved embeddings 分布建模噪声模式，或者利用 cross-embedding similarity 和 cross-prompt clustering 推断 token 语义。作者的 pilot study 在 Qwen2.5-Coder-32B-Instruct 和 Qwen3-32B 上用 public MBPP training set 做 clustering，position-based clustering 可恢复系统 prompt template 中少量 persistent tokens，如 Python、function、a、write、to；加入最长 8 个随机字符的 dynamic prefix 可阻断这种边际泄漏且不影响性能，但 20 个字符的过强 prefix 会降低性能（来源：正文，Section 9）。

Text Generation 方面，NOIR 当前主要面向 private code generation。作者认为扩展到 general text generation 需要重新适配 vocabulary、tokenizer、training data、architecture 和 reconstruction defenses。其 trial system 已部署在 noir.oppyai.com，并在 Appendix E 中报告 Qwen3-32B 的 general reasoning pilot（来源：正文，Section 9）。

作者还提出两个未来方向：Embedding Alignment，需要在 cloud 只看到 malicious embeddings 的情况下识别恶意请求；Proprietary LLMs，需要用 feature transformation 如 NVIB 对齐 open-source client encoder/decoder 与 proprietary cloud model 的 embedding size（来源：正文，Section 9）。

## 10. Conclusion

论文总结 NOIR 是一个基于 open-source LLM 的 privacy-preserving code generation framework。client 本地 encoder 生成 prompt embeddings，cloud middle model 返回 enriched embeddings，client decoder 本地生成代码。为抵抗 cloud reconstruction，NOIR 提出 ε-IND-preserving vocabulary, INDVOCAB、randomized tokenizer, LTOKENIZER 和 STUNING（来源：正文，Section 10）。

实验与理论结果表明，NOIR 相比 SoTA baselines 在强隐私下保持更高 code generation utility，同时保护 data privacy、code confidentiality 和 code functionality，抵抗 honest-but-curious cloud 的 reconstruction 和 frequency analysis attacks（来源：正文，Section 10）。

为展示实用性，作者开源 NOIR，并提供基于 Qwen2.5-Coder-32B-Instruct 的 privacy-preserving coding agent、web service 和 Visual Studio extension。该版本 Pass@1 达到 83.6（MBPP）、85.4（HumanEval）和 47.2（BigCodeBench）（来源：正文，Section 10）。