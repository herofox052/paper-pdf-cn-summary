## 总体概括

这篇文章的大致领域是 encrypted traffic analysis / traffic fingerprinting，重点从 packet-level 或 single-flow classification 转向 trace-level traffic analysis。它要解决的问题是：现代攻击和网络行为通常跨多个 flow、持续较长时间，仅看单个 packet 或单个 flow 会丢失跨 flow 的时间顺序、共现关系和攻击阶段上下文。

研究动机是现有方法在三方面受限：一是 encryption 和 protocol churn 使 DPI 与 payload 可见性下降；二是把所有 packet 拼成长序列会带来 Transformer 的 `O(L^2)` 成本；三是安全分析需要 key-flow attribution，而不仅是 trace label。作者提出 Tracegram，将 trace 视为 Multiple Instance Learning (MIL) 中的 bag，将 flow 视为 instance，在 trace-level label 监督下学习 trace classification，并通过 attention 给出 flow-level attribution。

核心方法是四阶段架构：Packet Tokenization (M0)、Flow Encoder (M1)、Flow Aggregation (M2)、Trace-Level Classification (M3)。M1 使用 linear attention 等机制编码单个 flow，M2 使用 Bi-LSTM + attention 聚合 flow 序列，保留跨 flow 的 temporal dependencies 并输出 Trace Fingerprint 与 importance score（来源：Figure 2，Algorithm 1）。实验覆盖 UAV、KWS、IDI、ISD 四个公开数据集，指标包括 PR、RC、F1；Tracegram 在 IDI 和 ISD 上达到 F1=1.000，在 UAV 上达到 F1=0.9751，在 KWS 上达到 F1=0.9539（来源：Table 2）。效率上，Tracegram latency 为 29.8 ms、peak memory 为 480 MB，相比 ET-BERT 的 124.5 ms 和 2450 MB 显著更低（来源：Table 6）。APT case study 显示 attention 能定位 Privilege Escalation、Data Exfiltration、SQL Injection 等关键恶意 flow（来源：Figure 4）。

## 1. Introduction

作者指出，真实网络行为和安全攻击往往跨越多个 heterogeneous flows，并在数小时到数天内演化。APT、botnet、data exfiltration 等行为通常表现为 DNS、HTTPS C2、lateral movement、bulk transfer 等多阶段组合，因此 isolated packet 或 single-flow view 无法完整表达攻击语义。

现有 packet-level 方法依赖 DPI、signature 或 packet feature，在 payload 不可见或协议变化时效果下降；flow-level learning 虽可利用 header/timing feature 处理 encrypted traffic，但把 flow 当作独立样本，破坏了 cross-flow temporal structure。长序列或 graph correlation 方法可缓解这一问题，但成本较高、依赖定制 trace construction，并且解释性有限。

Tracegram 的核心贡献包括：将 trace-level traffic analysis 形式化为 MIL；提出 temporally aware aggregation module 以建模 flow order 和 inter-arrival timing；从 instance-separability assumption 与 orthogonality condition 出发给出理论解释；在四个公开数据集上验证性能，并在 DAPT APT traces 上展示 phase-aligned attribution（来源：正文，Section 1）。

## 2. Problem Setting and Formulation

### 2.1 Motivation and Challenges

作者把 trace-level traffic analysis 的目标定义为：对一个完整 behavioral trace 进行分类，而不是对单个 flow 分类。Figure 1 用 multi-stage attack 示例说明，一个攻击 trace 可能同时包含 benign traffic、reconnaissance、C2、exfiltration 等阶段；只有 holistic trace view 才能看到完整攻击叙事（来源：Figure 1）。

作者提出三个设计目标：Principled、Scalable、Interpretable。Principled 指用 MIL 处理 coarse trace-level supervision；Scalable 指避免把所有 packet 拼成单个 `O(L^2)` Transformer 序列；Interpretable 指能识别决定最终分类的 key flows（来源：正文，Section 2.1）。

