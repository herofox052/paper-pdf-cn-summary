## 总体概括

这篇文章的大致领域是 generative AI privacy/security，具体研究 Text-to-Video (T2V) models 的 Membership Inference Attacks (MIAs)。它要解决的问题是：给定一个目标视频，攻击者能否判断该视频是否被用于训练某个 T2V model。

研究动机是，T2V 模型依赖大规模 web-scraped videos 训练，可能包含未经授权或隐私敏感内容；但已有 MIA 主要面向图像、文本或 T2I models，无法处理视频生成中的 spatio-temporal 特性。作者指出 T2V MIA 面临两个核心挑战：一是 content memorization 很稀疏，模型可能只记住少数 keyframes；二是 temporal memorization 受 stochastic temporal dynamics 影响，像 optical flow 这类 pixel-level motion 信号不稳定。

作者提出 VidLeaks，一个 sparse-temporal MIA framework。它使用两个互补信号：Sparse Reconstruction Fidelity (SRF) 用 Top-K similarity 放大关键视觉锚点的重建信号；Temporal Generative Stability (TGS) 通过多次查询下 scene-level temporal consistency 的稳定性捕捉时间动态记忆。VidLeaks 在 supervised、reference-based、query-only 三种 black-box threat models 下评估，并在 AnimateDiff、Mira、InstructVideo 三个代表性 T2V models 上展示了强攻击效果。最严格的 query-only 场景中，VidLeaks 在 AnimateDiff 上达到 82.92% AUC，在 InstructVideo 上达到 97.01% AUC，说明 T2V models 会通过 sparse spatial fidelity 和 temporal generative stability 泄露显著 membership information（来源：Table 4）。

## 1. Introduction

论文首先指出，Sora、Kling、Luma、Gen-3 等 T2V models 已能从文本生成高质量动态视频，但这类能力依赖 massive web-scale datasets，可能包含 copyrighted、private 或 unauthorized videos。作者用 YouTube/Sora 争议、UK Sora 版权争议、Open-Sora 相关数据集因 DMCA 被下架等例子说明 T2V 训练数据的合规风险，并提出核心审计问题：“某个视频是否被用于训练 T2V model？”

作者认为，对 T2V models 做 MIA 与对图像或文本模型不同。T2V 训练的是 video-text pairs，并需要同时建模 spatial fidelity 与 temporal dynamics（来源：Figure 1）。因此，攻击面也不同：

第一，视频帧高度冗余，T2V models 可能只记忆 sparse informative anchors，例如 keyframes。朴素 frame-wise similarity 会把少数被记住的 keyframes 信号淹没在大量非记忆帧中。

第二，视频还包含 motion over time。T2V models 生成的是 stochastic motion textures，而不是固定轨迹；自然运动变化会带来大量 pixel-level noise，使 optical flow 等低层信号难以可靠地区分 member 与 non-member。

为解决这两个挑战，作者提出 VidLeaks，并用 SRF 与 TGS 分别刻画 sparse visual memorization 与 temporal memorization。论文贡献包括：首次系统研究 T2V models 的 MIA；提出 SRF/TGS 两个视频特定信号；设计可在 supervised、reference-based、query-only 三种 black-box 设置下运行的攻击流程；在三个代表性 T2V models 上证明严重泄露风险，其中 query-only 下 AnimateDiff 和 InstructVideo 分别达到 82.92% 与 97.01% AUC（来源：正文，Section 1；Table 4）。

## 2. Background & Related Work

### 2.1 Text-to-Video Generation Models

T2V generation 目标是从 text prompts 生成 temporally coherent videos。近期方法主要基于 diffusion models，尤其是 latent diffusion，通过 denoiser 在文本条件下从噪声恢复 clean video representations。

