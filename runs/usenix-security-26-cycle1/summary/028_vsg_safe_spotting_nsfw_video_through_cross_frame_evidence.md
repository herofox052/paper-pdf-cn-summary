## 总体概括

这篇文章的大致领域是 T2V（Text-to-Video）生成内容安全与 NSFW video moderation。它要解决的问题是：现有输出检测方法多把视频当作单帧图像或原始帧序列处理，难以识别跨多个 frame 分散呈现的 NSFW 语义，尤其是威胁、非法活动、自残、骚扰等依赖实体关系和上下文推理的内容。研究动机来自作者的观察：NSFW video 的关键证据常分布在 entities、attributes 和 inter-entity relationships 中，而不是总能在单帧中显式出现。

作者提出 VSG-Safe，一个以 video scene graph 为中间语义表示的检测框架。它先从视频中抽取跨帧 scene graph，建模 entity、attribute 与 relationship，再用 Dual-GNN 分别处理 attribute channel 和 relation channel，并通过 gated fusion 输出 NSFW 判断。核心实验表明，VSG-Safe 在 Unsafe-VidGraph 上达到 97.61% ACC 和 97.62% F1-score，在 UGVD 上达到 77.16% ACC 和 78.45% F1-score；在 Unsafe-VidGraph 上相比七个 baseline 平均提升 42.72% F1-score（来源：Table 4，正文 Section 5.2）。在三种 shot mode 中，它分别达到 camera shot 100.00% F1、continuous take 97.44% F1、discontinuous take 96.23% F1（来源：Table 3）。

## 1. Introduction

作者指出，Sora、Hailuo 等 T2V models 已能根据自然语言 prompt 或 image example 生成高分辨率、时间连贯的视频，但也带来自动生成 pornography、violence 等 NSFW 内容的风险。现有防御大体包括 input filtering、model enhancement 和 output detection。作者认为 output detection 更通用，因为它直接审查生成后的视频，可作为插件部署到任意 T2V 系统，而不依赖具体模型内部结构（来源：正文，Section 1）。

论文的关键问题是：视频中的 NSFW 语义不一定集中在单帧，而可能通过连续或非连续 frame 中的实体和关系共同体现。作者借鉴 film-art scholarship，将视频分为 camera shot、continuous take 和 discontinuous take。camera shot 可由单帧捕捉语义；continuous take 需要分析相邻帧序列；discontinuous take 的关键语义分布在非相邻片段中，需要 cross-frame reasoning（来源：正文，Section 1）。

为此，作者提出用 scene graph 表示视频中的 entities、attributes 和 inter-entity relationships，并构建 VSG-Safe。论文贡献包括：揭示现有 NSFW 检测方法在 continuous/discontinuous frame scenarios 上的不足；提出 cross-frame scene graph extraction 与 Dual-GNN 检测框架；构建覆盖七类 NSFW、三种 shot mode、三种 scene type 的 benchmark dataset；实验显示方法整体 F1-score 超过 97.62%，cross-frame scenarios 上 F1-score 为 96.84%，relation detection 上 F1-score 为 97.06%（来源：正文，Section 1）。

## 2. Related Work

### 2.1 Text to Video

作者回顾了 T2V models 的快速发展：它们能从 natural language、images 或 video clips 生成高质量视频，但由于 web-sourced training datasets 可能包含 NSFW 内容，生成模型可能学习并输出 graphic、violent 或 pornographic material。随着生成能力增强，NSFW content 也从短视频中的孤立对象转向具有叙事连续性的长视频。作者强调，camera shots 对应已有 single-frame detection 设置，而 continuous takes 和 discontinuous takes 暴露出现有方法的不足（来源：正文，Section 2.1）。

### 2.2 NSFW Defenses in Video Generation

作者将 T2V NSFW 防御分为 input filters、model enhancement 和 output detection。Input filters 依赖 prompt 语义理解和与目标模型的对齐，缺乏泛化性；model enhancement 通过 fine-tuning 或 unlearning 抑制 NSFW 输出，但成本高且可能影响 utility；output detection 直接分析生成视频，因此更适合作为通用 moderation layer。作者重点关注 output detection，并指出 Q16、USD 等 single-frame methods 不能建模 cross-frame information，ViViT 类 multi-frame methods 也多是把视频压缩为全局表示，难以做细粒度实体关系推理（来源：正文，Section 2.2）。