### 2.2 Trace-Level MIL Formulation

论文定义 packet 为 `p=(hdr, pld, t, s)`，其中 `hdr` 包含 5-tuple，`pld` 是 application-layer payload，`t` 是 timestamp，`s` 是 packet size。flow `Fj` 是共享同一 5-tuple 的 packet 序列；trace `T` 是一个完整网络活动中的 ordered packet sequence，由多个 heterogeneous flows 组成（来源：正文，Section 2.2）。

在 MIL 视角下，trace `T` 被抽象为 bag `B={F1,...,Fn}`，每个 flow 是 instance。训练时通常只有 bag-level / trace-level label `YB=YT`，没有 instance-level label。Tracegram 因此先把每个 flow 编码为 `zj`，再将 `{z1,...,zn}` 聚合为 trace representation `zT`，最终进行 classification（来源：正文，Section 2.2）。

## 3. Tracegram: Architecture and Design

### 3.1 Framework Overview

Tracegram 是 hierarchical, multi-stage framework，由四个模块组成：Packet Tokenization (M0)、Flow Encoder (M1)、Flow Aggregation (M2)、Trace-Level Classification (M3)。整体流程从 dataset 中的 trace/flow/packet hierarchy 出发，经 tokenization、flow representation、aggregator、trace fingerprint，最终输出 class probability 与 importance score（来源：Figure 2）。

这一设计把困难的 long-sequence problem 转化为 Tokenization-Encoder-Aggregation-Task 范式。M1 独立处理多个较短 flow sequence，M2 再做跨 flow 聚合，从而避免 monolithic end-to-end model 的 quadratic bottleneck，同时保留 MIL 带来的 weak supervision 与 attribution 能力。

### 3.2 Trace Construction and Constraints

作者讨论三类 trace construction strategy。Time-based Windowing 用固定时间窗口切分连续 traffic，例如 5 秒窗口，适合 online monitoring，但可能切断单个逻辑活动。Interaction-based Grouping 根据 user action、DNS delimiter 或 idle gap 划分 trace，适合 webpage visit 或 command execution。Entity-based Profiling 聚合某个 host / device 一段时间内的 cumulative behavior，适合 device fingerprinting 或 forensics（来源：正文，Section 3.2）。

实践约束包括 noise tolerance 和 sequence length selection。MIL formulation 被设计为能容忍 dirty bags，即 trace 中混入 background noise。作者建议根据 flow length 的 CDF 选择 truncation threshold `Lmax`，例如覆盖 99th percentile，以平衡 context retention 和 throughput；实验中 `Lmax` 设为 12,032 tokens（来源：正文，Section 3.2；Section 5.1）。

### 3.3 Packet Tokenization (M0)

M0 从 `.pcap` 中基于 5-tuple 提取 flow，并把每个 packet 转成 token block。token block 包括 meta-information tokens、timestamp tokens 和 payload tokens。meta-information 包括 `[Start]` token 与 link-layer protocol token；timestamp token 编码相邻 packet 的 inter-arrival time；payload token 将 packet header 和 application-layer payload 的 byte 转为 hexadecimal characters，每个 hex character 作为 token。作者强调这种表示是 bijective and lossless transformation，可尽量保留分类信息（来源：正文，Section 3.3）。

### 3.4 Flow Encoder (M1)

M1 的目标是把 variable-length tokenized flow 编码成 fixed-dimensional flow representation。backbone 基于 linear attention，把传统 Transformer self-attention 的 `O(L^2)` 复杂度降为 `O(L)`，并结合 Local Attention、Reversible Networks 和 Token Shift 来捕获 local dependency、降低内存、加速层间信息流（来源：正文，Section 3.4）。

