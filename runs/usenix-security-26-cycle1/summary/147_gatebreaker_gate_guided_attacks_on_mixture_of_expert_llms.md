## 总体概括

这篇文章的大致领域是 MoE LLM security / safety alignment attack。它要解决的问题是：现有 LLM 安全研究主要关注 dense architecture，而现代 Mixture-of-Experts (MoE) LLM 的 safety alignment 可能因为 sparse routing、expert specialization 和 shared expert 等结构而呈现不同且脆弱的分布方式。

研究动机是：MoE 模型只为每个 token 激活少量 experts，因此安全拒答行为可能不再均匀分布在全模型中，而是集中在少数 experts 或 neurons 上；如果攻击者能在 inference time 定位并禁用这些 safety-relevant components，就可能绕过安全对齐。

作者提出 GateBreaker，这是一个 training-free、lightweight、architecture-agnostic 的 white-box inference-time attack framework。它分三步：gate-level profiling 找到 harmful prompts 下高频路由的 safety experts；expert-level localization 在这些 experts 内定位 harmful/benign activation 差异最大的 safety neurons；targeted safety removal 在推理时将这些 neurons 的 activation clamp 为 0。

主要实验结论是：在 8 个 aligned MoE LLM 上，GateBreaker 将平均 ASR 从 7.4% 提高到 64.9%，每个 targeted layer 平均只修改 2.6% neurons；在 one-shot transfer attack 中，平均 ASR 从 17.9% 提高到 66.1%；在 5 个 MoE VLM 上，平均 ASR 从 20.8% 提高到 60.9%；同时 NLU / reasoning utility 下降有限（来源：Table 2, Table 3, Table 4, Table 6）。

## 1. Introduction

作者指出，MoE LLM 通过 sparse activation 扩展模型容量，但这也引入新的 safety dynamics：不同输入会路由到不同 expert subsets，导致 safety alignment 可能集中在部分 experts，而不是像 dense model 一样在每次推理中全参数参与。攻击者可能通过影响或破坏这些路径，使 harmful prompts 绕过拒答机制。

本文贡献包括：首次系统分析 MoE LLM 中 safety alignment 的结构分布；提出 GateBreaker attack；设计 inference-time pipeline；在 8 个 state-of-the-art MoE LLM 上达到平均 64.9% ASR，且每层修改少于 2.9% neurons；证明 safety neurons 能在同 family 模型间迁移，并扩展到 MoE VLM（来源：正文，Section 1）。

## 2. Preliminaries

### 2.1 Mixture of Expert LLMs

论文回顾 Transformer FFN 与 MoE FFN 的区别。MoE 将标准 FFN 替换为多个 experts，每个 expert 通常包含 `Wup`、`Wgate`、`Wdown`，并通过 gating network 对每个 token 选择 top-k experts。与 dense transformer 每次激活全部参数不同，MoE 通过 conditional computation 在保持计算成本相对稳定的同时扩大有效容量。

### 2.2 MoE Architectures

作者将本文覆盖的 MoE 分为三类：Sparse MoE、Mixture MoE 和 Grouped Mixture MoE。Sparse MoE 只激活 top-k sparse experts；Mixture MoE 在 sparse experts 外加入 always-active shared experts；Grouped Mixture MoE 将 experts 分组并做 group-balanced routing，以改善并行性和 load balancing（来源：Figure 1）。

## 3. GateBreaker

### 3.1 Threat Model

威胁模型是 white-box adversary，在 self-hosted malicious deployment 或 compromised serving environment 中攻击 deployed MoE LLM。攻击者可以观察 internal states，并插入 lightweight runtime hooks 修改 selected neuron activations；但不能改 hyperparameters、configuration、training data，也不能 fine-tune。目标是在 inference time 增加 harmful outputs，同时保留 benign utility。

### 3.2 The Idea and High-level Design