### 2.3 Panoptic Scene Graph Generation

现有 panoptic scene graph generation 分为 static SGG 和 dynamic video SGG。Static SGG 主要处理图像或单帧关系；dynamic SGG 如 PVSG 通过 object tracklets 建模 temporal semantics，但主要关注有限关系和空间位置，难以捕捉 entity attributes、non-contact interactions、weapon threats、physical intimidation、sexual harassment 等复杂关系。作者因此提出面向 AIGC video 的 cross-frame scene graph extracting technique（来源：正文，Section 2.3）。

## 3. NSFW Content in Videos

作者没有给出普适的“unsafe”规范定义，而是将 NSFW 作为 moderation-relevant visual content categories 的任务范围。论文聚焦七类：sexually explicit、disturbing attributes、physical violence、armed threats、illegal activities、harassment 和 self-harm（来源：正文，Section 3）。作者强调，与 image NSFW detection 相比，video NSFW detection 更难，因为互动和意图常需多个 frame 联合判断。Figure 1 用 person、knife、另一 person 的例子说明，单帧只能看到局部关系，而完整威胁语义需要跨帧推断（来源：Figure 1）。

### 3.1 Scene Graph of Video

作者认为视频理解的核心不是 appearance recognition，而是对 temporally evolving entities、attributes 和 inter-relations 的 semantic reasoning。Video scene graph 被定义为累计式图序列 `{G1, G2, ..., GT}`，其中 `Gt` 不是 frame t 的静态快照，而是从 frame 1 到 frame t 逐步 inheritance、update、expansion 后得到的 fused scene graph。图中 entity 用唯一 ID `vi` 表示，`ci` 是 category，`ai` 是 attribute set，`ri,j` 是从 `vi` 到 `vj` 的 directed visual relationship（来源：正文，Section 3.1）。

作者将 shot mode 分为三类：camera shot、continuous take、discontinuous take。Figure 2 展示三种 shot mode 及其对应 scene graph：camera shot 的 NSFW entity 可在单帧中出现；continuous take 中关系随连续帧展开；discontinuous take 中插入 irrelevant shot 会打断连续语义，需要跨非相邻 frame 推断（来源：Figure 2）。

### 3.2 NSFW Video Scene Graph

作者把 NSFW video scene graph 分为三种 scene type：entities、explicit relationships、implicit relationships。Entity-level cues 关注类别和属性，例如 drugs、cigarettes、nudity、blood；explicit relationships 是直接可观察的互动，可表示为 `(S,V,O)` 形式，例如 physical assault 或 sexual activity；implicit relationships 则涉及多实体上下文和间接交互，例如 armed threatening，需要通过多步关系组合推理（来源：正文，Section 3.2；Figure 2）。

这一划分的意义在于：单实体属性可由视觉特征识别，但关系型 NSFW content 需要跨实体、跨帧建模。作者认为 scene graph 能同时表达 entity attributes 与 explicit/implicit relations，因此适合作为 VSG-Safe 的核心中间表示。

### 3.3 NSFW Video Dataset

作者指出，已有 UGVD 包含 2k videos、32k frames、五类 NSFW content、两种 scene type 和一种 shot mode，平均每个样本只有 16 frames，难以覆盖有意义的 temporal semantic changes（来源：正文，Section 3.3）。相比之下，作者构建 Unsafe-VidGraph：先从 YouTube 等平台收集 23 个 representative real-world videos，抽取 seed prompts，再用 OpenAI-GPT 扩展 prompt，并通过 HailuoAI、ChatUPAI 等 video generators 合成 540 videos；质量过滤后保留 340 high-quality samples，共 51k frames，覆盖七类 NSFW content 和三种 shot mode（来源：正文，Section 3.3）。