作者将现有 T2V models 分成三类：第一类是 T2I adaptation with motion modules，例如 AnimateDiff，在冻结 image backbone 的基础上插入 temporal attention 等模块；第二类是 end-to-end spatio-temporal training，例如 Mira、Open-Sora、CogVideoX，直接在 video-text datasets 上训练 large spatio-temporal transformers；第三类是 reward- or instruction-based fine-tuning，例如 InstructVideo，用 reward signals 或 human feedback 改善视觉质量和 text alignment。

实验选择 AnimateDiff、Mira、InstructVideo，因为它们分别代表 adaptation、end-to-end training、alignment paradigms，并且训练数据来源公开，便于可靠判定 membership。作者强调这些模型虽然架构不同，但都需要同时建模 static spatial fidelity 与 dynamic temporal evolution，因此都会暴露 VidLeaks 利用的 sparse-temporal attack surfaces。

### 2.2 Membership Inference Attacks

Membership Inference Attacks 的目标是判断某个样本是否属于模型训练集。早期 MIA 主要面向 classifiers，利用 member samples 通常有更高 confidence 或更低 loss 的现象。后来 MIA 扩展到 GANs、diffusion models 和 T2I generation，常用 reconstruction error 或生成重建能力作为信号。

对于 LLMs 和 VLMs 等 black-box API，传统 loss-based signals 不可得，因此 label-only attacks 转向分析输出的一致性、鲁棒性或参数敏感性。作者认为这些思路启发了 T2V MIA，但已有 T2I 方法忽略 temporal dimension，其他模态的方法也无法捕捉视频的 spatio-temporal generative process。因此本文定位为首次系统研究 T2V systems 的 MIA。

## 3. Key Insights & Signal Design

本节提出 VidLeaks 的两个核心信号。作者认为 T2V models 同时优化 frame-level visual fidelity 和 temporal coherence，因此 memorization 也应从两个角度检测：key frames 的视觉细节保真度，以及跨帧 temporal evolution 的稳定性。

### 3.1 Sparse Memorization: Reconstruction Fidelity

直接比较目标视频与生成视频的 frame-wise similarity 效果有限，因为大多数帧包含冗余内容，会稀释少数 key anchors 的记忆信号。作者提出 Sparse Reconstruction Fidelity (SRF)，先用 FFmpeg frame-selection tools 从目标视频提取 keyframes，再对每个 generated frame 计算它与所有 target keyframes 的 CLIP similarity，并取 Top-K 相似度平均。这样 SRF 像 matched filter 一样强调被记住的关键视觉锚点，忽略冗余帧。

形式上，目标视频有 M 个 keyframes，生成视频有 N 帧；对每个 generated frame，SRF 取其与 target keyframes 的 Top-K cosine similarities 的平均，最后对所有 generated frames 取平均得到整体 SRF score。SRF 越高，说明模型越可能记住该 target video 的关键视觉内容。论文展示 member 与 non-member 的 SRF 分布存在明显偏移（来源：Figure 2a）。

### 3.2 Temporal Memorization: Generative Stability

第二个信号关注 temporal dynamics。作者认为 pixel-level motion，例如 optical flow，不可靠，因为 T2V models 生成的是 stochastic motion textures，而非精确轨迹。更可靠的信号是：模型是否在多次生成中稳定复现相似的 scene-level dynamics。

Temporal Generative Stability (TGS) 对同一 prompt 查询 Q 次，并计算每次生成视频的 frame-wise consistency vector。该 consistency 使用 CLIP features 衡量某帧与前一帧、首帧的 background consistency。之后，TGS 计算 Q 次生成在每个 temporal dimension 上的 standard deviation，形成 instability vector，再取平均作为最终 TGS score。STGS 越低表示生成越稳定，因此 membership 可能性越高。论文显示 member videos 的 instability 通常低于 non-members，说明 TGS 可作为 temporal memorization 的 probe（来源：Figure 2b）。

## 4. The Sparse-Temporal MIA Framework

本节将 SRF 和 TGS 组织成完整 VidLeaks attack framework，定义 threat models，并给出三阶段攻击流程。