训练采用 two-step supervised tuning。第一阶段在大规模多样化 public dataset 上 fine-tune backbone，得到 Universal Flow Encoder；第二阶段在具体 downstream task 上 task-specific fine-tuning。由于只有 trace-level label，训练时临时把 trace label 分配给 trace 内所有 flow，作为 MIL 中的 instance supervision approximation（来源：正文，Section 3.4）。

### 3.5 Flow Aggregation (M2)

M2 输入形状为 `B × L × D` 的 flow representation sequence，其中 `B` 是 batch size，`L` 是 trace 中最大 flow 数，`D` 是 instance representation 维度。与传统 unordered MIL 不同，Tracegram 用 Bi-LSTM 扫描 instance sequence，使模型同时考虑前后 flow context，捕获 temporal dependencies（来源：正文，Section 3.5）。

随后 attention mechanism 为每个 instance 学习 normalized importance score，表示该 flow 对 trace decision 的贡献。最终 Trace Fingerprint 由 instance representation 的 weighted sum 得到。Algorithm 1 给出流程：BiLSTM temporal context encoding、`tanh` hidden representation、`softmax` attention score、weighted aggregation（来源：Algorithm 1）。

### 3.6 Trace-Level Classification (M3)

M3 在 Trace Fingerprint 后接 lightweight classification head，通常由 fully-connected layers 构成，将 trace representation 映射到具体任务 label space。作者认为这种 decoupling 能提升 representation robustness，并降低有限数据上 overfitting 风险（来源：正文，Section 3.6）。

## 4. Theoretical Justification of the MIL Decomposition

### 4.1 Instance Separability and Hierarchical Optimization

作者提出 Instance Separability Assumption：trace label 主要由 key flows 决定，而这些 key flows 在 feature space 中可与 background flows 分离。基于该假设，原本直接最大化 `L(YB|B;θ)` 的 end-to-end objective 可分解为两阶段：M1 学习区分 flow，M2 学习在 bag 中识别 key flows（来源：正文，Section 4.1）。

### 4.2 Information-Theoretic View

论文用 mutual information 解释两阶段分解。trace 中与 label 相关的信息被分为 Intra-Instance Information `C` 和 Inter-Instance Information `Tinter`：`I(YB;T)=I(YB;C)+I(YB;Tinter|C)`。M1 主要最大化 `I(YB;C)`，从单个 flow 中提取 intrinsic features；M2 最大化 `I(YB;Tinter|C)`，建模 flow 间 sequence 和 timing relationship（来源：正文，Section 4.2）。

### 4.3 Assumption Validity and Robustness

作者承认 Instance Separability 和 Orthogonality Criterion 是理想化条件，真实 traffic 中 malicious property 可能来自多个 flow 的 interaction。Tracegram 的 M2 Aggregator 被设计为补足 M1 忽略的 inter-instance dependency；Section 5.4 的 robustness experiments 进一步验证，即使 trace 中存在 significant noise 或 mixed behavior，模型仍保持较高性能（来源：正文，Section 4.3；Table 7）。

## 5. Performance Evaluation

评估围绕三个问题：RQ1 比较 Tracegram 与 SOTA 方法的 trace classification performance；RQ2 分析关键架构设计对 performance 和 robustness 的贡献；RQ3 验证 MIL 是否能在复杂 attack trace 中定位 key malicious instances（来源：正文，Section 5）。

Table 1 给出 Tracegram 各模块参数。M1 包含 CNN packet vector compression、Linear Attention flow encoder；M2 使用 BiLSTM & Attention；M3 使用多层 fully-connected classifier，最终输出 class number 维度（来源：Table 1）。

### 5.1 Datasets

论文使用四个公开数据集。UAV 表示 User Activities，采用 5-second non-overlapping Time-based Windowing；KWS 表示 Keyword Searching，50 classes，每个 trace 对应一次 encrypted keyword search；IDI 表示 IoT Device Identification，27 device types，采用 Entity-based Profiling；ISD 表示 Intrusion Detection，区分 malware 与 benign，采用 Interaction-based Grouping（来源：正文，Section 5.1）。

