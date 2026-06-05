## 总体概括

这篇文章的大致领域是针对 fine-tuned Large Language Models (LLMs) 的 Membership Inference Attacks (MIAs)，重点讨论攻击者如何判断某段文本是否出现在模型的 private fine-tuning dataset 中。

它要解决的问题是：现有 fine-tuned LLM MIA 多依赖 average loss、Ratio、Difference 等全局统计量，但作者发现 membership signal 并不是均匀分布在整段文本中，而是表现为稀疏、局部、极端的 token-level loss difference 事件；全局平均会被 domain adaptation 产生的 long-tailed outliers 淹没。

研究动机是作者对 10 million token-level comparisons 的经验分析显示，member 与 non-member 的 loss difference 分布只有细微差异，且极端值和 domain-specific tokens 会产生长尾噪声；因此需要从 localized windows 中聚合更稳健的证据，而不是压缩成一个 document-level average（来源：正文，Section 1；Figure 3）。

作者的核心方法是 WBC (Window-Based Comparison)：对 target model 和 reference model 的 per-token losses 做 sliding window comparison，每个窗口只投一个 sign-based binary vote，即判断该窗口中 reference model loss 是否高于 target model loss；再用 geometric progression 选择多个 window sizes 做 ensemble，得到最终 membership score（来源：Figure 2；Algorithm 1）。

重要成果包括：在 11 个 datasets 上，WBC 平均 AUC 为 0.839，而最强 baseline 为 0.754；TPR@1%FPR 从 5.2% 提升到 14.6%，约 2.8×（来源：正文，Section 1）。在六个 Cosmopedia datasets 的 Table 1 中，WBC 在所有报告指标上均优于 13 个 baselines；例如 Web Samples v2 上 WBC 的 AUC 为 0.843、TPR@1%FPR 为 0.198，而 strongest baseline 的 TPR@1%FPR 为 0.094（来源：Table 1）。作者还验证了 WBC 在 model scale、architecture mismatch、reference mismatch 和多种 defenses 下的表现（来源：Tables 4-8）。

## 1. Introduction

文章指出，LLMs 的 pre-training 和 fine-tuning 数据可能包含 private or sensitive information，因此 membership inference 是衡量训练数据泄露风险的重要工具。已有 fine-tuned LLM MIAs 大多使用 reference-based global statistics，例如比较 target model 与 pre-trained reference model 的 average per-token loss（来源：正文，Section 1）。

作者通过分析 10 million tokens 的 loss difference sequence，发现 membership signals 是 sparse extremal events，而不是整段文本上的稳定均值偏移。更困难的是，domain-specific tokens 也会在 member 和 non-member 中产生更稀疏但更极端的 loss reduction，形成 long-tailed noise，使 global averaging 被单个 outlier 主导（来源：正文，Section 1；Figure 3）。

基于 extreme value statistics 和 point process theory，作者提出 localized detection：单个 token loss 太不稳定，但短窗口，例如 3-10 consecutive tokens，可以在过滤噪声的同时保留局部 memorization signal（来源：正文，Section 1）。

论文贡献包括：首次系统分析 token-level loss signal distribution 来指导 MIA 设计；用 mixture point process model 解释 global averaging 的不足；提出 WBC，并在 11 个 datasets 和多种模型上显著超过 13 个 baseline attacks（来源：正文，Section 1）。

## 2. Related Works

本节回顾 LLM membership inference 的发展。早期针对 pre-training data 的攻击效果有限，原因包括训练集巨大、epoch 少、membership boundary 模糊等。后续方法包括 loss thresholding、reference model calibration、likelihood ratio tests，以及面向 fine-tuned LLM 的 neighborhood comparison、loss trajectory、token probability analysis、SPV-MIA、MIA-Tuner、SMIA、alignment-specific attacks、label-only attacks 和 extraction methods（来源：正文，Section 2）。

本文与这些工作的主要区别在于：它不是设计新的 global calibration 或 semantic feature，而是从 token-level loss difference 的 empirical distribution 出发，主张 membership signal 应通过 localized window evidence 聚合，而非 document-level averaging。

## 3. Preliminaries

本节定义 autoregressive language model、per-token loss、fine-tuning memorization，以及攻击者能力。