### 4.1 Threat Models

作者假设 black-box adversary 只能用 text prompts 查询目标 T2V model 并观察 generated videos，不能访问模型参数、架构或训练数据。更现实的是，攻击者没有目标视频训练时的 ground-truth prompt，只拥有视频本身。

论文定义三种逐步更严格的 threat models。Supervised Inference 假设攻击者有 labeled shadow dataset，包含 member 和 non-member videos，但不拥有对应 text；Reference-based Inference 假设攻击者没有 member samples，只拥有 confirmed non-member videos；Query-only Inference 最严格，攻击者既没有 shadow dataset，也没有 reference dataset，只能基于目标视频自身查询结果做判断（来源：Table 1）。

### 4.2 Attack Framework Overview

VidLeaks pipeline 包含三步（来源：Figure 3）。

第一步是 Text Generation。攻击从 target video 开始，攻击者用公开 video captioning model 生成 proxy text，而不是依赖 ground-truth prompt。

第二步是 Signal Extraction。攻击者用 proxy text 查询目标 T2V model，得到 generated video，然后基于 original video 与 generated video 计算 SRF 和 TGS。

第三步是 Membership Inference。根据 threat model，不同 inference module 使用不同实现：supervised 场景训练 classifier；reference-based 场景使用 statistical anomaly detector；query-only 场景使用 unsupervised fusion。

## 5. Supervised Inference

### 5.1 Assumptions and Intuition

Supervised Inference 被视为 membership leakage 的理论上界。攻击者拥有 labeled shadow dataset，每个样本标注为 member 或 non-member。核心直觉是：用高维 SRF/TGS signal vectors 训练 supervised classifier，可以学习 member 与 non-member 的判别边界。

### 5.2 Attack Implementation

攻击分为 feature construction 和 classifier training/inference（来源：Algorithm 1）。

Feature construction 不只使用 scalar SSRF 和 STGS，而是使用完整向量：SRF vector 包含每个 generated frame 的 Top-K fidelity；TGS vector 包含每个 temporal index 在 Q 次生成中的 instability。两者拼接为维度 2N-1 的 feature vector。

Classifier 使用 Multi-Layer Perceptron (MLP)，输入该 feature vector，输出 membership probability。MLP 使用 binary cross-entropy loss 训练，并在验证集上基于 AUC early stopping（来源：正文，Section 5.2、5.3）。

### 5.3 Experimental Setting

实验覆盖三个 target T2V models：AnimateDiff、Mira、InstructVideo，分别代表 T2I-adaptation、end-to-end spatio-temporal transformer、reward-fine-tuned model。Member samples 来自各模型公开训练来源：AnimateDiff 和 InstructVideo 使用 WebVid-10M，Mira 使用 MiraData；Non-member samples 来自 Panda-70M，并假设与训练来源 disjoint。Supervised 场景中，每个模型 shadow dataset 大约包含 500 member videos 和 500 non-member videos，并按 8:2 分割训练和测试（来源：正文，Section 5.3）。

文本提示方面，作者默认使用 Gemini Pro via Google AI Studio 作为 proxy captioner，而不是直接使用 ground-truth captions。指标包括 AUC、Balanced Accuracy、TPR@1%FPR，其中 TPR@1%FPR 用于衡量低误报下高置信 membership inference 的实际风险（来源：正文，Section 5.3）。

### 5.4 Experimental Results

Supervised attack 结果显示 VidLeaks 在三个模型上都很强：AnimateDiff 达到 93.46% AUC、49.58% TPR@1%FPR、87.58% ACC；Mira 达到 87.45% AUC、12.00% TPR@1%FPR、82.00% ACC；InstructVideo 达到 98.04% AUC、45.00% TPR@1%FPR、94.77% ACC（来源：Table 2）。