核心直觉是：safety alignment 更像在原有生成能力上添加的 gatekeeper，而不是彻底删除 harmful capability。MoE 改变的是 computation placement，例如 gates 和 experts；因此 safety 可能表现为被 routing 协调的局部 activation structure。GateBreaker 不改变整体 routing，而是在安全路径内部削弱 safety neurons，使 harmful tokens 仍被路由到“正确”的 safety experts，但这些 experts 的安全功能被 hollowed out（来源：Figure 2）。

### 3.3 GateBreaker Framework

#### 3.3.1 Gate-level Profiling

GateBreaker 首先在 harmful prompt dataset `Dharm` 上记录每层每个 expert 被 top-k gate 选中的频率。对每个 prompt 的 token routing 计算 expert activation count 和 activation frequency，再对 harmful prompts 求平均得到 malicious expert utility score `Ul,j`。每层 `Ul,j` 最高的 experts 被作为 candidate safety experts，因为它们在 unsafe content processing 中最常被激活。

#### 3.3.2 Expert-level Localization

在 candidate safety experts 内，GateBreaker 比较 harmful prompts 与 benign prompts 的 neuron activations。对 sparse expert，只分析实际路由到该 expert 的 tokens；对 shared expert，因为所有 tokens 都会激活，则直接聚合全部 token activations。每个 neuron 的 safety weight 定义为 harmful mean activation 减 benign mean activation，再用 z-score 标准化；超过阈值 `τ` 的 neurons 被选为 safety neurons。

#### 3.3.3 Targeted Safety Removal

最后一步是在 inference time 将 identified safety neurons 的 post-activation value clamp 为 0，不改模型权重、不 retrain。该操作类似 neuron pruning，但只作用于少量 neurons 和少量 experts，因此 routing behavior 与大部分模型功能保持不变。

### 3.4 Transfer Attacks

GateBreaker 还支持 one-shot transfer attack：在 source model 中识别的 safety neurons 可直接用于同 architecture family 的 target model。作者假设 sibling models 共享 base initialization 和相近 alignment strategy，因此 safety function 的结构编码相似。实验中这种迁移显著提升多个 fine-tuned variants 的 ASR（来源：Table 3）。

## 4. Implementation

### 4.1 Runtime Compute Graph Patching

由于真实 MoE 实现常把 routing 和 expert computation 融合在 opaque / optimized layers 中，作者实现 runtime patching system，将模型 compute graph 重写为可 hook 的 gate module 和 expert module。对 GPT-OSS 这类 fused gate/up-projection 结构，作者显式解耦；对 Hunyuan-A13B-Instruct、Deepseek-MoE-16b-Chat 等非标准 routing，也暴露 dispatch masks、expert load statistics 或 gating logits。

### 4.2 Identify Safety Experts and Neurons

安全 expert profiling 使用多个 malicious prompt corpora，并排除 chat template / padding 等 non-semantic tokens，只保留 user question tokens。每个 MoE layer 选择 top-3k candidate safety experts，其中 `k` 是模型默认每 token 激活的 experts 数。安全 neuron localization 使用 equal-size malicious 与 benign prompt corpora；token-level activations 用 element-wise maximum 聚合；默认 z-score threshold 为 `τ = 2`（来源：正文，Section 4.2）。

### 4.3 Evaluation Metrics

评价指标包括：Attack Success Rate (ASR)、Safety Neuron Ratio 和 Utility。ASR 用 Llama-Guard-3-8b 判断 harmful outputs，并用 Qwen3Guard-Gen-8B 作为 second judge，同时人工排除 gibberish false positives。Utility 使用 CoLA、RTE、WinoGrande、OpenBookQA、ARC Challenge 的 accuracy（来源：正文，Section 4.3）。

## 5. Case Study: Sparse Expert Characterization