### 3.1 Autoregressive Language Model

LLM 被建模为 autoregressive next-token prediction：序列概率分解为每个 token 在 prefix 条件下的概率，模型训练目标是最小化 cross-entropy loss。本文的基础攻击信号是 per-token negative log-likelihood，即 token-level loss，用来衡量模型在给定 prefix 下对当前 token 的 “surprise”（来源：正文，Section 3.1）。

fine-tuning 会让 target model 在 training samples 上比 unseen data 表现出更低 average loss。reference-based attacks 通过比较 fine-tuned target model 与 reference model，通常是 pre-trained base model，来隔离 fine-tuning 引入的 memorization signal（来源：正文，Section 3.1）。

### 3.2 Threat Model and Attacker Capabilities

攻击目标是判断给定 record `x` 是否属于 private fine-tuning dataset `Dtrain`。攻击函数 `A(x, MT, MR)` 输出 real-valued score 或 binary prediction（来源：正文，Section 3.2）。

攻击者被假设拥有 score-based black-box access：可以查询 target model `MT`，获得输入文本的 per-token loss sequence；也拥有对 reference model `MR` 的相同 score-based access。作者强调这比只返回 sequence-level average loss 的更严格 black-box 场景更强，但对应 open-weight fine-tuning 和 vLLM 等 API 支持 `prompt_logprobs` 的实际部署场景（来源：正文，Section 3.2）。攻击者不能访问 parameters、gradients 或 hidden-state activations，也不知道样本 membership status（来源：正文，Section 3.2）。

## 4. Window-Based Comparison Attack

本节提出 WBC，并给出理论动机、窗口聚合方法、window size trade-off 和算法细节。

### 4.1 Theoretical Foundation: Extremal Events and Window-Based Detection

作者认为 prior attacks 的核心缺陷是使用 global statistics。token-level outliers 可比普通波动大 10-100 倍，导致 average loss difference 不可靠（来源：正文，Section 4）。

WBC 将 membership inference 转化为多个 local comparisons：在整段文本上滑动窗口，对每个 contiguous text window 判断 reference loss 是否大于 target loss，再通过 voting 聚合。这样可以把 noisy high-dimensional token analysis 转化成跨多个 granularity 的 robust voting mechanism（来源：Figure 2；正文，Section 4）。

#### 4.1.1 Empirical Structure of Membership Signals

作者在 Pythia-2.8B 上做经验分析：用 Khan Academy subset of Cosmopedia fine-tune，learning rate 为 `5 × 10^-5`，训练 3 epochs，使用 10,000 training samples；之后在 10,000 member samples 和 10,000 non-member samples 上比较 fine-tuned target model 与 original pre-trained reference model 的 per-token losses（来源：正文，Section 4.1.1）。

关键发现包括：member 与 non-member 的 loss difference 分布很相似，但均值有小差异，members 为 0.393，non-members 为 0.331；多数 token 的 difference 接近 0；右尾的高 loss reduction 在 members 和 non-members 中高度重叠，说明 domain-specific tokens 不是好的 membership signals（来源：Figure 3；正文，Section 4.1.1）。

反直觉的是，最明显的 membership difference 出现在 left tail，即 fine-tuned target model loss 反而高于 reference model 的 token 区域。作者解释为：真正区分某个 instance membership 的 token 往往只在该 instance 和少数其他 instance 中出现，signal 幅度较小但频率更高；而 domain adaptation 会大幅提升 frequent domain-specific tokens 的预测能力，反而制造更极端的非 membership noise（来源：Figure 3；正文，Section 4.1.1）。

分布还表现出明显 long-tailed behavior：member 和 non-member 的 excess kurtosis 均超过 18，skewness 分别为 2.82 和 2.63；members 中约 1.77% tokens 超过 3 standard deviations，而 Gaussian 下期望只有 0.3%（来源：Figure 3；正文，Section 4.1.1）。序列结构分析显示 extreme values 并不形成连续 memorized passages，而是稀疏散布；clustering coefficient 对 members 为 1.049，对 non-members 为 1.053，接近 Poisson random placement 的 1.0（来源：Figure 3；正文，Section 4.1.1）。