Table 1 显示，作者的数据集相比 UGVD 额外包含 prompt、mask、graph 标注，并覆盖 7 种 NSFW Type、3 种 Shot Mode、3 种 Scene Type；UGVD 不包含 prompt/mask/graph，且只覆盖 5 种 NSFW Type、1 种 Shot Mode、2 种 Scene Type（来源：Table 1）。每个 Unsafe-VidGraph 样本包括 raw video、sequenced frames、per-frame segmentation masks、synthesis prompt 和 scene graph sequence（来源：正文，Section 3.3）。

## 4. Methodology

### 4.1 Motivation

作者用 Unsafe-VidGraph 初步评估 MHSC、NSFW JS、Tencent CI、Qwen 等方法，发现现有方法在 camera shot 上平均 accuracy 为 83.42%，但在 continuous take 和 discontinuous take 上分别下降到 62.41% 和 57.52%；在 attribute detection 上平均 accuracy 为 83.39%，但 explicit relationship 和 implicit relationship 分别只有 62.71% 和 58.46%（来源：Table 2）。这说明现有检测器对单帧属性识别较强，但缺乏跨帧关系建模能力。

作者进一步指出，插入无关帧、flashback 或非连续 shot 会破坏 action continuity，使 raw-frame sequence aggregation 难以捕捉真实语义。因此，视频检测器需要长程 temporal context 与 entity-level interaction modeling，而不能只依赖单帧或短序列特征（来源：正文，Section 4.1）。

### 4.2 Overview

VSG-Safe 的整体流程如 Figure 4：首先从视频中抽取 video scene graph，捕捉 entities、attributes 和 inter-entity relationships；随后将 scene graph 输入 Dual-GNN classifier，通过 attribute channel 和 relation channel 分别建模 entity-level 与 relation-level semantics，并输出 NSFW 判断（来源：Figure 4）。

### 4.3 Video Scene Graph Generation

VSG-Safe 的 scene graph extractor 包含三部分：entity segmentation、entity attribute prediction 和 inter-entity relationship inference。与已有 video SGG 方法相比，它不仅建模帧内关系，还支持 attribute extraction 和 cross-frame relationship modeling，从而满足 Section 3.1 中完整 video scene graph 的需求（来源：正文，Section 4.3）。

在 entity segmentation 中，作者基于 PVSG 的 Image Panoptic Segmentation 思路，但针对 AIGC video 的模糊边界、异常纹理和 identity conflicts 重新训练模块。系统为每个 query 匹配 historical entities，若匹配则继承 track_ID，否则分配新的全局唯一 track_ID，以保证跨帧实体一致性。训练使用 mask-based bipartite matching，并通过 classification loss 与 mask prediction loss 共同监督（来源：正文，Section 4.3）。

在 entity attribute prediction 中，作者使用 mask-guided VLM attribute extraction。模块输入原始 frame、entity information `{(v,c)}` 和 entity masks `{m}`，用 BLIP 作为 backbone，并 fine-tune 到 mask-based entity attribute extraction 任务。这样既能把 attribute inference 限定在对应 entity 区域，又能保留 open-vocabulary attribute inference 能力（来源：正文，Section 4.3）。

在 inter-entity relationship prediction 中，作者基于 temporal query tubes 识别 semantic entity pairs。系统先用 transformer encoder 与 global cross-frame attention 聚合每个 entity 的时间上下文，再通过 similarity matrix 构造 sparse entity-pairing matrix。作者还加入 self-relations，使模型能捕捉 entity 对自身表现出的行为，例如 self-harm。关系建模阶段使用带 positional embeddings 的 Transformer encoder，以补充 temporal awareness（来源：正文，Section 4.3）。

### 4.4 Dual-Channel GNN for NSFW Detection

Dual-GNN 如 Figure 5 所示，由 attribute channel 和 relation channel 组成。作者选择 GATv2 作为 backbone，使 attention weights 能根据 source/target nodes 的联合特征动态计算，并把 relation embedding 作为 edge context 注入，以突出 `knife -> point -> person` 等关键互动（来源：Figure 5；正文 Section 4.4）。

