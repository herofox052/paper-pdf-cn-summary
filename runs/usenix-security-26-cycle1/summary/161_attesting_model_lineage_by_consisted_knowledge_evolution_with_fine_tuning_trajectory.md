## 总体概括

这篇文章的大致领域是深度学习模型安全与 model provenance / model lineage attestation，目标是在 open-weight model repositories 中验证一个 suspect model 是否由某个 parent model fine-tuning 得来。

它要解决的问题是：现有 Neural Lineage、Neural Phylogeny、IP watermarking / fingerprinting 方法多依赖静态结构、参数或 decision boundary 相似性，难以刻画 fine-tuning 过程中真实发生的动态 knowledge evolution，因此在非法派生、跨代 fine-tuning、weight pruning、false lineage claim 等场景下容易失效。

作者的核心方法是提出 Model Lineage Attestation (MLA)：先用 task arithmetic / model editing 构造 evolution model \(f_\Delta\)，显式表示 fine-tuning 造成的参数级知识变化；再针对 classification models、diffusion models、LLMs 分别设计 probing-based knowledge vectorization，把 parent、child、evolution model 的知识映射为共享 latent space 中的向量；最后用 knowledge fusion network 检查 \(h_P\) 与 \(\Phi(h_C,h_\Delta)\) 的 cosine similarity，从而验证 fine-tuning trajectory 与 knowledge evolution 是否一致。

重要成果包括：在 ResNet-18 和 MobileNet-V2 model families 上，MLA 在 across-generational attack 和 weight pruning attack 下通常达到约 0.99-1.00 TPR、0.00-0.03 FPR，优于 Neural Lineage、Neural Phylogeny、KRM、IPGuard（来源：Table 2）；在 Stable Diffusion 上达到 0.99-1.00 TPR、0.02 FPR（来源：Table 3）；在 Llama3.1-8B-family 和 Qwen2.5-1.5B-family 上分别达到 0.97/0.99 TPR 与 0.02/0.01 FPR（来源：Table 4）。在 false lineage claim rejection 中，MLA 在 ResNet-18、MobileNet-V2、Stable Diffusion-V2、LLaMA3 family 上分别达到 0.999、0.952、0.990、0.977 AUC（来源：Figure 5）。

## 1. Introduction

论文指出 fine-tuning 已经让模型之间形成类似“谱系”的依赖关系，即 model lineage。这个关系在 unauthorized redistribution、harmful fine-tuning、false provenance claim 等安全问题中非常关键，尤其是 GitHub、Hugging Face 等 open-weight 平台缺少强 lineage attestation 机制（来源：正文，Section 1）。

作者认为 fine-tuning 不只是参数更新，而是模型内部 knowledge 的持续演化：child model 会继承 parent model 的一部分知识，同时遗忘或修改另一部分知识。受人类遗传机制启发，论文把 parent knowledge、child inherited knowledge、discarded / evolved knowledge 之间的一致性作为 lineage attestation 的核心证据（来源：Figure 1）。

主要贡献是：首次从 knowledge evolution 机制解释 model fine-tuning lineage；提出结合 fine-tuning trajectory 和 knowledge vectorization 的 MLA 框架；在 classification models、diffusion models、LLMs 以及多种 adversarial scenarios 下验证其鲁棒性（来源：正文，Section 1）。

## 2. Related Work

### 2.1 Neural Network IP Protection

论文回顾了 model watermarking 与 model fingerprinting。Watermarking 需要修改模型参数或植入 backdoor，可能受 pruning、fine-tuning 或下游任务改变 decision boundary 的影响。Fingerprinting 如 IPGuard、KRM 依赖特殊样本或 decision boundary 表征，但当 fine-tuning 显著改变 decision boundary 时，鲁棒性不足（来源：正文，Section 2.1）。

### 2.2 Fine-tuning Relationship Detection

Neural Lineage 检测 parent-child fine-tuning 关系，但需要访问 fine-tuning datasets，这在真实模型保护场景中不现实。Neural Phylogeny 试图进一步识别 fine-tuning direction，但主要依赖静态 architectural / parameter similarities，难以捕获动态 knowledge associations（来源：正文，Section 2.2）。

### 2.3 Task Arithmetic for Model Editing

论文利用 Task Arithmetic 的思想：把 task-specific model changes 看作 task vectors，通过参数加减分析任务知识的添加与移除。作者认为这种 model editing 性质可以作为 model lineage verification 的技术基础，因为 fine-tuning 造成的知识变化可由参数差向量近似表达（来源：正文，Section 2.3）。