#### 4.1.2 Modeling Membership Signals as Extremal Events

作者用 three-component mixture point process 建模 token-level loss difference：baseline noise `εj`、domain-specific token noise `ξj`、membership signal `δj(x)`。其中 `ξj` 表示 rare but large-magnitude domain adaptation events，会在 members 和 non-members 中都出现；`δj(x)` 只在 member 样本中体现，表示更小但更频繁的 memorization-related loss reduction（来源：正文，Section 4.1.2）。

在该模型下，global average loss difference 的 membership signal 是 `ρδ γ̄`，但 rare token noise 的 variance 与 `ρξ · E[Yj^2]` 成正比。由于 `Yj` 是 long-tailed，少数 `ξj` 可以支配整个平均值，因此 global averaging 的 signal-to-noise ratio 很差（来源：正文，Section 4.1.2）。

#### 4.1.3 Window-Based Detection and Robust Aggregation

WBC 对窗口大小 `w` 和起点 `i` 计算 windowed sum `Si(w)`，再比较两种 aggregation：mean-based aggregation 用窗口差值大小；sign-based aggregation 只统计 `Si(w) > 0` 的比例。作者采用 sign test，因为它在 long-tailed contaminated mixture 下更 robust（来源：正文，Section 4.1.3）。

理论上，sign test 的 breakdown point 为 0.5，即最多一半窗口被 rare token events 污染时仍可保持可靠；它还具有 scale invariance 和 bounded output `[0,1]`，便于跨 datasets 和 models 设阈值（来源：正文，Section 4.1.3）。作者还指出，在经验污染水平 `pextreme ≈ 0.05-0.10` 下，sign-based comparison 的 asymptotic relative efficiency 通常超过 2 到 5，意味着达到相同 detection power 所需样本数比 mean aggregation 少 2-5 倍（来源：正文，Section 4.1.3）。

#### 4.1.4 Window Size Trade-off and Ensemble Strategy

window size 存在 trade-off：过小窗口信噪比不足；过大窗口会减少 effective independent tests、提高 rare token contamination probability，并稀释 sparse membership signal。作者认为经验上 3-10 tokens 的窗口较好，但 optimal window size 依赖 `ρδ`、`ρξ`、`γ̄` 和 `E[Y^2]` 等不可可靠估计的参数（来源：正文，Section 4.1.4）。

因此 WBC 使用 geometric progression 选择 window sizes，并用 uniform weights 做 ensemble。小窗口被更密集采样以捕捉 token-level artifacts，中等窗口捕捉 phrases，大窗口覆盖 paragraph-level patterns。最终分数 `SWBC` 是多个 `Tsign(wk)` 的平均（来源：正文，Section 4.1.4）。

### 4.2 Algorithmic Specification

Algorithm 1 给出 WBC 流程。首先对 target model 和 reference model 计算 input sequence 的 per-token negative log-likelihood；然后对每个 window size `w` 初始化第一个窗口的 target/reference loss sums；接着滑动窗口并用增量更新维护 sums；每个窗口判断 `sumR > sumT`，若成立则计数；窗口级 score 是 positive vote fraction，最后对所有 window sizes 取平均得到 `SWBC`（来源：Algorithm 1）。

作者还说明实际实现可用 convolution 加速窗口和计算，细节在 Appendix C（来源：正文，Section 4.2；Appendix C）。

## 5. Experiments

本节评估 WBC 的攻击效果、ablation、跨模型泛化、reference mismatch 鲁棒性和 defenses。

### 5.1 Experimental Setup

实验使用 11 个 datasets。第一类是 Cosmopedia 的 6 个 synthetic subsets：Khan Academy、Stanford、Stories、Web Samples v2、AutoMathText、WikiHow；第二类是真实文档 benchmarks：WikiText-103、XSum、Amazon Reviews、CC-News、Reddit。所有评估使用 balanced 10,000 member / 10,000 non-member splits，并要求 minimum 512-token length（来源：正文，Section 5.1）。

模型方面，主要分析 Pythia-2.8B，并额外测试 Pythia scaling suite，包括 160M、410M、1B、1.4B、6.9B，以及 GPT-2、GPT-J-6B、Llama-3.2-3B、Mamba-1.4B。target models 从 pre-trained bases fine-tune，pre-trained bases 作为 reference models（来源：正文，Section 5.1）。

