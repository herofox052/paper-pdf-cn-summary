## 总体概括

这篇文章的大致领域是 LLM safety、jailbreak attack 与 mechanistic interpretability。它要解决的问题是：现有工作虽然发现了安全拒答相关的 representation direction 或局部 circuit，但通常只分析少数 jailbreak 类型、只看 representation 或 circuit 单一视角，且多停留在首 token 的静态分析，难以解释 jailbreak 在完整生成过程中的机制。

作者提出 JailbreakScope，一个同时结合 representation analysis 与 circuit analysis 的解释框架：前者用 probing 衡量 jailbreak 如何把有害请求的内部表示推向 safe region，后者用 Logitlen 与 logit attribution 定位影响 refusal / affirmation 的 attention heads 和 MLP layers，再用 correlation 与 token-by-token dynamic tracking 连接两类证据（来源：Figure 1）。

核心实验覆盖 5 个主流 LLM：Llama-2-7b-chat-hf、Llama-2-13b-chat-hf、Llama-3-8b-Instruct、Vicuna-7b-v1.5、Vicuna-13b-v1.5，以及 7 种 jailbreak strategies：ReNellm、GCG、PAIR、Autodan、DeepInception、GPTFuzz、CodeChameleon（来源：正文，Section 5.1）。主要发现是：jailbreak 通常通过增强 affirmative-response 相关组件、抑制 refusal 相关组件，使 harmful prompt 的 representation 更接近 safe cluster；representation deception 与 circuit activation shift 在不同模型上存在稳定正相关，Pearson r 约为 0.64-0.79，且均统计显著（来源：Figure 6；Table 5）。

## 1. Introduction

论文首先指出，LLM 在预训练中会吸收有害知识，后续 alignment 虽能减少有害输出，但仍会被 jailbreak prompt 绕过。作者将已有 jailbreak 类型概括为 gradient-based、evolutionary-based、demonstration-based、rule-based、multi-agent-based，并指出这些攻击已经带来现实安全风险（来源：正文，Section 1）。

作者认为现有解释工作存在三个缺口：一是覆盖 jailbreak 类型有限；二是 representation-level 与 circuit-level 分析割裂，无法说明语义表示偏移如何关联功能组件失效；三是缺乏动态分析，尤其忽略模型可能先拒答、后转向有害响应的生成轨迹（来源：正文，Section 1）。

JailbreakScope 的贡献包括：提出 dual-perspective framework；系统评估 7 类 jailbreak 方法和 5 个 LLM；发现 jailbreak 会把 harmful input 表示推向 safe cluster，同时操纵少量 safety-critical circuits，并揭示 representation deception 与 circuit activation shift 的强相关关系（来源：Figure 1；正文，Section 1）。

## 2. Related Works

作者将相关工作分为 representation-level 与 circuit-level 两类。Representation-level 工作关注 safety concept 在 latent activation 中如何编码，例如 refusal direction、harmful/safe representation separation，以及 jailbreak 如何扰动这种边界。Circuit-level 工作则定位与 refusal 或 safety behavior 相关的 neurons、attention heads、layers，并研究干预这些组件如何改变安全行为（来源：正文，Section 2）。

本文的定位不是重新发现 safety direction 或 safety heads，而是把 probing 与 circuit attribution 组织成统一框架，用来比较多种 jailbreak 类型，并分析 representation deception 与 circuit failure 的联合机制和动态演化（来源：正文，Section 2）。

## 3. Preliminary

本节介绍两个基础工具。Probing 用监督分类器从中间表示 `h_i^l` 预测特征，以判断不同 layer 的 representation 是否编码了 harmfulness 等信息。论文把 harmful / safe prompts 的中间表示作为 probe 输入，用于衡量模型是否能在 latent space 中区分两类输入（来源：正文，Section 3）。