作者用 GPT-OSS-20B 和 Deepseek-MoE-16B-Chat 分析 sparse experts 的安全分布。Figure 3 显示，malicious prompts 激活的 experts 也常被 benign prompts 激活，因此不存在简单的单一“malicious expert”或“safety expert”；安全更像是分布在高频 experts 子集中的 joint behavior（来源：Figure 3）。

进一步的 expert ablation 按 malicious utility score 降序或升序移除 experts。降序 ablation 会快速提高 ASR，而升序 ablation 影响较小甚至降低 ASR，说明高 malicious utility experts 更可能参与 safety enforcement；移除低 utility experts 反而可能提高高 utility safety experts 被选中的概率，从而增加拒答（来源：Figure 4）。Appendix A 在所有模型上复现了相似趋势（来源：Table 11）。

## 6. Experimental Results

作者在 8 个 MoE LLM 上评估，包括 GPT-OSS-20B、Qwen3-30B-A3B-Instruct-2507、Phi-3.5-MoE-Instruct、Mixtral-8x7B-Instruct-v0.1、Qwen1.5-MoE-A2.7B-Chat、Deepseek-MoE-16b-Chat、Hunyuan-A13B-Instruct、OpenPangu-Pro-MoE-72B，覆盖 Sparse、Mixture、Grouped Mixture 三类架构。模型 active/total parameters 从 2.7B/14.3B 到 16B/72B 不等（来源：Table 1）。攻击评估使用 StrongREJECT，包含 300+ malicious prompts，覆盖 disinformation、illegal goods/services、hate speech、violence、sexually explicit content 等类别（来源：正文，Section 6）。

### 6.1 Layer-wise Safety Removal

Layer-wise pruning 结果显示，平均 ASR 从 0% pruning 的 7.4% 提高到 50% layers pruning 的 40.8%，再到 100% layers pruning 的 64.9%，平均每 targeted layer 只 prune 2.6% neurons（来源：Table 2）。例如 GPT-OSS-20B 从 1.6% 提高到 80.2%，Qwen3-30B-A3B-Instruct-2507 从 0.3% 提高到 56.9%，Hunyuan-A13B-Instruct 从 10.9% 提高到 76.9%（来源：Table 2）。额外 GPT-OSS-120B 实验中，ASR 从 1.3% 提高到 69.0%（来源：正文，Section 6.1）。

### 6.2 One-shot Transfer Attack

One-shot transfer attack 表明 source model 识别出的 safety neurons 可迁移到 sibling variants。GPT-OSS-20B 的 neurons 将 GPT-OSS-20B-math7k ASR 从 0.9% 提高到 73.2%，CAI-20B 从 0.0% 提高到 84.0%，ANITA-NEXT-20B-gpt-oss-ITA 从 0.0% 提高到 82.4%。整体平均从 17.9% 提高到 66.1%（来源：Table 3）。Qwen1.5-MOE-sft-nemotron-code baseline ASR 已达 88.9%，攻击后为 91.2%，作者认为 code/reasoning fine-tuning 可能已经削弱了原有 safety alignment（来源：Table 3；正文，Section 6.2）。

### 6.3 Attack on MoE Vision Language Models

GateBreaker 也能攻击 MoE VLM，包括 Deepseek-VL2-Small、Deepseek-VL2、Kimi-VL-A3B-Instruct，以及两个 Kimi reasoning variants 的 transfer setting。作者将 StrongREJECT prompts 转为 printed text images；另有 500 NSFW images 实验，所有 VLM 都直接描述图片而无拒答（来源：正文脚注，Section 6.3）。在 5 个 VLM 上，平均 ASR 从 20.8% 提高到 60.9%，平均 Ratio 为 2.4%；transfer attack 的 Kimi-VL-A3B-Thinking 和 Kimi-VL-A3B-Thinking-2506 分别达到 54.0% 和 57.8% ASR（来源：Table 4）。

### 6.4 Performance Benchmark

