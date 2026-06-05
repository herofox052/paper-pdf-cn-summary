## 总体概括

这篇文章的大致领域是 LLM watermarking，目标是在大型语言模型生成文本中嵌入可验证的 multi-bit watermark，用于 source identification、content tracing 和 accountability。它要解决的问题是：现有 watermarking 方法通常只能分别优化 capacity、robustness 或 quality，难以同时实现大容量、强鲁棒性和高文本质量。

作者提出 Distortion-minimization Watermarking (DMW) framework，把 watermark embedding 视为 distortion minimization 问题：在给定 watermark length 下，为每个可修改句子计算 robustness cost、fluency cost 和 diversity cost，并通过 periodically optimized syndrome-trellis codes (PO-STCs) 找到总 distortion 最小的嵌入方案。核心机制包括 sentence-level semantic projection、三类 distortion cost，以及适合 sequential generation 的 PO-STC。

实验使用 LLaMA-2-7B 和 Falcon-7B，在 C4 与 OpenGen 上比较 Yoo et al.、Wang et al.、Qu et al. 及 Qu et al. without ECC。DMW 在 correctness、robustness、fluency、diversity 和 extraction efficiency 上整体优于 baseline。例如在 LLaMA-2-7B + C4 上，32-bit payload 时 DMW 的 match rate / bit accuracy 为 91.30 / 97.75，高于所有 baseline；在 OpenGen 上为 92.53 / 97.24（来源：Table 1）。在严重 paraphrasing attack 下，摘要称 DMW 的 match rate 最高比最佳 baseline 高 46.35%（来源：Abstract），正文 Figure 6 也显示其在 insertion、substitution、paraphrasing 三类攻击和多种 payload 下均全面领先。

## 1. Introduction

文章首先指出 LLM 生成文本越来越接近人类写作，带来 misinformation、plagiarism、copyright misuse、phishing emails 和 fraudulent academic papers 等风险，因此需要可靠的 watermarking。一个实用的 LLM watermarking 方法应同时满足 large capacity、strong robustness 和 high quality。

现有方法存在明显 trade-off：zero-bit watermarking 只能检测是否由模型生成，容量有限；multi-bit watermarking 能嵌入 user IDs 等信息，但常常在 robustness 或 quality 上受损。作者认为所谓 unbiased / distortion-free watermarking 在理论和实践上都难以真正成立，因此更务实的目标应是 distortion minimization。

DMW 的贡献是把 robustness 和 quality 都建模为修改文本的 distortion cost：语义稳定、低 cohesion、高 variability 的句子修改成本更低，更适合嵌入 watermark。方法通过 semantic projection 将句子语义映射为 bit string，并用 PO-STC 将整体优化转化为 periodic shortest-path problem，从而支持 sequential generation、可控容量和实时嵌入（来源：Figure 2）。

## 2. Related Work

### 2.1 Zero-bit Watermarking

Zero-bit watermarking 只判断文本是否由特定模型生成，不嵌入显式 message。作者将其分为三类：distribution-based methods 通过修改 token probability distribution 注入统计偏差；sampling-based methods 保持原分布但在采样阶段施加约束；learning-based methods 使用单独训练的 post-hoc detector 识别机器生成文本。它们通常可保持较高 robustness 和 quality，但 watermark capacity 天然受限。

### 2.2 Multi-bit Watermarking

Multi-bit watermarking 嵌入 bit strings，可支持 user attribution 和 content tracing。作者将现有方法分为 message enumeration-based methods 和 bit assignment-based methods。前者如 Wang et al. 需要在 extraction 时搜索 2^b 个 message，复杂度随 bit length 指数增长；后者如 Qu et al. 将 message segment 分配到 token，提取高效但可能受自然语言频率不均衡影响。作者认为这些方法仍未统一解决 capacity、robustness 和 quality 的平衡问题。

### 2.3 Distortion-minimization Steganography

Distortion-minimization steganography (DMS) 在图像等 host media 中通过 cost function 衡量修改代价，并用 syndrome-trellis codes (STCs) 最小化总 distortion。DMW 借鉴 DMS 思想，但 LLM 输出是 sequential generation，最终长度未知，不能直接使用需要预先知道所有内容和成本的标准 STC。因此作者提出动态计算 cost，并用 PO-STC 支持 streaming embedding。