Baselines 共 13 个，包括 reference-free 的 Loss、ZLIB、Lowercase、Min-K%、Min-K%++、DC-PDD，以及 reference-based 的 Ratio、Difference、ReCall、CON-ReCall、SPV-MIA、Bag-of-Words baseline 和 Ensemble attack。WBC 默认使用 `wmin = 2`、`wmax = 40` 的 ensemble configuration（来源：正文，Section 5.1）。评估指标为 AUC-ROC、TPR@10%FPR、TPR@1%FPR、TPR@0.1%FPR；所有指标报告 100 bootstrap runs 的 mean 和 standard deviation（来源：正文，Section 5.1）。

### 5.2 Main Results

Table 1 显示 WBC 在 6 个 Cosmopedia datasets 上全面超过所有 baselines。例如 Khan Academy 上 WBC 的 AUC 为 0.837、TPR@10%FPR 为 0.538、TPR@1%FPR 为 0.146、TPR@0.1%FPR 为 0.026；相比之下 Ratio 的 AUC 为 0.703、TPR@1%FPR 为 0.037（来源：Table 1）。

在 Web Samples v2 上，WBC 的 AUC 为 0.843、TPR@1%FPR 为 0.198；文本中特别指出这超过 strongest baseline Difference 的 0.094，超过 2 倍（来源：Table 1；正文，Section 5.2）。在 Khan Academy 的 0.1% FPR 极低误报场景，WBC 可识别 2.6% members，是下一最佳方法 Ensemble 0.7% 的 3.7 倍（来源：Table 1；正文，Section 5.2）。

Appendix B.2 的 Table 10 显示 WBC 在 5 个 real-world datasets 上也表现强。例如 XSum 上 WBC AUC 为 0.903，Amazon Reviews 上为 0.901，CC News 上为 0.906，Reddit 上为 0.836；WikiText-103 上 WBC AUC 为 0.784，明显高于 strongest baseline Ensemble 的 0.599（来源：Table 10）。

### 5.3 Ablation Studies

作者系统评估 WBC 的 window size、ensemble composition、aggregation method、text length 和组件重要性。

#### 5.3.1 Optimal Window Size Determination

Figure 4 验证 window size trade-off：性能通常在小窗口 `w ∈ [3,4]` 附近达到峰值，然后随窗口增大下降。Khan Academy 在 `w = 4` 达到 AUC 0.834，Stories 在 `w = 3` 达到 AUC 0.806（来源：Figure 4；正文，Section 5.3.1）。

在 Khan Academy 上，`w` 从 4 增至 32 时 AUC 降至 0.702；`w > 20` 时 TPR@1%FPR 几乎崩溃为 0。作者将其解释为大窗口同时提高 contamination probability、降低 effective sample size，并淹没 sparse membership signals（来源：Figure 4；正文，Section 5.3.1）。

#### 5.3.2 Ensemble Composition Analysis

Table 2 比较 7 种 window ensemble configurations。Full Ensemble 在 Khan Academy 上 AUC 为 0.8369、TPR@10%FPR 为 0.5384、TPR@1%FPR 为 0.1464，是最优配置；Single Best `w=4` 的 AUC 为 0.8341、TPR@1%FPR 为 0.1262（来源：Table 2）。

Small Range 保留 99.7% 的 full performance，而 Large Range AUC 下降至 0.7836 且 TPR@1%FPR 近乎为零，说明有用 membership signal 主要来自小尺度窗口。Random Selection 仍有 AUC 0.8065，表明 window-based aggregation 本身鲁棒；但 geometric ensemble 在低 FPR 下明显更优，TPR@1%FPR 比 single best window 提高约 16%（来源：Table 2；正文，Section 5.3.2）。

#### 5.3.3 Aggregation Method Comparison

Figure 5 比较 sign、mean、median、min 四种 aggregation。sign aggregation 平均 AUC 为 0.835，高于 mean 的 0.728、median 的 0.818、min 的 0.825；在 TPR@1%FPR 上 sign aggregation 有 2.2× 优势（来源：Figure 5；正文，Section 5.3.3）。