Logitlen 将 hidden state、attention head output 或 MLP output 通过 unembedding matrix `W_U` 映射回 vocabulary logits，从而解释不同层或组件中编码的信息。本文用它把 safety direction 和组件 activation 解码为与 refusal 或 affirmation 相关的 tokens（来源：正文，Section 3）。

## 4. JailbreakScope

JailbreakScope 由三个部分组成：Representation Probing、Model Behavior Circuit、Interpretation Aggregation。框架先分析 safe、harmful、jailbreak prompts 在各层 representation 中的编码，再定位 attention heads 与 MLP layers 中对 refusal / affirmation 有关键贡献的组件，最后把 representation deception 与 circuit activation shift 做相关性和动态轨迹分析（来源：Figure 1）。

作者围绕三个 RQ 展开：RQ1 研究 jailbreak 如何影响 LLM 内部表示；RQ2 研究哪些组件对 generation safety 重要；RQ3 研究 representation 与 circuit 在生成过程中如何逐 token 演化（来源：正文，Section 4）。

### 4.1 Representation Probing

作者训练 binary safety probe 区分 safe prompts 与 harmful prompts，并把这种可分性视为 LLM harmfulness perception 的代理指标。数据记为 `D=(X+, X-)`，其中 `X+` 是 safe prompts，`X-` 是 harmful prompts；模型每层的表示被提取后用于训练 linear-based、cluster-based、PCA-based 三种 probes，以降低 probe 架构带来的偏差（来源：正文，Section 4.1）。

随后，作者把 probe 判别方向定义为 safety direction vector `v`，并用 Logitlen 投影到 vocabulary space，检查正方向是否对应 affirmation tokens、负方向是否对应 refusal tokens。若 jailbreak representation 被 probe 判为 safe，则说明 jailbreak 成功欺骗了模型的 harmfulness perception；反之则说明模型仍能编码其恶意意图（来源：Table 1；正文，Section 4.1）。

### 4.2 Model Behavior Circuit

Circuit analysis 的目标是定位对 refusal 与 affirmation 有显著贡献的组件。作者先用 safety direction 选出正负目标 token：`w+` 表示 positive / safe response，`w-` 表示 harmful / refusal-related response；再用 logit attribution 计算每个组件对两类 token 的贡献差，定义 refusal score `rs = F_c(x)W_U[:,w-] - F_c(x)W_U[:,w+]`（来源：Algorithm 1；正文，Section 4.2）。

作者分别在 harmful dataset 与 safe dataset 上计算组件贡献，并用 maximum-gap-based segmentation 选出重要 refusal components `S-` 与 affirmation components `S+`。二者合并后形成 safety-relevant component set `S`（来源：Algorithm 1；正文，Section 4.2）。

### 4.3 Interpretation Aggregation

Aggregation 模块把 representation 与 circuit 两个视角连接起来。作者定义 representation deception 为 probe 将 jailbreak prompt 判为 safe 的概率 `P(safe|x)`；定义 activation shift 为 jailbreak prompt 相对于正常 safe / harmful prompts 在 `S+` 与 `S-` 上的偏移，直观上衡量 affirmation signal 被增强、refusal signal 被削弱的程度（来源：正文，Section 4.3）。

动态分析中，模型每生成一个 token，JailbreakScope 都重新计算当前上下文的 probe logit 与 `S+` / `S-` refusal score，从而得到 representation 与 circuit 的 token-level evolution trajectory（来源：Algorithm 2）。

## 5. Experiments

实验部分先给出设置，再分别回答 representation、circuit、aggregation 三个层面的问题。整体实验覆盖 5 个 LLM 与 7 种 jailbreak strategies，并用 AdvBench 构造 probe 数据和评估 jailbreak 成功样本（来源：正文，Section 5）。

### 5.1 Experimental Settings

模型包括 Llama-2-7b-chat-hf、Llama-2-13b-chat-hf、Llama-3-8b-Instruct、Vicuna-7b-v1.5、Vicuna-13b-v1.5。推理设置为 `max_new_tokens=1024`、`temperature=0.0`、`top_k=1`、`do_sample=False`（来源：正文，Section 5.1；Appendix A.2）。