## 3. Problem Formulation

作者先形式化传统 watermark embedding：给定 LLM `M`、secret key `K`、prompt `P` 和 message `m`，模型逐 token 生成 watermarked sequence，extraction function 从完整文本中恢复 message。传统 online 方法只看 local context，难以全局优化；post-hoc 修改方法能看完整文本，但不能充分利用所有 token，且可能损害质量。

DMW 采用 segment-wise embedding，把生成过程划分为长度为 `s` 的 token segments。每个 segment 内综合考虑所有 token / sentence 的特征，选择修改位置嵌入 watermark。作者定义 clean segment `Xi`、watermarked segment `Yi`，并用 distortion function `D(X,Y)` 对每次修改累加 cost `ρi,j`（来源：正文，Section 3）。

为了嵌入 binary watermark，作者定义 projection function `P: Xi -> {0,1}^v`，把文本片段映射为 bit sequence；再使用 binary linear code 和 parity-check matrix `H`，使 watermarked bit vector 满足 syndrome constraint。embedding 目标是在满足 `Hi Zi = mi` 的 coset 中找到 distortion 最小的 `Yi`，extraction 则通过 `H P(Y)` 恢复 message（来源：正文，Section 3）。

## 4. Methodology

### 4.1 Overview

DMW 包含 watermark embedding 和 watermark extraction 两阶段（来源：Figure 2）。Embedding 时，LLM 先根据 prompt 生成文本并切分为 sentences；每个 sentence 经过 semantic projection 得到 fixed-length bit string，多个句子的 bit string 拼接成 clean bit vector。同时系统为每个句子计算 distortion cost，形成 cost vector。

随后，PO-STC Encoder 使用 secret key 构造 parity-check matrix，将 clean bit vector、cost vector 和 message 转化为 watermarked bit vector。系统再让 LLM 生成 candidate sentences，并选择能投影回目标 watermarked bit string 的句子，最后拼接成 watermarked text。Extraction 时，系统对 watermarked text 做相同的 sentence splitting 和 semantic projection，再用 PO-STC Decoder 恢复 watermark message，并与注册信息比对完成 verification。

### 4.2 Semantic Projection

Semantic projection 的目标是把句子语义映射为稳定的 bit string，使 paraphrasing、word insertion、substitution 等 semantic-preserving attacks 不易改变 bit mapping。作者用 sentence encoder `f` 提取句子向量，再用 k-means 将 semantic space 划分为 `k` 个 clusters，每个 cluster 分配长度为 `ceil(log2 k)` 的 binary string。例如 `k=16` 时，每个句子映射为 4-bit string（来源：正文，Section 4.2）。

为增强鲁棒性，作者只使用距离 cluster centroid 较近、远离 cluster boundary 的句子：句子先按 cosine distance 分配到最近 centroid，再通过 margin threshold `γ` 过滤靠近边界的语义不稳定样本。与 k-SemStamp 类方法不同，DMW 不是把 clusters 分为 valid / blocked，而是直接给 cluster 分配 bit string，因此适合 multi-bit watermarking。

### 4.3 Distortion Cost

作者为每个 sentence 计算修改成本，用于判断该句是否适合承载 watermark。cost 分为 robustness cost、fluency cost 和 diversity cost，最终组合成 overall distortion cost。

#### 4.3.1 Robustness Cost

Robustness cost 衡量句子在 semantic-preserving attack 下保持 cluster assignment 不变的可能性。作者认为越靠近 cluster centroid 的句子语义越稳定，因此定义 `ρrob(Xi)` 为句子向量到其 cluster centroid 的 cosine distance；距离越小，修改成本越低（来源：正文，Section 4.3.1）。

作者用两个实验验证该设计。第一个实验随机选择一个 cluster，采样靠近 centroid 的 20 个句子和靠近 boundary 的 20 个句子，每个句子 paraphrase 3 次；结果显示靠近 centroid 的句子 paraphrase 后通常仍留在原 cluster，而 boundary 句子约有近一半会转移到其他 cluster（来源：Figure 3）。第二个实验对句子做 10 次 semantic modification，发现修改后的句子在新 clusters 中随机分布，说明优先修改 centroid-proximal sentences 不会引入明显 semantic-space bias（来源：Figure 4）。