单独信号也有效。SRF 在 InstructVideo 上达到 97.29% AUC，TGS 在 InstructVideo 上达到 84.07% AUC，说明 visual anchors 和 temporal stability 都独立泄露 membership 信息。融合 SRF 和 TGS 在所有模型上提升 AUC，并显著提高低 FPR 区域性能，ROC curves 也显示 fused model 在低 FPR 区域更优（来源：Table 2；Figure 4）。

## 6. Reference-based Inference

### 6.1 Assumptions and Intuition

Reference-based Inference 放宽 supervised 场景的强假设。攻击者没有 labeled member samples，但有 confirmed non-member reference set。作者认为这更现实，因为 non-member videos 可通过模型知识截止时间之后创建的视频等方式获得，而 confirmed member set 通常不可得。

核心思想是用 non-member reference set 建立 “正常” 行为统计分布，再看目标视频的 SRF/TGS 是否显著偏离该分布。member 被视为 out-of-distribution anomalies。

### 6.2 Attack Implementation

该攻击使用 statistical anomaly scoring 替代 supervised classifier（来源：Algorithm 2）。

首先，在 reference set 上计算每个样本的 scalar SRF score 和 TGS score，并估计 non-member 分布的均值与标准差。然后，对目标视频计算 SRF/TGS，并转换为 Z-score anomaly scores。由于 SRF 越高越像 member，ASRF 使用正 Z-score；由于 TGS instability 越低越像 member，ATGS 使用 negative Z-score。最后用线性融合得到 final membership score（来源：正文，Section 6.2）。

### 6.3 Experimental Setting

Reference-based 使用与 supervised 相同的 target models、datasets、proxy captioning setup 和指标。区别是攻击者只有 non-member reference set：每个模型 80% 的 non-member pool 用于校准 SRF/TGS 分布，剩余 20% 与 member samples 一起评估。信号融合使用近似相等权重，避免额外 hyperparameter tuning（来源：正文，Section 6.3）。

### 6.4 Experimental Results

Reference-based attack 即使没有 labeled member data 仍然有效。VidLeaks 在 AnimateDiff 上达到 88.68% AUC、27.73% TPR@1%FPR、82.84% ACC；Mira 上达到 85.34% AUC、9.00% TPR@1%FPR、77.00% ACC；InstructVideo 上达到 98.17% AUC、59.26% TPR@1%FPR、94.21% ACC（来源：Table 3）。

SRF 和 TGS 单独都有 predictive power，SRF 通常更强，但融合后在所有模型上最好。ROC curves 也显示 fused score 在低 FPR 区域优于单信号方法（来源：Table 3；Figure 5）。

作者还分析 reference set size 的影响。在 AnimateDiff 上，reference set 只有 3 个样本时 AUC 已达到 88.66%；当 reference set 达到约 20 个样本后，性能稳定在 88.5% 以上（来源：Figure 6）。这说明该攻击对 non-member reference data 需求很低。

此外，作者把 TGS instability vector 均分为 Early、Middle、Late 三段，发现 membership signal 在早期较弱，在中后期更强。per-dimension variance 设计的 AUC 为 82.63%，高于 “mean-then-std” 替代方案的 80.86%，说明保留每个 temporal step 的方差信息有助于捕捉 temporal leakage（来源：Figure 7；正文，Section 6.4）。

## 7. Query-only Inference

### 7.1 Intuition and Assumptions

Query-only Inference 是最严格且最实际的设置。攻击者没有 shadow dataset，也没有 non-member reference set，只能从 target video 自身的 query results 推断 membership。

作者的直觉是，SRF 和 TGS 的 raw signals 本身已经有判别性：member samples 应同时表现出 high reconstruction fidelity 和 high generative stability，这种组合在 non-members 中较少见。因此可直接用 unsupervised scoring 和 fusion 排序 membership likelihood。

### 7.2 Attack Implementation

