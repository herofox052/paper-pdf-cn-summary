## 总体概括

这篇文章研究的是 text-to-image diffusion models 的 provenance 识别：在只有 black-box query access 的情况下，判断一个目标模型是 trained from scratch，还是由已知 base model fine-tune 而来，并进一步定位其 parent model。作者提出的核心方法是用 detailed natural prompts 采样模型输出，借助 S2-CLIP 提取视觉特征，经过 Isomap 降维后计算 Jensen-Shannon divergence，再结合 z-test 做 NULL / fine-tuned 判定。实验覆盖 8 个 base models、多个 fine-tuned variants 和 6 个 in-the-wild models，整体达到很高的 attribution 准确率，并对 weight noise、adversarial perturbation 和 prompt paraphrasing 具有较强鲁棒性（来源：Section 6-8）。

## 1. Introduction

作者指出，fine-tuned text-to-image models 很容易被包装成“trained from scratch”，这会误导用户、破坏竞争，也让伦理和版权争议更难追踪。本文要解决的问题是：在不接触权重和训练数据的前提下，如何仅凭 query 结果识别模型 provenance。作者的结论是，fine-tuned models 会保留 base model 的特征空间痕迹，因此可以通过输出分布比较来做 provenance attribution。

## 2. Background and Related Work

### 2.1 Text-to-Image Models

这一节回顾了 DALLE-3、Imagen、FLUX、DeepFloyd、SD2.1、SDXL、SD3 等代表性模型，以及它们训练成本高、数据来源不透明、fine-tuning 便宜且常被滥用的现实。作者借此强调：单靠“官方声明”无法验证模型是否真的 from scratch。

### 2.2 Related Work

已有的 DNN fingerprinting、watermarking 和 model integrity verification 主要面向 classifier，依赖决策边界、白盒信息或训练数据，难以直接用于 stochastic 的生成模型。针对 generative models 的 adversarial prompt 方法也存在 transferability 差、易被 paraphrasing 绕过的问题，因此不足以可靠定位真实 base model。

## 3. Threat Model and Potential Solutions

### 3.1 Threat Model

作者设定的攻击者是一个 malicious model trainer：他有一个高质量 base model 的 white-box 权限，可以 fine-tune 它并希望隐藏来源。provenance investigator 只有黑盒查询权限，目标是判断目标模型是否来自已知 base pool，并找出其 base model。

### 3.2 Potential Solutions and Challenges

作者先测试了两类现有思路。第一类是 adversarial prompts fingerprinting，但他们发现“non-transferable” prompt 实际上会转移到其他模型，且轻量 adversarial training 和 grammar refinement 也能削弱这类 fingerprint（Figure 10）。第二类是 model integrity verification 的思路，但它最多能说明模型与某些 base 不同，无法可靠识别真正 parent；例如对 fine-tuned SD2.1 的验证会把它判成 DeepFloyd，而不是它真实的来源（正文，Section 3.2）。

## 4. Our Proposed Design

### 4.1 Theoretical Insight

作者把 provenance 问题转化为 prompt-specific output distribution comparison。Theorem 1 说明：对 perfectly trained diffusion models，输入分布与输出分布在给定 prompt 下的 Jensen-Shannon divergence 相等，因此黑盒输出比较是合理的。Corollary 1 表明，prompt 条件分布的方差越小，模型间距离越容易拉开，所以 detailed natural prompts 比短 prompt 更适合 provenance。Theorem 2 进一步说明：如果 MAF 是从 MA fine-tune 而来，那么 Dist(MAF, MA | p) 近似为 0，而对其他 base MB 的距离接近 Dist(MA, MB | p)，因此可以据此定位 parent。

## 5. Implementing a Provenance System

### 5.1 Overview

系统分三步：先构建 test prompts，再计算 target model 与各候选 base model 的距离，最后用 hypothesis testing 判定 NULL 还是某个已知 base model。作者还会先清理 base pool，把强相关模型去掉；例如 SD2.0 因与 SD2.1 高相关而被排除。

### 5.2 Curating Provenance Test Prompts

test prompts 来自 LAION-Aesthetic 的 23K+ 高频对象列表，再由 GPT-4 把短 caption 扩写成 detail-rich 的自然描述。这样的 prompt 在所有 base models 上都能生成高质量、稳定的图像，像 Figure 2 中的 cake 和 sofa；短 prompt 则因为输出方差太大，不利于 provenance。