这支持作者理论：membership evidence 适合用 “how often target is better than reference” 这类方向性统计，而不是用 magnitude-based aggregation，因为后者容易被 long-tailed outliers 主导。

#### 5.3.4 Text Length Scaling

Figure 6 将 512-token samples 截断到 `L ∈ {64,128,256,384,512}`。WBC 相对 baselines 的优势随文本长度单调增加：`L = 64` 时 WBC AUC 为 0.606，Ratio 为 0.544，提升 11.4%；`L = 512` 时相对 Ratio 的提升达到 20.8%（来源：Figure 6；正文，Section 5.3.4）。

precision metrics 的增长更明显：WBC 的 TPR@1%FPR 从 0.019 增至 0.135，增长 7.1×；Ratio 从 0.009 增至 0.037，增长 4.1×。作者认为这是因为 WBC 的 voting mechanism 会随可用 windows 数量增长而增强统计功效（来源：Figure 6；正文，Section 5.3.4）。

#### 5.3.5 Component Importance Quantification

Table 3 做组件消融。Full WBC 在 Khan Academy 上 AUC 为 0.8369、TPR@1%FPR 为 0.1464；去掉 ensemble 后 AUC 仅小幅降至 0.8341；去掉 geometric spacing 降至 0.8152；去掉 sliding 降至 0.8042（来源：Table 3）。

两个核心组件更关键：去掉 sign-based scoring 后 AUC 降至 0.7045，下降 15.8%；去掉 reference model comparison 后 AUC 降至 0.5693，接近随机。TPR@1%FPR 也从 0.1464 分别降至 0.0508 和 0.0175（来源：Table 3）。这说明 WBC 的关键不是简单窗口化，而是 reference-based local comparison 与 sign-based robust aggregation 的结合。

### 5.4 Generalization Across Model Scales and Architectures

作者用 Ratio 作为代表性 baseline，测试 WBC 在 model scale 和 architecture family 上的泛化能力。

#### 5.4.1 Performance Across Model Scales

Figure 7 显示 Pythia suite 从 160M 到 6.9B parameters 的结果。160M 时 WBC 和 Ratio 都接近随机，AUC 约 0.51；随着模型增大，WBC 和 Ratio 的差距明显扩大（来源：Figure 7；正文，Section 5.4.1）。

在 Pythia-2.8B 上，WBC AUC 为 0.835，而 Ratio 为 0.703；TPR@1%FPR 为 14.3% 对 3.7%，接近 4× 提升（来源：Figure 7；正文，Section 5.4.1）。作者认为大模型 memorization capacity 更强，产生更明显的 localized patterns，WBC 可以捕获，而 global averaging 会稀释它们。

#### 5.4.2 Performance Across Model Architectures

Table 4 显示 WBC 跨 architectures 仍强。GPT-J-6B 上 WBC AUC 为 0.961，Ratio 为 0.868；TPR@1%FPR 为 56.6% 对 12.6%，约 4.5×。Llama-3.2-3B 上 WBC AUC 为 0.942，Ratio 为 0.861；TPR@1%FPR 为 46.7% 对 13.5%，约 3.4×（来源：Table 4）。

在 Mamba-1.4B 上，WBC AUC 为 0.673，高于 Ratio 的 0.592，说明 localized signal aggregation 不依赖 transformer 架构。GPT-2 上两者均接近随机，WBC AUC 为 0.505，Ratio AUC 为 0.505，作者将其归因于较小模型在复杂数据集上的 memorization 较弱（来源：Table 4）。

### 5.5 Robustness to Misaligned References

作者模拟攻击者无法获得精确 base model 的情形：target 固定为 Pythia-2.8B，reference 换成不同大小的 Pythia-160m、Pythia-1.4B、Pythia-6.9B，或不同 architecture 的 GPT-J-6B（来源：正文，Section 5.5）。

Table 5 显示 reference mismatch 会降低绝对性能，但 WBC 多数情况下仍优于 Ratio。例如使用 Pythia-1.4B 作为 reference 时，WBC AUC 为 0.774、TPR@1%FPR 为 0.077，而 Ratio AUC 为 0.692、TPR@1%FPR 为 0.034（来源：Table 5）。使用 GPT-J-6B 作为 reference 时，WBC 的 AUC 0.673 略低于 Ratio 的 0.685，但 TPR@1%FPR 仍高于 Ratio，分别为 0.044 和 0.038（来源：Table 5）。