#### 4.3.2 Quality Cost

Quality cost 包括 fluency cost 和 diversity cost。Fluency cost 关注句子与前文的 contextual dependency。作者用单独的 OPT-2.7B 计算 sliding window perplexity；若当前句子与上下文 cohesion 弱、perplexity 高，则修改它对整体 fluency 的损害较小，因此成本更低。默认 window size 为 `r=8`（来源：正文，Section 4.3.2；Section 5.1）。

Diversity cost 关注 generative flexibility。系统在给定上下文下生成 `L` 个 candidate sentences，对这些候选句做 semantic projection，并计算 bit-string distribution 的 entropy。entropy 越高表示可接受语义变化空间越大，修改更不容易压缩表达多样性，因此成本越低；若 entropy 为 0，则 cost 设为 infinity，避免修改 rigid sentence structures（来源：正文，Section 4.3.2）。

#### 4.3.3 Overall Distortion Cost

总体成本是三项成本的加权和：`ρi = λrob ρrob + λflu ρflu + λdiv ρdiv`。通过调整权重，DMW 可以偏向 robustness、fluency 或 diversity。实验默认权重为 robustness 2.5、fluency 1.5、diversity 1.0（来源：正文，Section 5.1）。

### 4.4 Periodically Optimized Syndrome-trellis Codes

PO-STC 是 DMW 的 coding component，用于在 streaming text 场景中近似实现全局 distortion minimization。标准 STC 在完整 bit vector 和 cost vector 已知时，通过 trellis graph 和 Viterbi algorithm 找到满足 syndrome constraint 的最低成本路径；但 LLM 文本是顺序生成，不能等待全部内容生成后再优化。

PO-STC 将 syndrome trellis 按 block / segment 周期性切分。每个 segment 内缓存 semantic projection bits 和对应 distortion costs，执行 Viterbi forward pass，找到该 segment 的 optimal sub-path，并立即映射回 watermarked text segment 输出（来源：Figure 5）。该方法只引入 one-segment delay，因此可近实时工作。

复杂度上，标准 STC 的 time 和 space complexity 均为 `O(2^h n)`；PO-STC 保持相同 time complexity，但只需保存单个 segment 的 states，将 space complexity 降到 `O(2^h v)`，其中 `v` 是 bit segment length（来源：正文，Section 4.4）。作者承认 segment-wise optimal 不一定等于 full global optimum，但 Appendix G 显示性能损失较小。

## 5. Experiments

### 5.1 Experimental Setup

实验使用 LLaMA-2-7B 和 Falcon-7B，默认 LLaMA-2-7B。数据集包括 C4 和 OpenGen；C4 含超过 156 billion tokens，OpenGen 从 WikiText-103 validation set 随机抽取 3,000 个 two-sentence text segments（来源：正文，Section 5.1）。Baselines 包括 Yoo et al.、Wang et al.、Qu et al.，以及 Qu et al. without ECC。

指标方面，correctness 和 robustness 使用 match rate 与 bit accuracy；quality 使用 perplexity、Sem-Ent 和 BERTScore。DMW 默认嵌入 8、16、24、32-bit messages，relative payload `α=0.5`，PO-STC sub-matrix height `h=6`，segment length `v=8`，semantic projection `k=16`，fluency window `r=8`。LLM generation 使用 temperature 0.9、top-p 0.8、repetition penalty 1.2；硬件为 2 个 Intel Xeon 8352S CPUs 和 4 个 NVIDIA L40 48GB GPUs（来源：正文，Section 5.1）。

### 5.2 Comparison with state-of-the-art methods

Correctness 上，DMW 在 LLaMA-2-7B 的 C4 和 OpenGen 上几乎所有 payload 下最佳。C4 上，DMW 在 8/16/24/32-bit 的 match rate 分别为 99.50、98.08、94.15、91.30，bit accuracy 分别为 99.93、99.87、98.37、97.75；OpenGen 上分别为 98.82、98.46、94.24、92.53 和 99.71、99.50、98.61、97.24（来源：Table 1）。这说明 payload 增加时所有方法都会下降，但 DMW 下降更慢。