### 5.3 Computing Model Distance

每个模型对同一 prompt 生成 k 张图，作者用 S2-CLIP 把图像映射到 feature embeddings，再用 Isomap 降到 d=10 维后计算 Jensen-Shannon divergence。S2-CLIP 比 CLIP 更能保留 multi-scale 结构，而 k 最终设为 100，因为 Figure 12 显示距离在此后趋于稳定，true base 和 next closest candidate 的间隔也足够清晰。

### 5.4 Provenance via Hypothesis Testing

系统用 z-test 为每个 prompt 预先计算 NULL threshold：Tnull(p)=μp+τ·σp，论文在 5% false positive 设定下取 τ=-1.64。若所有候选 base 的距离都高于阈值，则判为 NULL；否则取距离最小者作为 provenance 结果。

## 6. Experimental Evaluation

### 6.1 Experimental Setup

实验覆盖 8 个 base models：SD2.1、DeepFloyd IF、SDXL、Kolors、PixArt-Σ、Hunyuan-DiT、FLUX 和 Sana，横跨 latent diffusion、pixel-based diffusion 和 DiT。fine-tuning 数据使用 LAION-Aesthetic 和 PCB，规模从 100k 到 500k 不等；每个 prompt 重复 30 次测试，每次生成 100 张图，整体结果在 30 次重复中保持 100% accuracy、0 std（来源：Section 6.1）。计算开销也较轻：A100 上生成 100 张图约 5 到 45 分钟，特征提取约 3 秒，距离计算约 2 分钟（来源：Section 6.1）。

### 6.2 Effectiveness of Model Distance Metric

Figure 4 显示，8 个 base models 的两两距离都在 2.74 到 10.93 之间，说明该距离度量能稳定分离不同 base。最接近的一对是 SD2.1 与 SDXL（2.74），作者认为这与它们的 architecture 相近有关；Hunyuan-DiT 与 SDXL 也相对接近，因为它们共享 image decoder（来源：Figure 4）。

### 6.3 Provenance Accuracy

作者在五类场景下验证：同分布 fine-tune、异分布 PCB fine-tune、不同 epochs / 数据量 / learning rate、LoRA fine-tuning，以及 train-from-scratch。Table 1 中，SD2.1 fine-tuned on PCB 时到真 base 的距离只有 0.42±0.09，而到 Hunyuan 是 3.18±0.59、到 FLUX 是 4.15±0.68；FLUX fine-tuned on PCB 时到 FLUX 只有 0.37±0.08。若把 SD2.1 从 pool 中移除，Tnull=1.59，而目标 SD2.1 的最小距离仍是 3.12，于是被正确判为 NULL（来源：Table 1，Section 6.3）。Figure 5 和 Table 4 还表明，dataset size、epochs 和 learning rate 的变化只会轻微影响距离，fine-tuned models 始终紧贴 base model。

### 6.4 Comparison to Baseline Designs

FID 不适合 provenance，因为它只能看粗粒度分布，无法区分 base model 和其 fine-tuned versions。CLIP 能用，但 S2-CLIP 更强：在 SD2.1 with 100K PCB 上，真 base 距离为 0.42，而 CLIP 下对应是 0.76；S2-CLIP 让真 base 与 next best candidate 的 separation margin 更大，约为 CLIP 的 8x 对 5x（来源：Table 5）。Figure 11 也说明，简单短 prompt 产生的图像变化太大，远不如 detailed prompts 稳定。

### 6.5 Impact of Test Prompt Choices

作者用 sofa、cake、camp、blazer、bassinet 五个对象测试，频率排名从 #109 到 #10800 不等。Table 2 显示，五个 prompt 都能正确识别 SD2.1 作为 base，但越冷门的对象，和 next closest candidate 的间隔越小；即便 cake 在 PCB 中本身也有 288 个样本，系统仍能稳健定位到 SD2.1（来源：Table 2）。

## 7. Countermeasures

### 7.1 Modifying Model Internals

最直接的规避方式是把模型本身改得足够不像原 base。作者测试了对权重加 gaussian noise 再 fine-tune：只有当噪声到 σ≥0.016 时，距离才可能跨过 null threshold，但图像质量会明显恶化，实践上不可用（来源：Figure 6、Figure 9）。