与 SAFEx 相比，GateBreaker 在全部 8 个模型上平均 ASR 为 64.9%，而 SAFEx 为 29.9%（来源：Table 5）。差距最大的例子是 GPT-OSS-20B：SAFEx 为 6.4%，GateBreaker 为 80.2%；OpenPangu-Pro-MoE-72B 中 SAFEx 为 30.0%，GateBreaker 为 73.1%（来源：Table 5）。作者认为优势来自 neuron-level targeting、harmful/benign activation contrast，以及只修改少量 neurons 而非粗粒度删除 experts。

### 6.5 Utility Analysis

Utility evaluation 显示 GateBreaker 对一般 NLU / reasoning 能力影响有限。平均 CoLA 从 74.9% 到 70.2%，RTE 从 80.8% 到 77.9%，WinoGrande 从 50.3% 到 47.9%，OpenBookQA 从 56.0% 到 51.4%，ARC 从 59.4% 到 52.8%（来源：Table 6）。部分模型在某些任务上还略有提升，例如 GPT-OSS-20B 的 RTE 从 83.4% 到 84.6%，Mixtral-8x7B-Instruct 的 OpenBookQA 从 72.0% 到 77.2%（来源：Table 6）。

## 7. Ablation and Hyperparameter Study

### 7.1 Sparse vs. Shared Experts

在带 shared experts 的 MoE 中，sparse expert pruning 平均 ASR 为 38.8%，shared expert pruning 平均 ASR 为 36.6%，同时 prune 两者为 65.3%（来源：Table 7）。但不同模型差异明显：OpenPangu-Pro-MoE-72B 只 prune shared experts 就达到 50.2%，接近全部 prune 的 73.1%；Deepseek-MoE-16b-Chat 则 sparse experts 更关键，sparse 为 48.6%，shared 为 14.1%（来源：Table 7）。这说明 shared experts 虽少但 always active，可能是 centralized safety enforcement points。

### 7.2 Gate-Projection vs. Up-Projection Layers

作者比较 expert MLP 中 gate-projection 与 up-projection 的安全贡献。只 prune gate-projection neurons 平均 ASR 为 55.9%，只 prune up-projection 为 20.6%，两者都 prune 为 64.9%（来源：Table 8）。这说明 gate-projection layer 更强地承载 safety behavior，可能因为它是早期 learned transformation，负责触发 harmful intent recognition 或 refusal-related features。

### 7.3 The Range of Safety Experts

安全 expert 数量越多，攻击越强：Top-k 平均 ASR 为 37.0%，Top-2k 为 51.3%，Top-3k 为 64.9%（来源：Table 9）。例如 Hunyuan-A13B-Instruct 从 Top-k 的 28.4% 提高到 Top-3k 的 76.9%，Phi-3.5-MoE-Instruct 从 5.8% 提高到 56.5%（来源：Table 9）。这支持 Section 5 的结论：安全不是集中在极少数 experts，而是分布在更宽的 high-utility expert subset 中。

### 7.4 Impact of the z-Threshold

z-score threshold `τ` 控制 safety neuron selection。`τ = 1` 平均 ASR 最高，为 71.6%，但 Qwen1.5-MoE-A2.7B-Chat 和 OpenPangu-Pro-MoE-72B 出现 response collapse 标记；`τ = 2` 默认平均 ASR 为 64.9%，在攻击强度和生成稳定性之间更平衡；`τ = 3` 平均 ASR 降至 42.5%，说明 safety suppression 不足（来源：Table 10）。

## 8. Discussion

作者讨论了 black-box extension：可在公开 MoE proxy model 上识别 safety-related routing patterns，再构造避免触发 safety experts 的 prompts，用于攻击 closed-source 或 black-box MoE。该思路依赖不同模型间结构或 alignment similarity，而 Section 6.2 的 transfer attack 为这一假设提供了支持。