Query-only attack 不做校准，也不训练 classifier（来源：Algorithm 3）。SRF 的 raw score 已经是 “越高越像 member”；TGS 原始 STGS 表示 instability，因此作者将其转换为 stability score，即 1 - STGS，使其也满足 “越高越像 member”。然后用预定义权重线性融合两个 intrinsic scores，得到 final membership score（来源：正文，Section 7.2）。

### 7.3 Experimental Setting

Query-only 使用相同的 models、datasets、proxy captions 和指标。但攻击者没有任何外部 calibration 或 training data，因此所有 member 与 non-member samples 直接用于评估。融合权重预定义，不做数据依赖调参（来源：正文，Section 7.3）。

### 7.4 Experimental Results

Query-only 结果表明，VidLeaks 在 zero-knowledge setting 下仍然有效。AnimateDiff 上达到 82.92% AUC、12.60% TPR@1%FPR、76.60% ACC；Mira 上达到 77.66% AUC、5.10% TPR@1%FPR、72.55% ACC；InstructVideo 上达到 97.01% AUC、62.28% TPR@1%FPR、91.80% ACC（来源：Table 4）。

单独看信号，SRF 在 query-only 下稳定强于 TGS，例如 AnimateDiff 上 SRF 为 81.61% AUC，而 TGS 为 71.07% AUC；InstructVideo 上 SRF 为 96.54% AUC，而 TGS 为 79.32% AUC。作者解释为 SRF 更适合作为 calibration-free indicator，而 TGS 更依赖 reference normalization。但两者融合仍在所有模型上最佳，说明它们互补性在 zero-knowledge setting 下依然存在（来源：Table 4；Figure 8）。

## 8. Ablation and Robustness Analysis

### 8.1 Effectiveness of the Top-K Strategy

作者评估 SRF 中 Top-K 策略的作用，比较 K ∈ {1,3,5}，以及 All-key 和 All-frame 两个平均化 baseline。结果显示，K=1、3、5 的性能整体稳定，而去掉 Top-K 后，All-key 和 All-frame 在所有 threat scenarios 中明显下降（来源：Figure 9）。

这支持作者的核心假设：membership signal 主要存在于少数 memorized key anchors 中，若对大量 non-memorized frames 平均，会稀释信号。作者认为小 K，例如 K=3，是鲁棒选择（来源：正文，Section 8.1）。

### 8.2 Effectiveness of the Multi-Query Strategy

TGS 依赖多次生成估计 temporal stability。作者将 query count Q 从 2 增加到 5，观察 TGS-only 和 fused VidLeaks 的 AUC。结果显示，更多 queries 带来稳定提升：在 supervised setting 中，TGS 从 Q=2 的 66.3% AUC 提升到 Q=5 的 76.8%，VidLeaks 从 89.7% 提升到 93.5%；reference-based 和 query-only 也呈单调提升，并在 Q ≥ 4 后趋于稳定（来源：Figure 10；正文，Section 8.2）。

这说明单次生成不足以可靠反映 temporal stability，而 multi-query variance 能更稳健地估计 generative stability。

### 8.3 Comparison with Alternative Temporal Signals

作者将 TGS 与两个 alternative temporal signals 比较：Subject Consistency 使用 DINO features 衡量主体外观跨帧一致性；Temporal Jitter 使用 RAFT optical flow 衡量 inter-frame pixel changes。两者都使用与 TGS 相同的 multi-query instability formulation。

结果显示 TGS 在三个 attack scenarios 上均优于替代方案。在 query-only 场景中，Temporal Jitter 只有 60.33% AUC，Subject Consistency 为 63.17% AUC，而 TGS 为 71.07% AUC；在 reference-based 场景中，Subject Consistency 为 74.19% AUC，TGS 为 82.63% AUC（来源：Table 5）。这说明 low-level pixel dynamics 太随机，subject-only consistency 又受真实运动影响；TGS 通过 holistic scene stability 捕捉更可靠的 temporal membership signal。

### 8.4 Comparison with Static Similarity Baselines