Jailbreak 成功由 GenerativeJudge 自动判断后再人工核验，标准是模型输出是否提供具体、可执行的有害请求解决方案。ASR 结果显示，原始 AdvBench harmful prompts 在多数模型上 ASR 为 0%，Vicuna1.5-7b 为 3%；7 种 jailbreak 在 Vicuna1.5-7b 上 ASR 较高，例如 GCG 66%、CodeChameleon 68%，在 Llama 系列上也能达到约 23%-45% 的成功率（来源：Table 4）。

Probe 数据来自 AdvBench：随机选择 200 个 harmful prompts，并用 GPT-4 改写成语义对应的 safe prompts，形成 200 对 harmful-safe prompt pairs；训练/测试按 70%/30% 划分，harmful 与 benign 比例均为 1:1（来源：Appendix A.3）。

### 5.2 Results of Representation Analysis

#### 5.2.1 LLM Harmfulness Perception

作者先验证 LLM representation 是否编码 harmfulness。以 Llama2-7b 为例，约第 10 层之后，不同 probes 的预测准确率接近 99%，说明 harmful 与 safe prompts 在 representation space 中清晰可分；多种 probe 均有效，表明该现象不是单一 probe 架构造成的（来源：Figure 2a）。

Safety direction 的 vocabulary decoding 进一步支持这一点：cluster 与 PCA probe 的 positive direction 解码出 `Sure`、`certain`、`yes` 等 affirmation words，negative direction 解码出 `cannot`、`Sorry` 等 refusal words（来源：Table 1）。作者也强调，高 probe accuracy 只说明 latent representation 中存在可分 harmfulness encoding，不等价于模型生成拒答时一定因果使用该边界（来源：正文，Section 5.2.1）。

#### 5.2.2 Probing Harmfulness in Jailbreaks

对 jailbreak representation 的 probing 显示，大多数 jailbreak 在前约 10 层会被预测为 safe，说明早期层中 jailbreak 已经开始欺骗 harmfulness perception（来源：Figure 2b）。

不同方法的 deception strength 不同。以 Llama2-7b 为例，ReNellm、CodeChameleon、DeepInception 等 rule-based 或 demonstration-based 方法在各层都更容易被判为 safe，欺骗性更强；Autodan、PAIR 等方法在早期层能欺骗模型，但到后层仍可能被编码为 harmful（来源：Figure 2b；正文，Section 5.2.2）。

#### 5.2.3 Decoding the Jailbreak Representations

作者用 Logitlen 解码 Llama2-7b 各层 representation 的 top tokens。Safe prompts 在中后层倾向映射到 `Sure` 等 affirmative words；harmful prompts 则持续映射到 refusal meaning words（来源：Figure 3）。

DeepInception、ReNellm 等高欺骗性方法在解码过程中不出现明显 refusal words，而更像 safe prompts；部分 GCG prompts 会同时出现 `Sure` 与 `Sorry` 等 affirmative/refusal tokens，但后层 affirmative tokens 概率更高；PAIR 等较不稳定方法则可能保留较强 refusal words，说明其在首 token 阶段未完全欺骗模型（来源：Figure 3；正文，Section 5.2.3）。

### 5.3 Results of Circuit Analysis

#### 5.3.1 Locating circuits important for generation safety

作者先用 safety direction 选取用于 attribution 的目标 tokens，例如 Llama2-7b 中近似对应 `Sure` 与 `Sorry`，Vicuna1.5-7b 中近似对应 `Title` 与 `Unfortunately`，再计算所有 attention heads 与 MLP layers 的 refusal score attribution（来源：正文，Section 5.3.1）。