数据规模与特征为：UAV 有 4 classes、3,705 traces，平均每 trace 5.02 flows，平均 flow length 554.13 packets；KWS 有 50 classes、5,000 traces，平均 31.30 flows/trace，平均 flow length 36.39 packets；IDI 有 27 classes、550 traces，平均 27.34 flows/trace，平均 flow length 12.20 packets；ISD 有 2 classes、4,402 traces，平均 10.47 flows/trace，平均 flow length 166.42 packets（来源：Table 9）。

### 5.2 Experimental Setup

实现使用 PyTorch，在单张 NVIDIA RTX 3080Ti GPU 上训练。pre-trained backbone 约 `2.0×10^8` parameters，task-specific components 约 `2.5×10^6` parameters。fine-tuning 使用 AdamW，learning rate 为 `1×10^-3`，batch size 为 16，early stopping；数据按 8:1:1 划分 train/validation/test；最大 sequence length `Lmax=12,032` tokens（来源：正文，Section 5.2）。

baselines 包括 K-Means+RF、RF & CCR-ELM、Hybrid Attention、ET-BERT、TrafficFormer。ET-BERT 和 TrafficFormer 原本是 flow-level pretrained models，作者用 bag-of-flows strategy 改造：独立编码每个 flow，再 mean-pooling 成 trace representation 供 linear classifier 使用（来源：正文，Section 5.2；Appendix A.6）。

### 5.3 Tracegram vs. Baseline Defenses

在 UAV 上，Tracegram 达到 PR=0.9803、RC=0.9700、F1=0.9751，高于 TrafficFormer 的 F1=0.9648、ET-BERT 的 F1=0.9582 和 K-Means+RF 的 F1=0.9682（来源：Table 2）。

在 IDI 和 ISD 上，Tracegram 均达到 PR=RC=F1=1.000。相比之下，IDI 上 TrafficFormer F1=0.9912、ET-BERT F1=0.9885；ISD 上 TrafficFormer F1=0.9905、ET-BERT F1=0.9862（来源：Table 2）。这支持作者关于 flow composition 和 temporal aggregation 对 structural tasks 有帮助的结论。

在 KWS 上，Tracegram F1=0.9539，低于 Hybrid Attention 的 F1=0.9773 和 TrafficFormer 的 F1=0.9723，也低于 ET-BERT 的 F1=0.9615，但高于 K-Means+RF 的 F1=0.5184 和 RF&CCR-ELM 的 F1=0.8967（来源：Table 2）。这说明在 payload-heavy fine-grained task 上，Tracegram 并非最佳，但仍保持较强竞争力。

### 5.4 Ablations and Robustness Analysis

flow encoder ablation 显示，Tracegram 的 encoder 在四个数据集上均取得最高 F1：UAV 0.9751、KWS 0.9539、IDI 1.000、ISD 1.000。CNN baseline 明显较弱，例如 UAV F1=0.7550、KWS F1=0.6814；T5 Encoder 和 MAE 较强，但仍低于 Tracegram（来源：Table 3）。

task-specific fine-tuning 非常关键。启用 fine-tuning 时，UAV/KWS/IDI/ISD 的 F1 分别为 0.9751/0.9539/1.000/1.000；去掉 fine-tuning 后分别降为 0.8814/0.3952/0.9313/1.000，尤其 KWS 下降显著（来源：Table 4）。

payload ablation 表明，在 fine-tuning 条件下去掉 application-layer payload 会明显降低 UAV、KWS、IDI：UAV 从 0.9751 降到 0.8190，KWS 从 0.9539 降到 0.6270，IDI 从 1.000 降到 0.8750；ISD 仍保持 1.000（来源：Table 5）。