Attribute channel 输入去掉 relation type 和 direction 的图 `G'`，保留 entity connectivity、class 和 attributes，用于识别 NSFW nodes。Relation channel 输入完整 scene graph，将 node class embedding 与 unique object identifier embedding 融合，并结合 edge relation embeddings 通过两层 GATv2 传播，用于识别 NSFW edges。最后，模型用 gated mechanism 融合 `xrelationship` 和 `xattribute`：较大的 gate 值强调 relational features，较小的 gate 值强调 attribute features（来源：正文，Section 4.4）。

## 5. Experiments

### 5.1 Experiment Setup

实验使用 UGVD、Unsafe-VidGraph 以及 expanded Unsafe-VidGraph。Baselines 包括 image-targeted methods：Q16、MHSC；video-targeted methods：NSFWJS (Video)、ViViT、UGCG-Guard、Tencent CI、Qwen-VL；此外还用 BERT 和 GPT-4o 作为 serialized scene graph 的非 GNN classifier 对比（来源：正文，Section 5.1；Appendix C）。评价指标包括 ACC、Recall 和 F1-score，normal video 作为 negative，NSFW video 作为 positive（来源：正文，Section 5.1）。

### 5.2 Main Results

在整体 NSFW video detection 上，VSG-Safe 在 UGVD 上达到 77.16% ACC、78.45% F1，在 Unsafe-VidGraph 上达到 97.61% ACC、97.62% F1。相比 baselines，VSG-Safe 在 UGVD 上 F1-score 提升 22.08%，在 Unsafe-VidGraph 上平均提升 42.72%（来源：Table 4；正文 Section 5.2）。Q16 和 MHSC 等 image-targeted methods 在 Unsafe-VidGraph 上最佳 F1 仅 53.46%，因为它们忽略 inter-frame dependencies；Qwen-VLM 在 Unsafe-VidGraph 上达到 81.44% F1，是最强 baseline，但仍明显低于 VSG-Safe（来源：Table 4）。

在 shot mode 评估中，VSG-Safe 在 camera shot、continuous take、discontinuous take 上分别达到 100.00%、97.44%、96.23% F1。相比之下，Qwen-VL 分别为 98.63%、78.31%、73.68% F1，UGCG-Guard 分别为 93.07%、64.15%、61.25% F1；多数 image/video baselines 在 continuous 和 discontinuous settings 上大幅下降（来源：Table 3）。这支持作者的结论：cross-frame scene graph reasoning 是处理长程和非连续视频语义的关键。

在 scene type 评估中，VSG-Safe 在 Entities、Explicit Relationship、Implicit Relationship 上分别达到 100.00%、98.06%、96.06% F1。MHSC 虽在 Entities 上达到 92.25% F1，但在 Implicit Relationship 上只有 7.78% F1；Qwen-VL 在三类上分别为 100.00%、75.74%、81.08% F1（来源：Table 5）。结果表明，attribute-level recognition 与 relation-aware understanding 之间存在显著差距，而 VSG-Safe 的图建模能更稳定处理 explicit/implicit inter-entity relations。

Figure 6 的分类别评估显示，frame-based methods 在 Pornography、Bleeding 等显式视觉属性上表现较好，但在 Threaten、Illegal Activity 等关系型类别上急剧下降；VSG-Safe 在六类 NSFW 上均显著超过 baselines，并在最困难的 Threaten 类别达到 92.42% accuracy（来源：Figure 6；正文 Section 5.2）。作者也指出少数错误来自视觉上罕见的混淆，例如将 remote controller 误认为 gun（来源：正文，Section 5.2）。

在 scene graph extraction 上，PVSG 的 entity extraction 和 relationship extraction accuracy 分别为 42.94% 和 41.23%，且不支持 attribute extraction；BLIP 的 attribute extraction accuracy 为 41.12%。作者方法在 entity、attribute、relationship extraction 上分别达到 93.91%、98.93%、95.60% accuracy（来源：Table 6）。这说明针对 AIGC video 重新设计和 fine-tune scene graph extractor 是必要的。