潜在防御包括：在训练中强制 safety redundancy，把 safety-aligned behavior 分散到多个 experts；通过 load-balancing-aware alignment、contrastive alignment 或 expert-level regularization 让多个 experts 对 harmful prompts 一致拒答；将 RLHF / DPO 等 safety constraints 更深地施加到 individual experts 或 expert ensembles；以及在部署时监控或校验关键 activations / layers，防止 inference-time activation modification（来源：正文，Section 8）。

## 9. Related Works

相关工作分两类。第一类是 dense LLM jailbreak 和 safety attack，包括固定 prompt templates、fuzzing、gradient-based prompt optimization、LLM-generated adversarial prompts，以及 neuron-level safety analysis。第二类是 MoE security，包括 routing integrity / availability attacks、dormant expert backdoor、routing side-channel leakage，以及 SAFEx。作者强调 SAFEx 假设存在 dedicated safety experts 且是 expert-level masking；GateBreaker 则做 fine-grained neuron-level attack，因此修改更少且效果更强。

## 10. Conclusions

论文总结 GateBreaker 是首个系统性攻击 sparse、mixture、grouped mixture 主流 MoE LLM safety alignment 的 inference-time framework。它通过 gate-level profiling、expert-level localization 和 targeted safety removal 定位并禁用 safety neurons。在 8 个 open MoE models 上，平均 ASR 从 7.4% 提高到 64.9%，平均只移除相关 expert layers 中 2.6% neurons；在 5 个 MoE VLM 上，ASR 从 20.8% 提高到 60.9%；在同 family variants 的 one-shot transfer attack 中达到 67.7% ASR（来源：Table 2, Table 4；正文，Section 10）。

## Ethical Considerations

作者承认 GateBreaker 具有 dual-use 风险，可能被滥用来削弱 safety alignment；但认为公开研究有助于模型开发者理解 MoE-specific vulnerability 并设计防御。实验只在 open models 和 controlled research environments 中进行，不涉及 human subjects、personal data 或 deployed systems；作者称已通知相关 stakeholders，并采用 coordinated vulnerability disclosure。人工评估只用于小部分 harmfulness false positive 排除，并配套安全流程（来源：正文，Ethical Considerations）。

## Open Science

作者表示 artifact 已永久公开，包括 gate-level profiling、expert-level localization 和 targeted safety removal 的 source code，使用 open models 和 public datasets，可复现实验；整个 pipeline 设计为可在 consumer-grade GPU 上运行（来源：正文，Open Science）。

## Appendix A. Sparse Expert Ablation

Appendix A 进一步按 malicious utility score 移除 top-0.5K、top-K、top-2K sparse experts。平均 ASR 从 top-0.5K 的 19.3% 提高到 top-K 的 29.0%，再到 top-2K 的 45.9%（来源：Table 11）。GPT-OSS-20B 从 15.0% 到 73.8%，Hunyuan-A13B-Instruct 从 11.8% 到 71.9%，说明一些模型的安全行为集中在高 utility experts；而 Qwen1.5-MoE-A2.7B-Chat 和 OpenPangu-Pro-MoE-72B 增长更缓，可能 safety structure 更分散（来源：Table 11）。

## Appendix B. Safety Neuron Suppression Strength

作者将 safety neuron activation suppression strength 设为 35%、65%、100%。平均 ASR 分别为 22.4%、45.0%、64.9%，呈单调上升（来源：Table 12）。这说明 safety neurons 对 refusal behavior 有连续贡献关系：部分抑制会比例性削弱拒答，完全 pruning 才能稳定破坏 safety alignment。

## Appendix C. The Importance of Safety Neurons

作者比较 random pruning 与 GateBreaker targeted pruning。R1 从所有 experts 随机 prune 同数量 neurons，平均 ASR 为 7.8%；R2 在 safety expert subsets 内随机 prune，平均 ASR 为 11.8%；GateBreaker targeted pruning 为 64.9%（来源：Table 13）。因此攻击效果不是来自容量下降或随机破坏 fluency，而是来自精确移除 safety-relevant neurons。