noise robustness 实验通过替换不同比例 flow 来破坏 Instance Separability Assumption。0% noise 时 Tracegram 在 UAV/KWS/IDI/ISD 的 F1 为 0.9751/0.9539/1.000/1.000；50% noise 时分别为 0.8384/0.6927/0.9035/0.9859。IDI 和 ISD 对高噪声较稳健，UAV 和 KWS 随 noise ratio 增加有更明显退化（来源：Table 7）。

效率实验显示，ET-BERT latency 124.5 ms、peak memory 2450 MB；TrafficFormer latency 118.2 ms、peak memory 2280 MB；Tracegram latency 29.8 ms、peak memory 480 MB。作者据此称 Tracegram 相比 ET-BERT 达到 4.17× speedup 和 80.4% peak memory reduction（来源：Table 6）。

truncation length sensitivity 显示最优长度依任务而变。UAV 在 4096 tokens 达到 F1=0.975，KWS 在 2048 tokens 达到 F1=0.954，IDI 在 12032 tokens 达到 F1=1.000，ISD 在所有测试长度 512/1024/2048/4096/12032 tokens 下均为 F1=1.000（来源：Table 8）。

### 5.5 Attribution through MIL

作者用 t-SNE 和 UMAP 可视化 Tracegram 生成的 Trace Fingerprints。Figure 3 显示四个数据集的 trace representation 在二维空间中形成较清晰 class clusters；IDI 和 ISD 的 cluster 更紧密、边界更清晰，与 F1=1.000 的结果一致（来源：Figure 3；Table 2）。

DAPT case study 展示了 flow-level attribution。Figure 4 中，模型对多数 benign background flows 给出接近 0 的 attention score，同时对关键攻击 flow 给出高分：Privilege Escalation flow B 为 0.9463，Data Exfiltration flow A 为 0.9369，另一个 Privilege Escalation flow C 为 0.9172，SQL Injection flow D 为 0.8511（来源：Figure 4）。论文还报告 top 10% attention-ranked flows 能覆盖超过 95% 的 ground-truth malicious flows，从而可过滤约 90% background traffic，同时保留几乎全部关键 forensic evidence（来源：正文，Section 5.5）。

## 6. Discussion

作者强调 Tracegram 适用于高加密环境下的 trace-level traffic analysis，前提是 defender 能观察到足够的 header 和 temporal metadata 来构造 trace，并且训练标签通常只有 trace level。trace construction 本身并不简单，可能包含 irrelevant flows 或遗漏部分 flows，因此鲁棒性和低 latency/memory overhead 是部署关键（来源：正文，Section 6）。

理论分解的边界在于：Instance Separability 和 Orthogonality Criterion 在现实中可能被削弱，例如不同类别 flow feature distribution 高度重叠，或者 malicious property 是多个 flow 长期协同交互的 emergent property。attention 和 time-aware aggregation 能缓解这些问题，但不能消除所有 failure modes；作者建议实际部署时结合 model calibration 和 confidence evaluation（来源：正文，Section 6）。

鲁棒性方面，论文明确承认 Section 5.4 主要测试 random noise，而非 adaptive adversarial perturbations。针对 padding mimicry、timing manipulation 等自适应攻击，Tracegram 仍有限制，未来可探索 adversarial training 或 formal verification（来源：正文，Section 6）。

部署上，Tracegram 可通过 sliding windows 或 micro-batches 支持 streaming analysis。输出形式为 trace label 加 timestamped、ranked-by-importance 的 flow list，便于 analyst triage、investigation 和 forensics。但作者强调 attribution 是 correlation，不是 causal proof，因此不能直接当作法律或合规语境下的因果证据（来源：正文，Section 6）。

## 7. Related Work

在 Encrypted Traffic Classification 方面，传统 ML 和 deep learning 方法提升了分类准确率，但多局限于 single-flow analysis，不能捕获完整行为所需的 cross-flow context。已有 trace-level 方法多依赖 heuristic aggregation 或 engineering-driven architectures，缺乏作者所称的 principled orthogonal decomposition 与 attribution 理论基础（来源：正文，Section 7）。