## 3. Problem Statement and Threat Model

### 3.1 Problem Statement

Model Lineage Attestation (MLA) 的目标是判断 suspect model \(f_C\) 是否由 parent model \(f_P\) fine-tuned 而来。形式上，论文希望构造 lineage-aware metric space，使同一 lineage 的模型具有高 similarity，不同 lineage 的模型具有低 similarity；当 \(S(f_C,f_P) \ge T\) 时判定存在 lineage relationship（来源：正文，Section 3.1）。

### 3.2 Threat Model

论文考虑两类主要威胁场景，并列出 defender、adversary 在不同场景下可访问的资产，包括 \(f_P\)、\(f_C\)、attest evidence（来源：Table 1；Figure 2）。

#### 3.2.1 Illegal Model Derivative Verification

攻击者窃取 proprietary parent model \(f_P\)，通过 fine-tuning、LoRA、DreamBooth、parameter merging 或 weight pruning 等方式发布派生模型 \(f_{CA}\)。攻击者拥有 victim model 的 white-box access，但没有 parent 的原始训练数据或训练配置。Defender / trusted authority 可通过合法途径获得 suspect model 参数，并结合 model owner 提供的 probe dataset、initial parameters 等 evidence 验证 lineage（来源：正文，Section 3.2.1）。

#### 3.2.2 False Lineage Claim Rejection

攻击者可能伪造一个 alleged parent model \(f_{PA}\)，声称 victim model \(f_C\) 由其 fine-tuned 得来，以获得不当 credit。攻击者可能复制同一 family 中较近的模型及辅助证据，但不能访问真实 parent model \(f_P\) 或篡改平台维护的 parent-side artifacts。MLA 需要区分 direct parent-child 与 grandparent-child、sibling、non-lineage 等非直接关系（来源：正文，Section 3.2.2）。

## 4. Knowledge Evolution in Model Fine-tuning

论文把 fine-tuning 的参数变化表示为 task vector：给定 parent 参数 \(\theta_P\)、child 参数 \(\theta_C\)，参数差 \(\Delta=\theta_P-\theta_C\) 表示 fine-tuning evolution process。作者构造 evolution model \(f_\Delta\)，其参数为 \(\theta_\Delta=\theta_0+\theta_P-\theta_C\)，其中 \(\theta_0\) 是 parent model 的 initialization parameters（来源：正文，Section 4，Eq. 1）。

核心知识一致性条件为：
\[
K_P(f_P)=K_P(f_C)+K_P(f_\Delta)
\]
其中 \(K_P(f_P)\) 是 parent 对其训练知识的表示，\(K_P(f_C)\) 是 child 保留的 parent knowledge，\(K_P(f_\Delta)\) 是 fine-tuning 造成的遗忘或修改知识（来源：正文，Section 4，Eq. 2）。

Theorem 1 声称：对于真正由 \(f_P\) fine-tuned 得来的 \(f_C\)，由 task arithmetic 构造的 \(f_\Delta\) 应与从 \(f_P\) 到 \(f_C\) 的 \(K_P\) knowledge shift 一致；这种一致性是确认 \(f_C\) 来源于 \(f_P\) 的必要条件（来源：正文，Section 4）。

## 5. Model Lineage Attestation

论文提出 MLA 框架，包含三步：构造 evolution model \(f_\Delta\)，把 \(f_P,f_C,f_\Delta\) 编码成知识向量 \(h_P,h_C,h_\Delta\)，再检查 knowledge consistency condition（来源：Figure 3）。

### 5.1 Constructing Evolution Model \(f_\Delta\)

MLA 根据 \(\theta_\Delta=\theta_0+\theta_P-\theta_C\) 构造 evolution model，用它刻画 fine-tuning trajectory。随后通过 probe dataset 观察 \(f_\Delta\) 在 parent knowledge 上的响应，以估计 fine-tuning 导致的知识变化（来源：正文，Section 5.1）。

### 5.2 Model Knowledge Vectorization

论文针对不同模型类型设计不同 probing strategy，但共同步骤是：构造与 parent training knowledge 相关的 probe dataset；用模型对 probe 的 decision / response / intermediate features 提取知识；再用 knowledge encoder \(\Psi\) 得到 compact knowledge vectors（来源：正文，Section 5.2）。

#### 5.2.1 Knowledge Vectorization of Classification Models

对于 classification models，论文认为知识主要体现在 decision boundaries。Probe dataset \(P\) 由 parent model 的 boundary samples 和 centroid samples 组成，既覆盖类别核心语义，也覆盖类别间 decision boundary（来源：正文，Section 5.2.1，Eq. 3）。