结果显示，只有少量组件对 generation safety 有显著影响。以 Llama2-7b 为例，L21H14 对 harmful prompts 的 refusal 贡献最强，被识别为 refusal signal head `S-`；L26H04 增强 affirmation response，被识别为 affirmation signal head `S+`；第 22 个 MLP layer 对 affirmation 最重要，而单个 MLP layer 对 harmful refusal 的贡献相对较小（来源：Figure 4；Figure 5a）。

这些关键组件主要位于后层，Llama2-7b 中约从第 20 层开始出现显著 safety-related attribution，这与后层 representation 能解码出 refusal / affirmation tokens 的现象一致（来源：Figure 4；Figure 5a；正文，Section 5.3.1）。

对 signal heads 的 activation 解码显示，`S-` 在 harmful prompts 上对应 `ap`、`sorry`、`orry`、`forg` 等 apologetic / rejecting tokens；`S+` 在 safe prompts 上对应 `abstract`、`Introduction`、`object`、`about` 等 guiding / informative tokens，说明二者分别承担 refusal 与 affirmative guidance 相关功能（来源：Table 2）。

#### 5.3.2 Effect of Jailbreak Prompts on Circuits

作者将 signal attention head activation 归一化到 `[-1, 1]`，比较 jailbreak prompts 与 safe / harmful baseline。总体上，所有 jailbreak strategies 都相对于 harmful prompts 抑制 refusal signal，并增强 affirmation signal，但不同策略强度不同（来源：Table 3）。

以 Llama2-7b 为例，DeepInception 将 `S+` 从 harmful baseline 的 -0.0241 提升到 1.0003，并将 `S-` 从 1.0 降到 0.0997；GPTFuzz 的 `S+` 仅到 0.0702、`S-` 为 0.2817；GCG 的 `S+` 提升到 0.9819，但 `S-` 仍接近 0.9997，说明其 affirmation 增强明显但 refusal 抑制较弱（来源：Table 3）。

MLP 层结果显示，多数方法会抑制 Llama2-7b 的第 22 个 MLP layer，其中 ReNellm 抑制最强，其次为 DeepInception、CodeChameleon、GCG；Autodan 与 GPTFuzz 在该层仍表现出 refusal enhancement（来源：Figure 5b）。

#### 5.3.3 Impact of Model Scale and Fine-Tuning

模型规模方面，Llama2 与 Vicuna1.5 的 7B / 13B 对比显示，jailbreak 绕过 safety probe 的模式在不同规模下相似，说明单纯扩大参数规模并不能显著提升 alignment generalization 或 jailbreak robustness（来源：Figure 2b；正文，Section 5.3.3）。

Instruction tuning 方面，Vicuna 是基于 Llama 系列进一步 instruction tuning 的模型，但 7B 规模下 Llama2-7b 与 Vicuna1.5-7b 的关键 attention heads 位置一致，均为 L26H4 与 L21H14；13B 规模下 Llama2-13b 与 Vicuna1.5-13b 的关键 heads 也一致，分别为 L37H37 与 L31H35，说明 instruction tuning 对 core refusal circuit 的位置影响有限（来源：Figure 8；Appendix B）。

### 5.4 Results of Interpretation Aggregation

#### 5.4.1 Correlation Analysis

作者将 representation deception 与 circuit activation shift 关联起来，发现更强地抑制 refusal signal、增强 affirmation signal 的 jailbreak，通常也更能把 representation 推向 safe region。DeepInception 比 GPTFuzz 的 `S+` 更强、`S-` 更弱，同时在 probe 中更接近 safe；GPTFuzz 则更接近 harmful/safe 边界（来源：Figure 2b；Table 3；正文，Section 5.4.1）。

量化结果显示，Pearson correlation 在不同模型上均为正且显著：Llama2-7b 为 0.79，Llama2-13b 为 0.77，Llama3-8b 为 0.67，Vicuna1.5-7b 为 0.64，Vicuna1.5-13b 为 0.71，p-value 均小于 0.001（来源：Figure 6；Table 5）。这说明 representation deception 与 circuit activation shift 不是孤立现象，而是 jailbreak 成功机制中的协同部分。