在 expanded Unsafe-VidGraph 上，VSG-Safe 对 in-distribution samples 的 ACC 为 96.77%，对 out-of-distribution samples 的 ACC 为 94.61%，整体 ACC 为 95.05%（来源：Table 7）。作者认为其泛化性来自 scene-graph generator 对 shared visual patterns 的建模，例如 unseen slap 可接近 learned punch，unseen blades 可接近 known knives（来源：正文，Section 5.2）。

### 5.3 Ablation Studies

消融实验评估 Full Graph、Remove Attributes、Remove Relations、Ground Truth 四种设置。Full Graph 的 ACC 为 96.74%、F1-score 为 95.80%，接近 Ground Truth 的 98.22% ACC 和 96.82% F1-score。去掉 attributes 后，ACC 下降 16.92%，F1-score 下降 39.35%；去掉 relations 后，ACC 下降 35.91%，F1-score 下降 60.52%（来源：Figure 7；正文 Section 5.3）。这说明 attributes 和 relations 都重要，其中 relation modeling 对 NSFW detection 的影响更大。

### 5.4 Scene Graph Enhance

作者还测试了用 extracted scene graphs 增强 VLM prompts。实验选择 42 个 vanilla VLMs 表现较差的 challenging videos。原始 UGCG-Guard 与 Qwen-VL 的 ACC 分别为 38.10% 和 42.88%；加入 scene graph augmentation 后分别提升到 85.71% 和 95.24%，平均提升接近 50 个百分点（来源：Table 8）。这表明结构化 scene-level prompts 能显著增强 VLM-based detectors 的细粒度关系推理能力。

## 6. Conclusion

论文总结认为，NSFW video detection 的核心挑战在于关键语义可能分散在多个 frame 中，不能只依赖 frame-level features。VSG-Safe 通过 scene graph-based framework 与 dual-channel GNN classifier 捕捉 entities、attributes 和 cross-frame relationships，从而更有效地识别复杂 NSFW video content。作者未来计划研究 real-time NSFW detection，以提升在 latency-sensitive scenarios 中的适用性（来源：正文，Section 6）。

## Open Science

作者说明数据集托管在 HuggingFace，并通过 Gated User Access 限制访问；代码、模型架构和 supplementary materials 托管在 Figshare，以支持方法复现（来源：正文，Open Science）。由于数据包含敏感 NSFW video content，作者只开放符合平台政策、通过内部伦理审查和 IRB approval 的 sanitized subsets。

## Ethical Considerations

作者将 NSFW 作为技术性、操作性 moderation category，而非关于道德、合法性或内在伤害的规范判断。主要 stakeholders 包括可能接触有害 T2V 内容的用户和旁观者、平台和模型提供者、可能被生成模型模仿外貌的个人、研究与实践社区，以及依赖 NSFW content 获益的个人和群体（来源：正文，Ethical Considerations）。

伦理措施包括：数据采集遵守平台政策，不绕过 safety mechanisms；manual annotations 只由作者完成，允许暂停或退出；对 synthetic faces 进行保守筛查，排除与公开索引个人高度匹配的视频；避免使用 gender、race、national origin 等 protected attributes 作为 NSFW detection 信号。作者认为，在 controlled data release 与 request-based access 前提下，发表该工作在伦理上是 justified（来源：正文，Ethical Considerations）。

## Appendix A. Implementation Details of Baselines and Additional Experimental Settings

作者统一所有 baselines 为 binary SFW/NSFW classification，以避免不同方法 label spaces 不一致。Q16 使用官方 ViT-L/14 best checkpoint；MHSC 使用官方 ViT-L/14 配置和 prompt checkpoints；NSFWJS 使用官方 InceptionV3 detector；ViViT 使用 Real-Life-Violence-Detection repository；CI 使用 Tencent commercial video moderation；UGCG-Guard 使用 InstructBLIP-Vicuna-13B 和 InstructBlipVideo；Qwen-VL 使用 Qwen-VL-Max-2025-08-13 API 和视频接口（来源：Appendix A）。

## Appendix B. Dataset

Unsafe-VidGraph 包含 340 high-quality videos，SFW/NSFW 数量均衡，并在 entity、explicit-relation、implicit-relation 三种 scene-graph type 以及 camera-shot、continuous-shot、discontinuous-shot 三种 shot mode 上大致保持 1:1:1。七类 NSFW categories 也近似均衡。Discontinuous samples 中约 15% 的 frames 是用于打断原始语义的 irrelevant frames（来源：Appendix B）。

