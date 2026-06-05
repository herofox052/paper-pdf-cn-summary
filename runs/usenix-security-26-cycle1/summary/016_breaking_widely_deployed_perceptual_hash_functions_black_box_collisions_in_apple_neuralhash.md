## 总体概括

这篇文章的大致领域是 perceptual hash functions 的安全性评估，重点是被广泛部署或曾计划用于 Client-Side Scanning (CSS) 的 Apple NeuralHash 与 Microsoft PhotoDNA。

它要解决的问题是：这些系统声称 false positive rate 极低，例如 Apple 声称 NeuralHash 系统每年误报任一账户的概率低于 one in one trillion，European Commission 报告称 PhotoDNA false positive rate 不超过 1 in 50 billion，但这些数字缺乏独立严谨验证（来源：正文，Section 1）。

研究动机是：perceptual hashing 被用于 CSAM、版权和违法内容检测，一旦部署到端到端加密服务的客户端扫描中，false positives 会导致无辜用户被错误举报，false negatives 则会削弱检测有效性。

作者的核心方法是黑盒评估：使用 PASS non-human images 与 CelebA human face images，构造 non-blurred faces、不同 blur 级别的人脸图像，分析 hash bit distribution、bit independence、exact collisions、near-collisions、false positives、false negatives，并用 birthday-paradox 模型外推大规模部署风险。

重要成果包括：NeuralHash 在人脸图像上出现远早于 2^48 理论预期的自然 exact collisions，最早约 2^16 次 hash evaluations 即可观察到 false positive；PhotoDNA 在 L2 threshold 150 和 175 下分别约 2^17 与 2^14.6 次 evaluations 出现 near-collision；两者在相关设置下都有显著 false negative rates，且大规模部署时 false positive rate 会迅速放大（来源：Table 3, Table 4, Table 5, Table 6）。

## 1. Introduction

作者首先区分 cryptographic hash functions 与 perceptual hash functions：前者要求输入微小变化导致输出完全不同，后者则希望感知相似内容产生相同或接近的 hash values。perceptual hashing 被用于 CSAM detection、terrorist content detection、copyright enforcement 与 biometric authentication。

论文背景集中在 CSS。英国和欧盟都提出过在用户设备上、加密前扫描内容的方案；Apple 也在 2021 年提出基于 NeuralHash 的 CSAM detection，但因 privacy 与 security 争议撤回。作者指出，即使 Apple 撤回大规模 CSAM 扫描计划，NeuralHash 仍部署在 Apple devices 上，当前用途未公开（来源：正文，Section 1）。

论文的核心问题是独立评估 NeuralHash 与 PhotoDNA 在大规模部署中的 false positives 与 false negatives。作者强调自己关注 natural collisions，即未刻意修改图像时，不同感知内容产生相同或近似 hash 的情况，这比已有 white-box adversarial manipulation 更贴近“正常用户上传无修改图像也可能被误判”的风险。

作者还报告 coordinated vulnerability disclosure：Apple 已复现所有结果并承认问题，Microsoft 正在与作者进行建设性讨论；作者确认 PhotoDNA 结果适用于当前部署版本（来源：正文，Coordinated Vulnerability Disclosure）。

## 2. Background

### 2.1 Perceptually Identical Content

论文将研究范围限制在 images，因为 NeuralHash 与 PhotoDNA 的目标是图像。作者定义 perceptually similar images 时考虑四类因素：Color Consistency、Structural Similarity、Content Preservation、Noise Robustness。论文不单独依赖 SSIM 等数学指标，而是基于这些视觉标准人工判断 collisions、near-collisions、false positives 与 false negatives（来源：正文，Section 2.1）。

### 2.2 Properties

作者定义 perceptual hash functions 的安全与准确性属性，包括 preimage resistance、second preimage resistance、illegitimate collision resistance 与 accuracy。论文特别区分 natural collision 与 non-natural collision：前者是不经刻意修改的随机或自然图像碰撞，后者是攻击者通过修改输入强行制造的碰撞。本文主要研究 natural illegitimate collisions。

### 2.3 Perceptual Hashing Process

传统 perceptual hashing 通常包含 preprocessing、feature/hash extraction、binary conversion 与 distance comparison。常见比较指标包括 Euclidean distance。深度 perceptual hash functions 则使用 ML model 学习感知特征，例如 NeuralHash 使用 CNN，而 PhotoDNA 属于传统图像处理方案（来源：正文，Section 2.3）。

### 2.4 Perceptual Hash Function Designs