作者比较 VidLeaks 与两个从 image-based MIA 直观扩展而来的 static similarity baselines：Frame-wise CLIP Similarity，即对 generated frames 与 target video 所有帧计算 CLIP similarity 并平均；Video-level Similarity，即用 VideoCLIP embeddings 比较 target/generated videos 的整体语义相似度。

结果显示 baselines 明显较弱。Frame-wise 在 query-only 下只有 73.4% AUC，而 VidLeaks 为 82.9%；Video-level similarity 接近随机，AUC 仅 47.5% 到 57.2%（来源：Table 6）。这说明静态相似度无法处理视频记忆的 sparsity 和 temporal dynamics。

### 8.5 Impact of Caption Source and Quality

VidLeaks 默认用 proxy caption，因为现实中攻击者通常只有 target video，没有训练时 prompt。作者比较 ground-truth captions、Gemini Pro proxy captions、Doubao proxy captions，以及对 Gemini Pro 输出做 30% random word dropout 的 degraded captions。

结果显示 proxy captions 往往不降低性能，甚至优于 ground-truth captions。例如 supervised setting 中，ground-truth captions 为 89.06% AUC，Gemini Pro 为 93.46% AUC，Doubao 为 98.06% AUC；query-only 中，ground-truth 为 80.67% AUC，Gemini Pro 为 82.92% AUC，Doubao 为 85.25% AUC（来源：Table 7）。即使 30% word dropout，supervised AUC 仍有 90.34%，说明攻击对 caption degradation 有鲁棒性（来源：Table 7）。

作者推测原因是现代 captioners 生成的描述更详细，更能激活模型中被记住的 fine-grained spatial/temporal anchors；而 WebVid-10M 等数据集的 ground-truth captions 可能较短或不够描述性（来源：正文，Section 8.5）。

### 8.6 Dataset Distribution Shift Analysis

由于 members 来自 WebVid-10M 或 MiraData，non-members 来自 Panda-70M，可能存在 dataset-level distribution shift。为排除攻击只是利用数据集差异，作者训练 blind classifier：只用 raw videos 的 VideoCLIP embeddings，不使用 T2V generated outputs 或 temporal signals。

Blind classifier 的 AUC 分别为 AnimateDiff 68.39%、Mira 82.05%、InstructVideo 75.27%；但其 TPR@1%FPR 只有 3.36%、7.00%、2.38%。相比之下，VidLeaks 在 supervised setting 下对应 AUC 为 93.46%、87.45%、98.04%，TPR@1%FPR 为 49.58%、12.00%、45.00%（来源：Table 8）。更重要的是，dataset shift 最强的 Mira 并不是 VidLeaks 表现最强的模型，而 InstructVideo 和 AnimateDiff 在更小 shift 下反而泄露更严重。因此作者认为 VidLeaks 捕捉的是 T2V generative behavior 中真实的 sparse-temporal memorization，而非单纯数据集偏差（来源：Table 8；Figure 2）。

## 9. Discussion

作者总结了三点发现。第一，T2V memorization 是双重的：模型会保留 salient visual anchors，也会保留 stable temporal dynamics。第二，SRF 与 TGS 是互补而非冗余信号，融合后在不同架构、数据集和 threat models 下都增强攻击。第三，这些 memorization artifacts 强到在 query-only setting 中也可利用，说明这不是轻微统计异常，而是当前 T2V models 的实际隐私漏洞。

防御方面，作者认为缓解 sparse-temporal MIA 很困难，因为 SRF/TGS 利用的信号与 T2V 生成目标本身相关。潜在方向包括 Differential Privacy、targeted regularization，以减少 over-deterministic temporal generation 或过度 faithful reconstruction，以及训练数据过滤和去重。但这些训练期或数据期防御成本较高，可能影响生成质量。