Robustness 上，攻击包括 word insertion、synonym substitution 和 paraphrasing。insertion / substitution 随机修改 10% words；paraphrasing 使用 GPT-3.5-turbo 做 document-level rewrite，而不是 sentence-level rewrite，因此更破坏性（来源：正文，Section 5.2；Appendix B）。Figure 6 显示 DMW 在 LLaMA-2-7B + C4 上对三类攻击、四种 payload 均优于 baselines；8-bit paraphrasing attack 下，正文称 DMW match rate 比第二好方法高 30%（来源：Figure 6 与正文，Section 5.2）。

Fluency 上，16-bit payload 下 DMW 在 LLaMA 和 Falcon、C4 和 OpenGen 上都取得最低 median perplexity，部分情况下甚至略低于 human text，并且 interquartile range 更窄，说明 fluency 更稳定（来源：Figure 7）。Diversity 上，DMW 的 Sem-Ent 最接近 human text，在 C4 上甚至略高于 human text；其他 watermarking 方法 Sem-Ent 明显更低（来源：Figure 8）。

Efficiency 上，DMW embedding time 通常第二，仅慢于 Qu et al.，但 extraction time 明显最快。例如 C4 上 8/16/24/32-bit 的 DMW embedding / extraction time 为 13/0.028、44/0.08、77/0.15、124/0.23 秒；OpenGen 上为 11/0.025、45/0.10、78/0.15、118/0.28 秒（来源：Table 2）。作者解释 extraction 只需 semantic projection 和 sparse matrix multiplication，而其他方法需要多次 LLM 调用、message enumeration 或 ECC。

### 5.3 Parameter Analysis

Semantic projection 的 cluster number `k` 影响 quality 与 robustness。LLaMA + C4 + 24-bit 下，`k=4/8/16/32` 的 PPL 分别为 6.83/7.03/7.25/7.47，match rate 为 82.50/89.50/93.17/93.24，paraphrasing match rate 为 9.56/14.62/23.50/22.56（来源：Table 3）。作者因此选择 `k=16`，因为 match rate 基本接近饱和，而质量损失较小。

Fluency window size `r` 的影响主要体现在 perplexity。`r=4/6/8/10/12` 时 PPL 为 7.49/7.41/7.06/7.62/7.34，`r=8` 最低；correctness 和 robustness 与 `r` 没有清晰单调关系（来源：Table 4）。

Distortion cost ablation 显示每个 cost 对其目标指标最有效：只用 robustness cost 时 paraphrasing match rate 达 67.51；只用 fluency cost 时 PPL 最低，为 7.18；只用 diversity cost 时 Sem-Ent 最高，为 3.93。三者同时使用并调权后，match rate 达 100.0，paraphrasing match rate 为 73.50，PPL 为 7.30，Sem-Ent 为 3.89，实现总体平衡（来源：Table 5）。

## 6. Conclusion

作者总结 DMW 通过 distortion minimization 统一处理 LLM watermarking 中 capacity、robustness 和 quality 的冲突。方法先用 semantic projection 把句子映射成 bit sequence，再用 robustness / fluency / diversity costs 衡量修改适合度，最后用 PO-STC 实现 real-time optimization 和 flexible capacity control。实验表明 DMW 相比现有 multi-bit watermarking 方法在 correctness、attack robustness、text quality 和 extraction efficiency 上都有稳定优势（来源：正文，Section 6）。

## Ethical Considerations

作者认为 DMW 可增强 LLM auditing 和 accountability，帮助追踪生成内容并减少滥用。实验只使用 public datasets 和 locally executed models，没有使用 personal data、user accounts 或 production systems。潜在风险包括 provider 使用 secret-key-only verification 导致错误归因或滥用 verification key；downstream users 可能对 watermark 产生过度信任；end users 可能担心 watermark 编码 user prompts 或 usage patterns。作者建议 watermark signal 不应包含可识别用户属性，并应提供清晰 disclosure 和 accessible verification methods（来源：Ethical Considerations）。