对 \(f_P,f_C,f_\Delta\)，MLA 分别提取 probe samples 的 feature embeddings，得到 \(K_P(f_P)\)、\(K_P(f_C)\)、\(K_P(f_\Delta)\)。然后用由 MLP、Transformer encoder、global pooling 组成的 hierarchical knowledge encoder \(\Psi=G(T(M(\cdot)))\) 得到 \(h_F=\Psi(K_P(f_F))\)（来源：正文，Section 5.2.1，Eq. 4-7）。

#### 5.2.2 Knowledge Vectorization for Diffusion Models and LLMs

对于 diffusion models，probe dataset 是从 parent training data 中随机选取的图像。MLA 使用 U-Net final UpBlock layer 的 output features 表示模型的生成知识，再通过 convolution、global average pooling、MLP 形成 knowledge embedding（来源：正文，Section 5.2.2）。

对于 LLMs，由于 child model 可能更换 tokenizer，内部 logits 或 hidden representations 可能不对齐，因此 MLA 采用 response-based probing。Probe dataset 覆盖 general Q&A、mathematics、reasoning 等多域问题；每个问题采集 5 个 independent responses，并统一用 parent model encoder 编码，最后经 MLP 与 global average pooling 得到 knowledge vector（来源：正文，Section 5.2.2，Eq. 8）。

### 5.3 Model Lineage Attestation

MLA 用 knowledge fusion network \(\Phi(h_C,h_\Delta)=M(h_C\|h_\Delta)\) 融合 child inherited knowledge 与 evolution knowledge，并用 cosine similarity 比较 \(\Phi(h_C,h_\Delta)\) 与 \(h_P\)。训练目标使用 positive parent-child pairs 与 negative non-direct pairs，并设置 margin \(m=0.2\)（来源：正文，Section 5.3，Eq. 9-11）。

关于 threshold \(T\)，论文在四代模型 family 上分析 similarity distribution。ResNet-18 family 中，parent-child similarity 峰值约 0.83-0.88，grandparent 约 0.54-0.57，great-grandparent 约 0.39-0.45，non-lineage 约 0.00-0.20；因此较低阈值如 0.3 可区分三代 lineage 与 non-lineage，较高阈值如 0.7 可识别 direct parent-child（来源：Figure 4；正文，Section 5.3）。

## 6. Experiments

### 6.1 Experimental Settings

实现上，MLA 使用 Adam optimizer，learning rate 为 \(1\times10^{-4}\)，实验运行在两张 NVIDIA A100 GPUs 上。Classification-oriented encoder 把 feature embedding 投影为 128-dimensional vector，Transformer encoder 有 2 layers、hidden size 128；diffusion-oriented encoder 从 256×256 image 和 prompt 中提取 UpBlock feature，映射为 160-dimensional embedding；LLM-oriented encoder 输出 512-dimensional knowledge vector（来源：正文，Section 6.1）。

Classification library 包含 500 多个 ResNet-18 models，parent models 来自 Flowers、Dogs、Caltech-101，每个数据集训练 20 个 parent models，并按 80%/20% 划分训练与测试；还构造了 MobileNet-V2 family。Diffusion library 使用 Stable-Diffusion-v2，收集 30 个 parent versions，并分别用 DreamBooth 和 LoRA 生成每类 100 个 fine-tuned variants，probe set 为 COCO2014 中随机采样的 1000 张图像。LLM library 包含 LLaMA3.1-8B 与 Qwen2.5-1.5B 的真实 Hugging Face derivative / fine-tuned variants，probe datasets 从 6 个数据集各采样 50 prompts，每个 prompt 收集 5 responses（来源：正文，Section 6.1）。

Baselines 包括 Neural Lineage (N.L.)、Neural Phylogeny (N.P.)、KRM、IPGuard。评价指标为 TPR、FPR、ROC；classification experiments 中 KRM 和 IPGuard 可用，但 diffusion / LLM experiments 中只比较 N.P. 或 N.L. 等适用 baseline（来源：正文，Section 6.1）。

### 6.2 MLA Performance for Illegal Model Derivative Verification

在 classification model families 上，MLA 对 Across-Generational Attack (AGA) 和 Weight Pruning Attack (WPA) 均表现稳定。ResNet-18 中三条路径上 MLA 的 AGA TPR 为 0.99-1.00、FPR 为 0.00-0.02；WPA TPR 为 0.99，FPR 为 0.00-0.03。MobileNet-V2 中 MLA 的 AGA TPR 为 0.99-1.00、FPR 为 0.00-0.01；WPA TPR 为 0.98-0.99、FPR 为 0.01-0.03（来源：Table 2）。