### 7.2 Tampering with Provenance Queries

如果不改模型，就只能改输入或输出。作者用 Llama3.1 做 prompt paraphrasing，即使 temperature=1.0，距离也只从 0.42 增到 0.59，仍远低于 sofa 的 null threshold 2.82（来源：正文，Section 7.2）。对图像输出做 adversarial perturbation 也不够，Figure 7 显示即便到高 budget ε=64/255 仍无法稳定误导系统；Figure 8 进一步说明，只要没拦住所有 provenance queries，混合少量未扰动输出后攻击效果就会快速下降。

### 7.3 Real World Considerations

作者强调，provenance queries 很难靠“重复查询”识别，因为正常用户也常重复生成同一 prompt，而且 investigator 还能把查询分散到不同时间、账号和 IP。真正有效的在线防护只能靠识别并扰动可疑 provenance queries，但这又会伤害正常用户体验，因此现实中很难大规模部署。

## 8. Model Provenance in the Wild

作者在 HuggingFace 和 CivitAI 上测试了 6 个公开模型：FFUSION、Waifu-Diffusers、bigASPv2、CiroN2022toyface、FluxSuperReaslismLoRA 和 CogView3。Table 3 显示，FFUSION 和 Waifu-Diffusers 被识别为 SD2.1 fine-tunes，CiroN2022toyface 为 SDXL LoRA，FluxSuperReaslismLoRA 为 FLUX LoRA；bigASPv2 被识别为 fine-tuned 模型，但 parent 在 SDXL 和 PixArt-Σ 之间不够唯一；CogView3 则被正确判为 trained from scratch，因为它对所有 base models 的距离都高于 NULL threshold（来源：Table 3）。

## 9. Conclusion

作者的结论是：仅靠 black-box queries，就可以通过 prompt-specific output distributions 来估计 diffusion models 的 feature-space similarity，从而做 provenance attribution。论文还指出，未来可以进一步研究更强的 fine-tuning 方法、共享 architecture 组件和重叠 training data 对距离度量的影响，并把方法扩展到其他 generative model architectures。

## Ethical Considerations

作者把这套系统定位为监管、取证和内部审计工具，而不是单独的 definitive proof。论文也承认，provenance 结果可能被滥用于推测模型弱点，但攻击 transferability 是否真的成立仍不确定；同时，作者提醒其结论应与后续法律或技术取证配合使用，而不是孤立下结论。

## Open Science

作者公开了完整实现，包括 image generation、model distance computation 和 statistical testing，代码托管在 Zenodo 上。这样做的目的是让 provenance 方法可复现、可审计。

## A. Appendix

### A.1 Proof of Theorem 1

在 perfect diffusion model 和 Gaussian 假设下，作者证明了 prompt 下的输入分布与输出分布可以等价，因此比较输出分布的 Jensen-Shannon divergence 是合理的。这个证明支撑了全文用黑盒图像输出做 provenance 的基本前提。

### A.2 Proof of Corollary 1

作者进一步推导出，在相同方差的 Gaussian 假设下，两个 base models 的距离会随着方差增大而减小，形式上可写成与 $(\mu_A-\mu_B)^2 / (8\sigma^2)$ 成反比。这解释了为什么越 detailed、越自然的 prompt 越适合做 provenance。

### A.3 Proof of Theorem 2

证明部分把 fine-tuned model 建模成 base distribution 与少量 fine-tuning data 的 mixture，并在 $w \to 0$ 时得到 Dist(MAF, MA | p) 趋近于 0，而对其他 base 的距离接近 base-to-base distance。也就是说，只要 fine-tuning 没有显著改写原 feature space，parent attribution 就应该稳定成立。

### A.4 Detailed prompts

附录给出了若干具体 test prompt 模板，例如 bassinet、cake、camp、blazer，都采用“真实、细节丰富、场景明确”的写法。它们的共同作用是把输出限制在较窄、可比较的语义区域里。

### A.5 Fine-tuning Setup

SD2.1 的 fine-tuning 使用默认 learning rate 1e-4，并在 100k 到 500k images、不同 epochs 下变化；还测试了 1e-5 和 1e-6。FLUX 则使用推荐的 1e-6，因为更高 learning rate 会显著损害 image quality（来源：A.5）。