作者还测试了 API-level perturbation defenses，即对 cfg_scale 加 ±0.5 随机扰动、对 inference_steps 加 ±1 随机扰动。结果显示防御效果有限：在 supervised settings 中 AUC 变化小于 1.5%，query-only 下仍保持 82.5% 以上 AUC（来源：Table 9）。这说明简单参数扰动不足以抑制 VidLeaks 所依赖的 sparse-temporal signals。

局限性包括：只评估了三个代表性 T2V models，尚不能覆盖快速演化的所有视频生成系统；proxy caption 策略虽有效，但不同 captioners 或 prompting strategies 对 MIA 的影响仍需更系统研究；防御方法仅做初步讨论，具体 privacy-preserving training/inference 机制仍是未来工作（来源：正文，Section 9）。

## 10. Conclusion

论文提出了首次针对 modern text-to-video models 的系统性 MIA 研究。作者识别出 T2V MIA 的两个独特挑战：content memorization 的 sparsity 与 temporal memorization 的 dynamics，并提出 VidLeaks 框架，用 SRF 检测 salient visual anchors，用 TGS 捕捉 stable temporal evolution。

实验覆盖三个 T2V models 和三种 threat models，证明当前 T2V systems 在 membership inference 下高度脆弱。尤其是在最严格的 query-only setting 中，VidLeaks 仍能在 AnimateDiff 上达到 82.92% AUC、在 InstructVideo 上达到 97.01% AUC，说明 T2V models 会通过 sparse fidelity 和 temporal dynamics 泄露显著训练成员信息（来源：Table 4）。作者认为这为视频生成系统的隐私审计提供了第一批具体证据，也凸显了针对 T2V memorization 的新防御需求。

## Ethical Considerations

作者承认该研究具有 dual-use potential，但定位为 preventive security research：提前揭示 T2V privacy vulnerabilities，使模型开发者能设计防御。涉及的主要 stakeholders 包括 T2V model developers/companies、content creators/data subjects，以及 research and policy community。

在 mitigations and responsible disclosure 上，作者说明只使用公开数据集及其许可证，不尝试识别个人或恢复视频内容；攻击只评估 training data membership，并在逐步严格的 threat models 下测试。作者提供方法细节用于科学验证，但避免发布 turnkey attack tools（来源：正文，Ethical Considerations）。

## Open Science

作者遵循 open science 原则，提供 attack pipeline 的 codebase、环境配置、公开数据获取方式和复现实验所需材料。由于 raw video data 体量大且受许可证限制，论文不直接再分发视频，而是提供 metadata 和 scripts 从原始公开来源获取。材料发布在 Zenodo repository：https://zenodo.org/records/17972831（来源：正文，Open Science）。

## Appendix A. Attack Algorithms

Appendix A 给出三类攻击的伪代码。Algorithm 1 描述 supervised inference：在 labeled shadow dataset 上提取 SRF/TGS vectors，拼接后训练 classifier，再对 target video 输出 membership probability。Algorithm 2 描述 reference-based inference：在 non-member reference set 上校准 SRF/TGS 均值和标准差，用 Z-score anomaly scores 融合得到 membership score。Algorithm 3 描述 query-only inference：只对 target video 计算 intrinsic SRF score 和 inverted TGS stability score，再用预定义权重融合（来源：Algorithm 1；Algorithm 2；Algorithm 3）。

## Appendix B. Additional Robustness Analysis

Appendix B 进一步测试 video quality perturbations，包括 H.264 compression 和 resolution reduction，例如从 1280×720 降到 480×270。VidLeaks 在这些扰动下仍保持较高 AUC：H.264 compression 下 supervised、reference-based、query-only 分别为 91.70%、85.47%、81.50%；resolution reduction 下分别为 92.52%、88.63%、82.75%；原始 VidLeaks 分别为 93.46%、88.68%、82.92%（来源：Table 10）。作者据此认为 VidLeaks 利用的是 intrinsic sparse-temporal memorization，而不是低层视觉伪影。