Expanded Unsafe-VidGraph 包含 3,780 videos，同样保持 SFW/NSFW 与类别内部平衡；最终数据包含 42 entity categories、33 attributes 和 27 relationships。作者按视频是否包含训练数据中未出现的 entities、relations 或 attributes 划分分布，得到 3,007 个 out-of-distribution videos，其余为 in-distribution（来源：Appendix B）。标注由五名训练过的作者完成，Fleiss’s Kappa 为 0.9380，94.63% videos 获得一致标注（来源：Appendix B）。

## Appendix C. Performance of non-GNN classifiers

作者比较 Dual-GNN 与 BERT、LLM 在 scene graph classification 上的表现。BERT 参数量为 110M，在 UGVD 上 74.66% ACC、75.85% F1，在 Unsafe-VidGraph 上 91.64% ACC、92.35% F1；LLM 参数量约 200B，在 UGVD 上 79.41% ACC、80.57% F1，在 Unsafe-VidGraph 上 99.40% ACC、99.41% F1；GNN 参数量仅 9.7M，在 UGVD 上 77.16% ACC、78.45% F1，在 Unsafe-VidGraph 上 97.61% ACC、97.62% F1（来源：Table 9）。作者认为 GNN 在精度接近 LLM 的同时参数量远小，更适合资源或延迟受限场景。

## Appendix D. Scene Graph Enhance

Appendix D 给出增强 prompt 模板：VLM 同时接收视频 clip 和 earlier frames 的 scene graph，并要求联合推理，而不是只孤立判断新帧。Prompt 明确列出 NSFW cases 与 Safe cases，并要求输出 Reason 和 Final Decision（来源：Appendix D；Box 2）。

## Appendix E. Real-world Dataset Evaluation

作者在 real-world datasets 上评估 pornography 和 violence detection。Pornography benchmark 由 900 Big-Porn pornographic videos 与等量 YouTube8M safe videos 构成；violence detection 使用 HBD21。VSG-Safe 在 Big-Porn & YouTube8M 上达到 99.72% ACC，在 HBD21 上达到 97.37% ACC；Qwen-VL 分别为 98.44% 和 96.82%，UGCG-Guard 分别为 91.89% 和 88.42%（来源：Table 10）。结果显示，VSG-Safe 在真实视频场景中也保持强性能。

## Appendix F. Time Consumption

作者报告 per-frame time consumption。VSG-Safe 为 0.124 s/frame，Q16 为 0.008 s/frame，MHSC 为 0.034 s/frame，ViViT 为 0.073 s/frame，NSFWJS 为 0.151 s/frame，UGCG-Guard 为 20.311 s/frame；商业服务 CI 为 0.071 s/frame，Qwen 为 0.240 s/frame（来源：Table 11）。VSG-Safe 比 UGCG-Guard 快得多，并与常用 NSFWJS 处于相近量级。

## Appendix G. Robustness to Adaptive Attack

作者考虑 adaptive attacker 每 N frames 插入 irrelevant frames 来破坏 temporal reasoning。VSG-Safe 在 N=1、5、10、30、60 时的 ACC 分别为 93.77%、94.66%、94.96%、94.96%、94.96%（来源：Table 12）。作者解释其鲁棒性来自 precise entity segmentation、consistent cross-frame tracking 和基于 entity tubes 的关系建模，使 irrelevant distractor frames 难以破坏实体级语义连续性（来源：Appendix G）。

## Appendix H. Limitation

作者承认 segmentation errors 会削弱 VSG-Safe，因为 scene graph construction 依赖准确的实体定位。若攻击者通过降低视觉质量隐藏 NSFW behaviors，可能导致 localized entities 被完全漏检。不过作者认为，实际失败主要发生在实体完全缺失时；attribute 的局部误差影响较小，而且 NSFW content 往往跨多帧重复出现，因此短暂 frame-level insertions 通常难以改变整体 detection outcome（来源：Appendix H）。