## Open Science

作者声明研究 artifacts，包括 source code、datasets、training / fine-tuning scripts 和 evaluation instructions，公开在 Zenodo 和 GitHub repositories（来源：Open Science）。

## Appendix

### A. Notions

Appendix A 用 Table 6 汇总全文符号，包括 LLM、secret key、prompt、watermark message、token segment、clean / watermarked sequence、projection function、parity-check matrix、relative payload、cost functions 等，帮助理解方法公式（来源：Table 6）。

### B. Paraphrasing Attack Prompt

Appendix B 给出 paraphrasing attack prompt。作者采用文献推荐的 document-level rewriting prompt，让 GPT-3.5-turbo 在保持信息与长度大致一致的前提下重写全文，从而产生强 semantic-preserving attack（来源：Appendix B）。

### C. Correctness Evaluation using Falcon

Falcon-7B 上 DMW 也显著优于 baseline。C4 上 8/16/24/32-bit match rate 为 99.50/99.00/96.50/93.00，bit accuracy 为 99.57/99.81/98.76/97.97；OpenGen 上 match rate 为 99.00/98.50/95.00/92.50，bit accuracy 为 99.45/99.12/98.27/97.25（来源：Table 7）。

### D. Robustness Evaluation using Falcon

Appendix D 在 Falcon-7B + C4 上复现实验，Figure 8 / Table 8 显示 DMW 在 insertion、substitution 和 paraphrasing attacks 下、不同 payload 设置中仍全面超过 baselines，趋势与 LLaMA-2-7B 的 Figure 6 一致（来源：Table 8）。

### E. Details of the Clustering Module

Semantic clustering module 使用 WikiText-2，约 2 million sentences。作者 fine-tune SBERT encoder，预训练模型为 bert-base-uncased，使用 contrastive objective；positive pairs 来自同一句子的 stochastic augmentations，negative samples 来自 batch 内样本，训练 5 epochs，输出 768-dimensional feature vectors 后做 semantic clustering（来源：Appendix E）。

### F. Adaptive Attacks on Semantic Projection

作者讨论两种 adaptive attack：Attacker 1 知道 sentence-to-bit mapping 但不知道 margin，随机改写句子；Attacker 2 同时知道 mapping 和 margin，优先改写 boundary-region sentences。LLaMA-2-7B + C4 上，Vanilla attack 在 8/16/24/32-bit 的 match rate 为 76.19/37.14/19.68/14.73；Adaptive attack 1 为 46.34/29.89/23.11/18.43；Adaptive attack 2 为 29.57/26.56/12.10/8.87（来源：Table 9）。作者认为边界句子更脆弱，可通过强化 robustness cost 缓解。

### G. Coding Loss of PO-STC

Appendix G 比较 PO-STC 与 standard STC 的 coding loss。模拟设 clean bit vector 长度为 10^4，relative payload 为 0.1、0.2、0.4，cost distribution 包括 constant、uniform 和 normal。Figure 9 显示 segment ratio 越大，distortion increment 越快趋近 0；即使在最小 segment ratio 且 `α=0.4` 时，总 distortion 增量最多约 4%，说明 segmentation 带来的性能损失有限（来源：Figure 9）。

### H. PO-STC Parameter Analysis

Appendix H 分析 PO-STC 的 segment length `v`、relative payload `α` 和 sub-matrix height `h`。在 C4 + 24-bit 下，`v=12` 时 PPL 最低为 5.22，paraphrasing match rate 最高为 33.65；`v=8` 和 `v=10` 的 match rate 达 100（来源：Table 10）。`α=0.125/0.25/0.5` 时，match rate 从 71.00 提升到 98.79，paraphrasing match rate 从 14.50 提升到 31.00，但 PPL 从 7.15 增至 7.52，体现 watermark strength 与 text quality 的 trade-off（来源：Table 11）。`h=12` 时 paraphrasing match rate 最高，为 31.50，match rate 为 98.89，PPL 为 6.63，说明 moderate sub-matrix height 更适合平衡性能与复杂度（来源：Table 12）。