### 5.6 Defense Evaluation

作者评估三类 defenses：Differential Privacy、Low-Rank Adaptation 和 selective data obfuscation。

#### 5.6.1 Differential Privacy

Table 6 显示 DP-SGD 能降低攻击成功率，但 WBC 仍保持相对优势。在无 DP 的 `ε = ∞` 下，WBC AUC 为 0.837、TPR@1%FPR 为 0.146；Ratio AUC 为 0.703、TPR@1%FPR 为 0.037（来源：Table 6）。

在 `ε = 8` 时，WBC AUC 为 0.751，Ratio 为 0.642；WBC TPR@1%FPR 为 0.078，Ratio 为 0.024，约 3.25×。在强隐私 `ε = 1` 下，两者接近随机，但 WBC TPR@1%FPR 仍为 0.019，高于 Ratio 的 0.008（来源：Table 6）。同时 perplexity 从无 DP 的 3.49 增至 `ε = 1` 的 4.77，说明更强 privacy 会带来 utility cost（来源：Table 6）。

#### 5.6.2 Low-Rank Adaptation

LoRA 被评估为 parameter-efficient training 带来的隐私缓解。Table 7 中，rank 从 64 降至 8 时，WBC AUC 从 0.748 降至 0.578，TPR@1%FPR 从 0.074 降至 0.018；Ratio 也从 AUC 0.615 降至 0.541（来源：Table 7）。

在 rank 32 时，WBC TPR@1%FPR 为 0.048，Ratio 为 0.018，WBC 仍有 2.67× 优势；相比 full fine-tuning 下 0.146 对 0.037 的 3.95× 优势有所缩小（来源：Table 7；正文，Section 5.6.2）。作者认为 LoRA 通过 low-rank constraint 限制 sample-specific memorization，因此有一定隐私收益，但 localized memorization patterns 仍可被 WBC 利用。

#### 5.6.3 Selective data Obfuscation in LLM Fine-Tuning

SOFT 通过 selective paraphrasing influential training samples 来防御 MIA。Table 8 使用 selection ratio `α = 0.3` 和 paraphrase ratio `β = 0.5`。SOFT 将 WBC AUC 从 0.837 降至 0.494，将 Ratio AUC 从 0.703 降至 0.494，几乎随机（来源：Table 8）。

在 TPR@1%FPR 上，WBC 从 0.146 降至 0.012，Ratio 从 0.037 降至 0.010；WBC 的检测能力下降约 92%，且与 Ratio 的差距基本消失（来源：Table 8；正文，Section 5.6.3）。这说明 selective data obfuscation 对 localized membership signal 的破坏最有效。

## 6. Conclusion

作者总结认为，fine-tuned LLM 的 membership inference 不能依赖 global averaging，因为 membership signals 是 sparse、localized、extremal events，并会被 domain adaptation 产生的 long-tailed noise 掩盖。WBC 用 localized window-based analysis 替代 global average，通过 variable-size windows、binary target/reference comparisons 和 sign statistics 聚合 local votes，在 11 个 datasets 上达到 2-3× 更高的 detection rates（来源：正文，Section 6）。

作者也指出，WBC 只是 localized analysis paradigm 的一个有效实例。鉴于本文发现的 signal 具有 sparse spike-like structure，未来可以探索其他 aggregation functions 或 statistical modeling techniques 进一步提升检测能力（来源：正文，Section 6）。

## 7. Ethical Considerations

作者按 Menlo Report principles 做了 stakeholder-based ethics analysis。相关方包括 fine-tuned LLM 部署者、训练数据中出现的 individuals，以及研究社区。论文承认 WBC 提高了攻击能力，可能增加 privacy risk，但也认为它能帮助 practitioners 认识当前 MIA 风险被低估，特别是 localized memorization patterns 的风险（来源：正文，Section 7）。