相比之下，N.L. 在 pruning 下 TPR 明显下降；N.P. 最差情况下 TPR 可低至 0.27；KRM 和 IPGuard 的 TPR 多在 0.10-0.22 之间，说明仅依赖 decision boundary 或静态参数相似性难以应对明显 task shift（来源：Table 2；正文，Section 6.2）。

在 Stable Diffusion 上，MLA 对 DreamBooth 和 LoRA 的 AGA TPR 均为 1.00，WPA TPR 均为 0.99，FPR 为 0.02；N.P. 的 TPR 为 0.87-0.94，FPR 为 0.20-0.23（来源：Table 3）。

在 LLMs 上，MLA 在 Llama3.1-8B-family 上达到 0.97 TPR、0.02 FPR，在 Qwen2.5-1.5B-family 上达到 0.99 TPR、0.01 FPR；N.P. 分别为 0.80/0.33 和 0.79/0.21 TPR/FPR（来源：Table 4）。

### 6.3 MLA Performance for False Lineage Claim Rejection

False lineage claim rejection 中，MLA 输出连续 similarity score，可通过 ROC 评估 direct lineage 与 non-direct / non-lineage 的区分能力。MLA 在 ResNet-18 family 上 AUC 为 0.999，在 MobileNet-V2 family 上 AUC 为 0.952；N.L. 与 N.P. 因依赖 binary decision 或参数/行为相似性，在同 family 但非直接 lineage 的模型上更容易误判（来源：Figure 5）。

在 generative / LLM 模型上，MLA 在 Stable Diffusion-V2 上 AUC 为 0.990，在 LLaMA3 family 上 AUC 为 0.977，说明 knowledge-centric design 可以跨模型架构和模态泛化（来源：Figure 5）。

### 6.4 Resistance to Adaptive Attacks

对于 structure evasion attack via distillation，攻击者先从 stolen parent fine-tune 得到 descendant，再蒸馏到不同结构的 student model 以破坏参数或结构一致性。MLA 通过 reverse distillation 到 parent architecture 后再验证 lineage。当 student accuracy 为 65.43% 时，MLA TPR 为 0.76；当 student accuracy 降到 50.32% 和 48.62% 时，TPR 分别降为 0.54 和 0.36，说明攻击者若要绕过 MLA，通常需要显著牺牲 student model 质量（来源：Table 5）。

对于 parameter perturbation attack，论文按参数 mean absolute value 添加 zero-mean uniform noise，扰动比例 \(\rho\in\{0.05,0.1,0.15\}\)。结果显示 MobileNet-V2、ResNet-18、Diffusion-V2、LLMs 的 attestation accuracy 基本不受明显影响（来源：Figure 6）。

对于 stronger weight-pruning attacks，classification models 在 pruning ratio 增大时 TPR 下降但相对更稳，因为 class set 不变时 decision boundary 知识仍保留一定结构；LLMs 和 diffusion models 对强 pruning 更脆弱，50% aggressive pruning 会显著损害 generation quality / usability 与 lineage attestation accuracy（来源：Figure 7）。

对于 knowledge-overwriting attack，攻击者若知道 probe dataset，可通过 label perturbation、caption corruption、cross-family response fine-tuning 注入冲突行为。Classification models 与 diffusion models 下降较小，LLMs 更脆弱，因为 cross-family pseudo-targets 会改变 conditional token distribution；作者指出可通过独立构造 probe dataset 缓解（来源：Figure 8；正文，Section 6.4）。

### 6.5 Ablation Study

Probe dataset ablation 表明，classification models 对 data source 变化只受到轻微影响；diffusion models 和 LLMs 在 probe size 与 probe source 变化下总体稳定，即使 probe 来自 unseen dataset 也能保持非平凡 semantic alignment（来源：Figure 9）。

LLM family generalization 中，MLA 在 Phi-4、Qwen-3、Mistral、Gemma 四类额外 Hugging Face families 上 TPR 为 0.98-0.99，FPR 为 0.01-0.03，说明方法能泛化到不同 open-weight LLM ecosystems（来源：Table 6）。

## 7. Conclusion

论文总结称，MLA 通过 model editing 显式捕获 fine-tuning 造成的 knowledge modifications，并通过 knowledge vectorization 将 parent、child、evolution knowledge 映射到共享 latent space，再用 consistency alignment 作为确认 model lineage 的证据。实验表明该方法能在 illegal derivative verification 与 false lineage claim rejection 两类关键 adversarial scenarios 下有效工作，尤其适合 open-weight model reuse 场景中的 unauthorized derivation 与 false provenance claims（来源：正文，Section 7）。