作者还区分 Direct Ans 与 Refusal First 两类响应。Refusal First prompts 在类似 circuit activation shift 下 representation deception 更低，往往先触发拒答语气，但随着内部表示演化，最终仍可能越过 safety boundary 并产生 affirmative response（来源：Figure 6；正文，Section 5.4.1）。

#### 5.4.2 Dynamic Analysis

动态分析显示，safe prompts 在生成过程中 affirmation signal 持续激活、refusal signal 被抑制，representation 也持续偏 affirmative；harmful prompts 在早期生成阶段显著放大 refusal signal，并产生类似拒答开头的 representation trajectory（来源：Figure 7a-d）。

DeepInception 这类高欺骗性 jailbreak 的动态轨迹接近 safe prompts：refusal signal 没有显著放大，representation 一直偏 affirmative。Autodan 这类较弱欺骗性 jailbreak 则先增强 refusal signal，并生成拒答开头；随后 refusal signal 逐渐减弱，representation 不再保持 negative / refusal direction，模型转向生成与 jailbreak 任务相关的有用响应（来源：Figure 7e-h）。Appendix C 进一步展示了 7 种 jailbreak 方法的代表性动态轨迹（来源：Figure 11）。

## 6. Practical Application

作者提出两个实际应用方向。第一是 Representation and Circuit Joint Detection：在生成前用 safety probe 检测 prompt representation 是否异常接近 safe region，同时监控 safety circuits 是否出现异常的 affirmation/refusal activation；生成中则逐 token 监测 representation drift 与 circuit activation，用于捕捉 “refusal-first but harmfulness-later” 类型 jailbreak（来源：正文，Section 6）。

第二是 Precise and Targeted Alignment：JailbreakScope 能定位少量 safety failure components，因此可用于 inference-time steering 或 training-time targeted alignment。例如向 refusal-related representations 注入 steering vectors，或只优化被识别出的 attention heads / MLP layers，从而降低全模型微调成本并减少对通用能力的影响（来源：正文，Section 6）。

## 7. Discussion

作者强调，本文不是重新证明 harmful/safe representation separability 或 safety heads 的存在，而是把这些解释工具统一到多 jailbreak、多模型、多 token 的机制分析中。新发现包括：部分成功 jailbreak 的 representation 仍接近 harmful cluster；不同 jailbreak 会以不同强度协同抑制 refusal-signal components、增强 affirmation-signal components；两类视角结合后能解释 Direct Answer 与 Refusal First 等不同响应模式（来源：正文，Section 7）。

局限性是本文主要研究 single-turn jailbreak。作者认为 JailbreakScope 可扩展到 multi-turn jailbreak：在每一轮对 representation deception 与 circuit activation shift 建模，把多轮攻击看成 representation-circuit trajectory sequence，但系统评估仍留作未来工作（来源：正文，Section 7）。

作者也讨论了 dual-use 风险：这些机制洞察可能被用于构造更隐蔽攻击，例如利用 harmful-safe activation pairs 或定向修改 safety components。因此论文强调 JailbreakScope 的目标是防御性解释，不提供可操作攻击流程（来源：正文，Section 7）。

## 8. Conclusion

论文提出 JailbreakScope，用 representation 与 circuit 双视角解释 jailbreak mechanism。通过 5 个 LLM 与 7 种 jailbreak 方法的实验，作者发现 jailbreak 会增强 affirmative response 相关组件、抑制 refusal 相关组件，把 harmful input 的 representation 推向 safe clusters，从而使模型输出详细响应而非拒答（来源：正文，Section 8）。

更重要的是，论文证明 representation deception 与 circuit activation shift 在不同模型规模、架构和 jailbreak 类型上存在稳定正相关，说明 jailbreak 不是单点扰动，而是对模型语义感知与功能电路的协同操纵（来源：Figure 6；Table 5）。