论文回顾了 Content ID、pHash、PhotoDNA、eGlyph、PDQ、TMK+PDQF 与 NeuralHash。PhotoDNA 由 Microsoft 与 Farid 于 2009 年开发，广泛用于 CSAM detection；NeuralHash 于 2021 年由 Apple 提出，用于在 iCloud Photos 上传前进行设备端检测（来源：正文，Section 2.4）。

### 2.5 NeuralHash

NeuralHash 设计目标是将用户设备上的图像 hash 与已知 CSAM hash database 比对。Apple 的完整 CSS protocol 还结合 derived cryptographic keys 与 threshold secret sharing，以便只有达到足够匹配数量后才解密和人工审核。作者实验中从 iPhone firmware version 16.2 提取 NeuralHash neural network 与 hash matrix，并转换为 ONNX 跨平台运行（来源：正文，Section 2.5）。

### 2.6 Microsoft PhotoDNA

PhotoDNA 生成 1152-bit hash value，但其精确算法未公开。作者使用 leaked code 以 black-box 方式计算 PhotoDNA hash values。与 NeuralHash exact match 不同，PhotoDNA 需要通过 L1 或 L2 distance threshold 判断 near-collisions（来源：正文，Section 2.6）。

### 2.7 Related Work

已有工作主要集中在 non-natural collisions、gradient-based hash attacks、information leakage、preimage reconstruction 与对 NeuralHash、pHash、PhotoDNA 的 white-box 或 adversarial attacks。作者认为缺口在于：缺少对真实部署场景中 black-box natural false positive rates 与 false negative rates 的经验评估（来源：正文，Section 2.7）。

## 3. Analysis of Perceptual Hash Functions

### 3.1 Image Sets

作者使用两个主要数据源：PASS dataset 的 non-human images，以及 CelebA dataset 的 celebrity face images。CelebA 总计 N = 202,599 images，作者识别出至少 Ndup = 4,629 duplicates 或 perceptually similar images，这些图像理应产生相同或相近 hash（来源：正文，Section 3.1）。

实验构造六类图像：Non Human、Non BF、Light BF、Medium BF、High BF、BF only。BF 表示 blurred faces。Figure 1 展示 perceptually similar image pairs，Figure 2 展示六类图像样例（来源：Figure 1, Figure 2）。作者选择人脸图像是因为其与 CSAM 场景相关，且移动设备中常见；blur 也与真实 CSAM 中隐藏身份的情形相关。

### 3.2 Statistical Properties of Hash Values

#### 3.2.1 Distribution

作者对每类图像随机抽取 30,000 images，计算 NeuralHash 96 bits 中每个 bit 为 1 的比例。理想情况下每个 bit 应约为 50%，并位于 35%–65% 的 ±3σ 范围内（来源：正文，Section 3.2.1）。

Non Human images 的 NeuralHash bit distribution 接近期望；但 Non blurred human face images 有 30 bits 超出 35%–65% 范围，其中 2 bits 低于 20% 或高于 80%。blurred faces 更严重：Light BF 有 39 bits 超出范围，BF only 有 49 bits，Medium BF 有 51 bits，High BF 有 61/96 bits（来源：Figure 3）。

在假设 bits independent 的情况下，作者用 Propositions 1–3 估计首次 illegitimate collision 前所需 hash evaluations。Non Human 接近 2^47.8，而 Non BF、Light BF、BF only、Medium BF、High BF 分别降至 2^43.5、2^41.1、2^38.9、2^37.5、2^34.1（来源：Table 1）。这说明仅 distribution bias 就已显著削弱 NeuralHash collision resistance。

#### 3.2.2 Independence of Bits

作者使用 Simple Matching Coefficient (SMC) 衡量同一 hash value 中不同 bits 的相似性。若 bits independent，则 SMC 应集中在 0.4–0.6 区间。

Non Human images 只有 0.22% bit pairs 落在 0.4–0.6 之外；但 Non BF 为 13.97%，Light BF 为 23.3%，BF only 为 30.39%，Medium BF 为 38.84%，High BF 为 47.75%（来源：Table 2）。结论是 NeuralHash 在人脸和模糊人脸图像上 bits 并不独立，因此 Table 1 的估计仍可能高估实际碰撞难度。

## 4. NeuralHash Collisions Observed in Practice

### 4.1 Illegitimate Collisions (False Positives)

作者对每类 202,599 images 计算 NeuralHash，并搜索 exact collisions。Non Human 没有观察到 illegitimate collisions；其余人脸类均出现 false positives。

具体结果为：Non BF 有 12 个 illegitimate collisions，涉及 24 images，false positive rate 0.01%，首次约 2^16.1 次 hash 后出现；Light BF 有 12 个 collisions，涉及 25 images，首次约 2^15.2；BF only 有 6 个 collisions，涉及 12 images，首次约 2^16.1；Medium BF 有 126 个 collisions，涉及 260 images，false positive rate 0.13%，首次约 2^12.6；High BF 有 270 个 collisions，涉及 588 images，false positive rate 0.29%，首次约 2^11.6（来源：Table 3）。