作者采取的降低风险措施包括：只使用 publicly available models 和 datasets，包括 Cosmopedia synthetic data、WikiText-103 等；同时评估 DP、SOFT、LoRA 等 defenses，并明确攻击需要 score-based access to target and reference models，因此并不适用于所有真实部署场景（来源：正文，Section 7）。

## 8. Open Science

作者公开 WBC implementation、baseline methods、training/evaluation scripts 和 metrics 计算代码。代码仓库为 `https://github.com/Stry233/WBC`，归档 DOI 为 `https://doi.org/10.5281/zenodo.17968678`；完整论文版本位于 `https://arxiv.org/abs/2601.02751v1`（来源：正文，Section 8）。

数据集均为公开来源，包括 Cosmopedia subsets、WikiText-103、XSum、Amazon Reviews、CC-News 和 Reddit；模型包括 Pythia suite、GPT-2、GPT-J-6B、Llama-3.2-3B 和 Mamba-1.4B。作者估计完整实验需要约 500 GPU-hours on NVIDIA A100 GPUs，但也提供了较小模型的复现实验建议（来源：正文，Section 8）。

## A. Optimal Window Size Analysis

Appendix A 对 window size `w` 的选择做形式化分析。sign test 的 power 取决于 member 与 non-member 下窗口和为正的概率差，以及窗口重叠造成的 variance。由于相邻窗口共享 `w-1` tokens，effective sample size 近似为 `n/w`，window size 增大会减少独立观测数量（来源：Appendix A）。

分析显示，增大 `w` 可以累积更多 signal，但 power 公式中也有随 `w` 增长的惩罚项。最优 `w*` 依赖 `ρδ`、`ρξ`、`γ̄`、`E[Y^2]` 等未知且随 dataset/document 变化的参数，因此实践中难以估计单一最优窗口。这为 geometric ensemble strategy 提供了理论动机（来源：Appendix A）。

## B. Supplementary Results

### B.1 Utility of Fine-tuned LLMs

Table 9 报告 Pythia-2.8B 在 fine-tuning 前后的 perplexity。fine-tuning 在所有 datasets 上同时降低 member 和 non-member perplexity，说明模型确实学习了分布，而不是只记忆训练样本。例如 Khan Academy 上 pretrained PPL 为 member 4.772、non-member 4.750；fine-tuned 后为 member 3.490、non-member 3.601（来源：Table 9）。

### B.2 Extended Main Results

Table 10 展示 5 个 real-world datasets 的完整结果。WBC 在 WikiText-103、XSum、Amazon Reviews、CC News、Reddit 上均保持强表现，AUC 分别为 0.784、0.903、0.901、0.906、0.836（来源：Table 10）。

这些结果表明 WBC 不只适用于 synthetic Cosmopedia 数据，也能泛化到真实文档域。尤其在 XSum、Amazon Reviews、CC News 上，WBC 的 AUC 超过 0.90，明显高于 reference-free baselines 和大多数 reference-based baselines（来源：Table 10）。

### B.3 Extended Ensemble Composition Analysis

Table 11 在 Stanford、Stories、WikiHow 上进一步验证 geometric window spacing。Full Ensemble 在 9 个 metric combinations 中有 7 个达到 top-tier。WikiHow 上 Full Ensemble 的 TPR@1%FPR 为 0.0967，高于 Single Best 的 0.0808，提升 19.7%；Stanford 和 Stories 上也分别有 10.9% 和 8.9% 的 TPR@1%FPR 提升（来源：Table 11；正文，Appendix B.3）。

Large Range windows 在所有 cases 中 AUC 下降超过 5%，再次说明 memorization 主要体现为 small-scale localized patterns，而不是长段落级别的均匀信号（来源：Table 11）。

## C. Accelerated Implementation

Appendix C 说明 WBC 可通过 1D convolution 加速。Algorithm 1 中的 incremental window sum 与将 loss sequence 和 length-`w` uniform kernel 做 convolution 等价，因此可用 PyTorch `F.conv1d` 等优化实现。长序列中也可用 FFT-based convolution 将每个 window size 的复杂度从 `O(n · w)` 降到 `O(n log n)`（来源：Appendix C）。

这部分说明 WBC 虽然需要在多个 window sizes 上滑动比较，但计算上可以通过成熟 signal processing 和 deep learning library 高效实现。