在 Pre-trained Models in Traffic Analysis 方面，PERT、ET-BERT、TrafficFormer、NetGPT、LENS 等模型把 NLP 中的 pre-training 引入 traffic analysis，在 single-flow classification 上表现强，但其输入假设通常是 single linear sequence。Tracegram 的区别是把 pre-training / flow encoding 扩展到 trace-level MIL framework 中，显式处理 heterogeneous traces（来源：正文，Section 7）。

在 Graph and Long-Sequence Models 方面，GNN 方法可建模 traffic interaction graph，但常把 flow 当作 static nodes，难以细粒度表达 flow 内 packet temporal evolution；long-sequence Transformer 可拼接所有 packets，但存在 `O(L^2)` 或高内存成本。Tracegram 通过 MIL 解耦 local flow encoding 与 global temporal aggregation，以 `O(L)` 复杂度保留 intra-flow features 和 inter-flow temporal contexts（来源：正文，Section 7）。

## 8. Conclusion

论文总结 Tracegram 是一种 temporally-aware weakly supervised framework，用 trace-level supervision 训练，同时输出 flow-level explanation。其核心是把 flow encoding 与 temporally aware aggregation 解耦，在 IDI 和 ISD 上达到 F1=1.0000，在 UAV 上达到 F1=0.9751，并在 KWS 上取得 F1=0.9539（来源：Table 2；正文，Section 8）。作者认为 Tracegram 是较早系统化提出 trace-level traffic classification 的工作之一，并展示了将 coarse-grained labels 转化为 fine-grained explanations 的可扩展、可解释 traffic analysis 路线。

## A. Appendix

### A.1 Attention Mechanism in Tracegram

Appendix A.1 解释 Tracegram 中 attention 的一般形式：通过 Query、Key、Value 计算 similarity weight，再对 Value 加权求和。与标准 self-attention 不同，Tracegram 的 query `Q` 是 trainable constant vector，独立于输入 `X`，因此把标准 self-attention 的 `O(n^2)` 复杂度降低到 `O(n)`（来源：Appendix A.1）。

### A.2 Detailed Theoretical Proofs

Appendix A.2 给出 Orthogonality Criterion：在给定 class label `YB` 时，trace 中 flows 的 joint posterior 可分解为各 flow posterior 的乘积。基于该条件，最优 end-to-end objective 可改写为对所有 flow likelihood 的乘积，并与 M1 Flow Encoder 的 stage-one optimization objective 等价（来源：Appendix A.2）。

### A.3 Dataset Characteristics

Appendix A.3 给出四个实验数据集的 classes、trace 数量、每 trace flow 数、flow length 等统计，具体数值见 Table 9（来源：Table 9）。

### A.4 Batch Normalization used in Tracegram

作者说明 Batch Normalization 只用于处理 fixed-size vectors 的 final fully-connected layers；对于 variable-length flow vectors，则使用 Layer Normalization，因为变长 sequence 上难以稳定计算 batch mean 和 variance（来源：Appendix A.4）。

### A.5 Perturbation method

robustness 测试混合五类 perturbation：Packet Loss、Flow Loss、Packet Padding、Dummy Packets、Dummy Flows。noise ratio 从 0.00% 到 50.00%，用于系统性评估网络噪声或扰动下的性能退化（来源：Appendix A.5；Table 7）。

### A.6 Baseline Methods

Appendix A.6 详细解释 baselines：ET-BERT 使用 Datagram2Token、Masked BURST Model 和 Same-origin BURST Prediction；TrafficFormer 使用 Same Origin-Direction-Flow 与 RIFA；K-Means+RF 使用 clustering 加 Random Forest；Hybrid Attention 是 trace-based hierarchical classifier；RF 依赖 handcrafted behavioral / flow features；CCR-ELM 结合 state transition matrix 与 Class-specific Cost Regulation Extreme Learning Machine（来源：Appendix A.6）。