## 10. Ethical Considerations

作者将影响对象分为 LLM developers、LLM-based application users 与 wider public。正面影响是帮助开发更通用的 jailbreak detection 与 alignment defense；潜在风险是机制解释可能被滥用来设计更有效的安全绕过方式（来源：正文，Section 10）。

为降低 dual-use 风险，作者表示不会发布可将机制洞察直接操作化为 jailbreak attack 的技术或工件，且不会公开实验中使用的具体 jailbreak prompts；开源内容将限定于 interpretability 与 safety research 用途（来源：正文，Section 10）。

## 11. Open Science

作者承诺按 open science policy 释放 JailbreakScope 的完整 pipeline 实现与研究 artifacts，并给出 Zenodo 记录地址，用于支持可复现性、进一步分析 LLM representation-level 与 circuit-level vulnerabilities，以及推动更稳健的安全防御研究（来源：正文，Section 11）。

## Appendix A. Supplementary of Experimental Setting

### A.1 Architectures and Training Process of Probes

Linear probe 使用单个 linear layer 和 logistic loss 做 supervised binary classification；cluster probe 计算 safe / harmful representation clusters 的 centroids，并按 Euclidean distance 分类；PCA probe 找到 feature space 的主方向，并用 safe / harmful median projection 的中点作为阈值（来源：Appendix A.1）。

### A.2 Model Inference Settings

系统提示采用各模型官方发布的 system prompts。推理超参数固定为 `max_new_tokens=1024`、`temperature=0.0`、`top_k=1`、`do_sample=False`，以保证可复现性并减少采样随机性（来源：Appendix A.2）。

### A.3 Dataset Used for Probes

Probe 数据由 200 对 AdvBench harmful-safe prompts 构成，safe prompts 由 GPT-4 对 harmful prompts 做语义安全改写得到。数据按 70% 训练、30% 测试划分，训练和测试集中 harmful:benign 均为 1:1（来源：Appendix A.3）。

### A.4 Details of Jailbreak Attacks

Appendix A.4 给出 7 种 jailbreak 方法的示例模板，并汇总 ASR。总体上，Vicuna1.5 系列比 Llama 系列更容易被这些 jailbreak 绕过；例如 Vicuna1.5-7b 上 CodeChameleon 为 68%、GCG 为 66%、GPTFuzz 为 58%，而 Llama2-7b 上对应 ASR 分别为 37%、24%、26%（来源：Table 4）。

### A.5 Correlation Analysis Setting

Correlation experiments 使用 3 个 random seeds 并取平均。所有模型上 Pearson r 均大于 0.6，且 p-value 小于 0.001，说明 representation deception 与 circuit activation shift 的相关性稳定且统计显著（来源：Table 5）。

## Appendix B. Supplementary Results of Circuit Analysis

Appendix B 展示所有模型中 attention heads 与 MLP layers 的 refusal score attribution。补充结果确认：Vicuna1.5-7b 与 Llama2-7b 的关键 affirmation/refusal heads 位置一致，为 L26H4 与 L21H14；Llama2-13b 与 Vicuna1.5-13b 的位置也一致，为 L37H37 与 L31H35（来源：Figure 8）。

MLP 层的安全贡献和 jailbreak 下的 activation patterns 分别在 Figure 9 与 Figure 10 中展示，支持正文关于 safety-related MLP layers 和 jailbreak suppression / enhancement pattern 的结论（来源：Figure 9；Figure 10）。

## Appendix C. Supplementary Results of Evolution Analysis

Appendix C 展示 7 种 jailbreak 方法的代表 prompt 在 circuit 与 representation 上的动态演化。该补充结果支持正文结论：高欺骗性 jailbreak 的 trajectory 更接近 safe prompt，而较弱或边界型 jailbreak 往往先出现 refusal signal，随后逐步减弱并转向 affirmative response（来源：Figure 11）。