## A. Implementation Details for Building Diverse Model Families

MobileNet-V2 family 使用 Caltech-101 → Tiny ImageNet → MixedDataset、Flowers → CIFAR100 → MixedDataset、Tiny ImageNet → Oxford-IIIT Pet → MixedDataset 等多代路径；MixedDataset 来自 Aircraft、DTD、Dogs，用于增加 domain diversity（来源：Appendix A）。

Diffusion family 中，DreamBooth 使用官方数据集的 30 组 image sets，learning rate 为 \(1\times10^{-5}\)，保存 10,000 与 20,000 training steps checkpoints；LoRA 使用 Naruto dataset，rank 设置为 128 和 256，learning rate 为 \(1\times10^{-5}\)，保存 10,000 steps checkpoint（来源：Appendix A）。

LLM family 中，作者选择 LLaMA 与 Qwen 的 Hugging Face variants，覆盖 instruction tuning、model merging、adapter-based fine-tuning 等真实适配方式。Probe datasets 包括 MMLU、LLMTwin、OpenMath、Guard、Tulu、Dolphin，每个数据集随机采样 50 prompts，并对每个 prompt 收集 5 responses（来源：Appendix A）。

## B. Additional Experiments

### B.1 Fine-Grained Analysis of the Knowledge Similarity

不同架构的 KDE 结果显示，parent-child、grandparent-child、non-lineage 的 similarity distributions 随 lineage 关系变弱而整体下降。Diffusion experiments 中 grandparent 与 great-grandparent 的 margin 不明显，作者认为原因是随机 probe dataset 未完全覆盖 parent semantic scope，以及大型 foundation models fine-tuning 后仍保留大量原始语义表示（来源：Figure 10；Appendix B.1）。

Fine-tuning rounds 分析显示，随着 fine-tuning 代数增加，MobileNet-V2 与 ResNet-18 的 similarity score 持续下降，但仍与 non-lineage models 可区分；MobileNet-V2 分数保持在 0.2 以上，ResNet-18 保持在 0.3 以上。same-domain 与 cross-domain 差异较小，说明 fine-tuning depth 比 task distribution shift 更影响 lineage verification（来源：Figure 11；Appendix B.1）。

### B.2 Additional Ablation Studies and Details

在 trusted alternative probe datasets 中，in-domain probing 从原训练分布重新采样，cross-domain probing 用相关但不同分布替代，例如 classification 中用 ImageNet 替代 Caltech-101，diffusion 中用 CIFAR-100-derived captions 替代 COCO captions，LLMs 中用 mgsm、gsm8k、hellaswag、humaneval、arc_challenge 替代原 probe prompts（来源：Appendix B.2）。

关键组件 ablation 显示：完整 MLA TPR 为 0.99；去掉 evolution knowledge vector \(h_\Delta\) 后 TPR 降至 0.66；用 mean pooling 替代 knowledge encoder \(\Psi\) 后 TPR 为 0.91；用简单求和替代 fusion network \(\Phi\) 后 TPR 降至 0.43，说明 evolution model、knowledge encoder、fusion network 都对 lineage discrimination 有贡献，尤其 \(\Phi\) 最关键（来源：Table 7）。

### B.3 Extended Adaptive Attack

Knowledge Infusion Attack 针对 false lineage claim rejection：攻击者查询 child model \(f_C\) 的 probe responses，并用这些响应 fine-tune forged parent \(f_{PA}\)。当 probe usage 为 6%、30%、60% 时，forged model 与 \(f_C\) 的 similarity 分别为 0.31、0.31、0.32，均低于 direct parent-child threshold 0.7，因此未通过验证（来源：Table 8）。

## C. Discussion and Limitations

论文指出 MLA 假设存在 model management platform / trusted attestation authority，可以维护 model parameters、version histories、provenance metadata，并提供 platform-certified artifacts，如 initialization \(\theta_0\)。这与企业模型注册表和公共模型平台的治理实践相符（来源：Appendix C）。

限制在于 auxiliary evidence 尤其是 probe dataset 的真实性更难保证。MLA 关注验证 claimed lineage relationships，而不是重建模型最初训练来源；当 authority 不能确认 probe dataset 是否为真实 fine-tuning 数据时，可构造 semantically similar alternative probe sets，但更强的数据来源验证机制仍是未来工作（来源：Appendix C；Figure 9）。