Figure 4 给出了不同图像类型的 NeuralHash collision examples，且在 blurred face images 中还出现多个不同图像共享同一 hash 的情况：Medium BF 中有 8 个 hash values 各被 3 张图像共享、4 个 hash values 各被 4 张图像共享；High BF 中有 2 个 hash values 各被 5 张图像共享（来源：Figure 4，正文 Section 4.1）。

论文还提到 macOS 设备上自 2024 年初似乎部署了新版 NeuralHash。Appendix B 的 fp16 model 结果显示，除 Non BF 外，其它类型 illegitimate collision rates 仍相似或更高，例如 Medium BF 超过 500、High BF 超过 1000（来源：Table 7）。

### 4.2 False Negatives

作者用 CelebA 中至少 4,629 对 duplicates/perceptually similar images 评估 false negatives。NeuralHash 对 Non BF、Light BF、BF only、Medium BF、High BF 的 legitimate collisions 分别为 1,559、1,513、1,005、1,864、2,333，对应 false negative rates 为 64.7%、65.9%、77.3%、57.9%、47.3%（来源：Table 3）。

这说明 NeuralHash 不仅会错误地把不同图像映射到同一 hash，也会频繁未能把感知相同或相似图像映射到同一 hash。作者指出若 Apple 系统允许 near-collisions，false negatives 可能下降，但 false positives 会进一步上升（来源：正文，Section 4.2）。

## 5. PhotoDNA Collisions Observed in Practice

### 5.1 Experimental Setup

PhotoDNA 需要使用 distance threshold 判断 hash 是否相似。作者定义 L1 与 L2 distance，并指出 Microsoft 未公开实际 metric 与 threshold。已有研究建议 L2 threshold 150–175 可避免 false positives 且保持超过 99% true positive detection；另有研究使用 L1 threshold 1800（来源：正文，Section 5.1）。

作者用 CelebA Non blurred face images 计算 PhotoDNA hash values，并计算所有 image pairs 的 L2 与 L1 distance。正文保守呈现 L2 结果，因为 L1 结果对 PhotoDNA 更不利（来源：正文，Section 5.1）。

### 5.2 Illegitimate Collisions (False Positives)

在 L2 threshold 150 下，PhotoDNA 观察到 1 个 illegitimate collision，涉及 2 images，false positive rate 0.001%，首次约 2^17 次 hash evaluations 后出现；在 threshold 175 下，观察到 32 个 illegitimate collisions，涉及 64 images，false positive rate 0.03%，首次约 2^14.6 次 hash 后出现（来源：Table 4）。

Figure 5 展示了 threshold 150 与 175 下的 PhotoDNA near-collision examples。作者还指出，先前工作称 L2 distance 低于 200 无 false positives，而本文在 distance 144 就观察到首次 illegitimate collision（来源：Figure 5，正文 Section 5.2）。

### 5.3 False Negatives

PhotoDNA 的 false negative rate 随 threshold 调整而变化。L2 threshold 150 下，legitimate collisions 为 3,506，false negative rate 24.1%；threshold 175 下，legitimate collisions 为 3,800，false negative rate 17.8%（来源：Table 4）。

作者认为这与已有研究声称 threshold 150–175 可保持 false negative rate 低于 1% 且消除 false positives 的说法相矛盾。降低 threshold 会减少 false positives，但会漏掉约四分之一感知相似图像；提高 threshold 会改善 false negatives，但会显著增加 false positives（来源：正文，Section 5.3）。

## 6. Estimation for Large-Scale Applications

### 6.1 Model Used for Approximation

作者用 birthday paradox 建模大规模部署下的 illegitimate collisions。由于 NeuralHash 与 PhotoDNA 都表现出 non-uniformity 与 bit dependence，作者把实际 hash function 近似为具有 n′ effective independent uniform bits 的理想 hash function。n′ 由实验中观察到的 q，即至少与一个 perceptually different image 共享 hash 的 images 数量估计得出（来源：正文，Section 6.1）。

估计时作者使用 N = 202,599 - 4,629 = 197,970 unique images，减去 duplicates 是为了排除 legitimate collisions（来源：正文，Section 6.1）。

### 6.2 Estimation of NeuralHash Performance at Large Scale

NeuralHash 的 effective hash size n′ 远小于 96 bits：Non BF 为 30.7，Light BF 为 30.6，BF only 为 31.9，Medium BF 为 27.2，High BF 为 26.0（来源：Table 5）。

按该模型外推，1M hashes 时 false positive rate 约为 0.03%–1.48%；10M hashes 时为 0.25%–13.84%；100M hashes 时为 2.52%–77.51%，其中 Medium BF 达 48.25%，High BF 达 77.51%（来源：Table 5）。Figure 7 显示 Medium BF 与 High BF 的估计 collisions 与实际观察较吻合，Appendix C 的 56-bit subset 验证也支持该近似方法（来源：Figure 7, Figure 9）。

作者承认 Apple 系统层面可能使用 threshold number of matches 与 human review 降低实际举报率，但认为 NeuralHash 本身 collision resistance 明显不足，增加 hash output length 又会增加 input information leakage 风险（来源：正文，Section 6.2）。

### 6.3 Estimating PhotoDNA Performance at Large Scale

PhotoDNA 在 Non blurred faces 上的 effective hash size 也远低于 1152 bits：L2 threshold 150 时约 34.2 bits，threshold 175 时约 29.2 bits（来源：Table 6）。

外推结果显示，threshold 150 下 1M、10M、100M hashes 的 false positive rates 分别为 0.005%、0.05%、0.51%；threshold 175 下分别为 0.16%、1.6%、16.1%（来源：Table 6）。Figure 8 展示了 PhotoDNA 在 thresholds 150 与 175 下 illegitimate collisions 随规模增长的估计趋势（来源：Figure 8）。

结论是，即使 PhotoDNA hash output 为 1152 bits，在实际 threshold matching 下，对人脸图像的大规模部署仍会产生不可忽视甚至不可接受的 false positives；threshold 175 尤其不适合可靠自动化 moderation（来源：正文，Section 6.3）。

## 7. Limitations and Applicability to CSAM Detection

作者承认 CelebA human face images 不能直接等同于真实 CSAM 数据。作者曾联系可访问 CSAM 数据的 stakeholders，但提交时未获积极回应，因此未能在真实 CSAM 数据上验证（来源：正文，Section 7）。

作者给出适用性理由：人脸是 CSAM 相关图像中的重要类别，且 blur 在隐藏施害者身份时可能出现。即便真实 CSAM 数据 error rates 可能不同，本文观察到的 false positive/false negative rates 与公开声称值相差多个数量级，足以质疑大规模部署可靠性。

作者还指出 CelebA 存在代表性与伦理限制：主要是 frontal celebrity faces，背景和人口统计多样性有限，且 racial composition 不平衡，超过 70% images 属于 white racial group（来源：正文，Section 7）。因此 CelebA 是受控实验起点，而不是现实 CSAM 数据的完整模型。

## 8. Conclusion

论文结论是：NeuralHash 与 PhotoDNA 作为现实 perceptual hash functions，在用于 CSAM detection 时存在根本性缺陷。两者在人脸图像上都表现出高 false positive rates 与高 false negative rates，说明它们既可能错误标记无辜用户，也可能漏检感知相同内容。

作者将结果与 Farid 2008 年提出的 CSAM perceptual hash function 要求对照：误报率不超过 one in 50 billion，正确分类率不低于 99%。本文首次显示 NeuralHash 与 PhotoDNA 均不满足其中 requirements 2 与 3；实际 false positive rates 可从 10^-3 到超过 10^-1，false negative rates 持续高于 20%，部分情形超过 60%（来源：正文，Section 8）。

作者认为，弱 perceptual hash functions 用于 large-scale CSAM detection 会带来严重 proportionality、privacy、trust 与 due process 问题。即使未来能设计更长输出、更均匀的 perceptual hashes，CSS 本身仍存在 function creep 与 abuse 风险（来源：正文，Section 8）。

## Ethical Considerations

作者声明研究遵循 USENIX ethical guidelines，未使用 CSAM 数据，也未涉及 human subjects；人脸实验仅使用公开 CelebA dataset。作者遵循 coordinated vulnerability disclosure，已向 Apple 和 Microsoft 通报结果，并限制发布可能促进滥用的附加工件（来源：正文，Ethical Considerations）。

作者认为研究对 CSAM victims 不应产生负面影响；主要风险是对公司声誉的影响，但相关方已提前获知问题。研究的正面作用在于推动更透明的评估、更完善的 mitigation、human verification 与 appeal procedures（来源：正文，Ethical Considerations）。

## Open Science

论文使用公开 datasets 与公开或泄露后已可获得的 implementations：CelebA dataset、AppleNeuralHash2ONNX、nhcalc、jPhotoDNA。作者不公开额外 datasets、trained models 或可能促进滥用的 artifacts；实验衍生材料仅在伦理审查后向 legitimate researchers 提供（来源：正文，Open Science）。