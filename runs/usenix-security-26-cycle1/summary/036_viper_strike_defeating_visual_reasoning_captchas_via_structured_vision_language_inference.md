## 总体概括

这篇文章研究 Visual Reasoning CAPTCHA（VRC）的自动化攻防，核心问题是：现有 vision-centric solver 容易过拟合模板，LLM-centric solver 又缺少精细视觉落地，二者都难以应对跨平台、跨模板的 VRC。作者提出 VIPER，将多目标检测、语义抽取、相对位置推理和 prompt-conditioned LLM 推理串成统一框架；在六个主流平台上，GPT-4o 版本的 VIPER 平均达到约 93.2% 成功率，单平台最高 98.45%，并且在 GPT-4o、DeepSeek、Kimi、Grok-2 上都保持较强鲁棒性（来源：Table 3，摘要）。论文还提出 Template-Space Randomization（TSR）作为防御，说明当前 solver 对语言表面变化较脆弱（来源：Table 6）。

## 1. Introduction

作者指出，VRC 相比传统 text CAPTCHA 或行为型验证更难，因为它同时要求细粒度视觉感知和语言驱动的组合推理；零样本 GPT-4o 在 VRC 上只有 31% 左右，而在 reCAPTCHA 上可接近 50%，说明 VRC 是更硬的安全边界（来源：Table 7）。这一节也回顾了两类旧方案的局限：传统 ML/graph 方法偏浅层，LLM 方法虽有推理能力但视觉 grounding 不稳。文章的动机是做一个能跨平台泛化的统一攻击框架，并用它反向评估 VRC 的真实强度。

## 2. Technical Warm-Ups

### 2.1 LLM-based Inference

这里把 LLM / multimodal LLM 抽象成从 query，或 image+query，映射到答案的函数，并强调其适合做属性筛选、空间关系、比较和逻辑推断。作者借这个铺垫说明：只要先把视觉内容结构化，LLM 就能在高层语义上做稳定推理。

### 2.2 Multi-object Detection

这一节回顾多目标检测的标准形式：输出类别、置信度和 bbox，并用 localization / objectness / classification 的组合损失训练，推理时再用 NMS 去重。后文 VIPER 的 perception 模块就是建立在这种 detector 上。

## 3. Threat Model

攻击者被建模为黑盒外部对手，只能通过公开的网页接口交互，不能访问后台逻辑、训练数据或梯度，也不考虑漏洞利用和侧信道。防御者是 VRC 服务提供方，控制题目生成、展示和服务端验证。这个威胁模型把重点放在“在正常使用约束下能否自动解题”。

## 4. Our V I P ER

### 4.1 System Architecture

VIPER 把流程拆成 Exterior、Viewer、Policymaker 三层：前者处理输入输出，Viewer 负责结构化 perception，Policymaker 负责把结构化结果喂给 LLM 并输出最终点击坐标（来源：Figure 2）。核心思想是先把视觉场景压缩成任务相关的候选集，再让 LLM 做受约束推理。

### 4.2 Structured Perception

这一部分用单个 multi-object detector 作为 perception backbone，标签空间是 `SHAPE×COLOR×ORIENTATION` 的 compound label，共 91 类，覆盖六个 VRC provider 中常见的字母、数字和几何体，以及 5 种颜色和 2 种朝向（来源：Table 1）。训练时把六个平台的数据统一到同一 ontology，图像缩放到 640×640，并用 mosaic、flip、color jitter 增强泛化。

### 4.3 Semantic Extraction and Alignment

QIE 先把自然语言 query 解析成结构化槽位，包含 shape、color、orientation；没写明的字段当 wildcard，像 “letter”“number”“3D object” 这种粗类别则通过预定义 type map 归一化。Integrator 再把这些槽位与 detector 输出逐项匹配，只保留语义相关候选；如果题目本身包含空间关系，还会把 reference 和 relation 交给下一步处理（来源：Figure 3）。

### 4.4 Relative Position Reasoning

当目标不是直接属性匹配，而是“在某个对象的左/右/上/下方”时，RPIE 会把 reference 的中心点按固定偏移 `Δ` 投影到指定方向，再在检测框里找包含该 probe point 的候选目标（来源：Algorithm 1，Figure 3）。这样把语言里的相对位置，转成几何上的可检验条件。

### 4.5 Prompt-Conditioned Reasoning

Policymaker 根据题型构造动态 prompt：空间题强调 reference-relation，比较题强调 largest / leftmost / topmost 之类的比较规则，属性题则强调属性 conjunction，并要求只输出一个像素坐标（来源：Figure 4）。这里不做 chain-of-thought 生成，而是用受限 prompt 让 LLM 在候选集上做单步决策。

## 5. Experiments

### 5.1 Settings

作者构建了跨 6 个平台的统一 benchmark：原始数据包含 VTT 12,000、Xiaodun 12,000、Geetest 12,000、NetEase 12,000、DingXiang 12,000、Shumei 3,000，共 63,000 条挑战；同时再从每个平台均匀采样 1,000 张图，组成 6,000 条 “one-answer” 评测集，并人工标注单一正确点击区域（来源：正文，Section 5.1）。表 2 总结了各平台的对象数、题型和难度差异：VTT、Xiaodun 更偏多对象和空间推理，Shumei 更偏固定属性筛选，DingXiang 更偏位置题（来源：Table 2）。

### 5.2 Method Variants For Ablation

作者定义了两个消融版本：R1 直接把图和题喂给 multimodal LLM，不做结构化 perception；R2 把 detector 输出直接塞进 prompt，但去掉 QIE、Integrator 和 RPIE；R3 才是完整 VIPER（来源：Figure 5）。这个设计用来拆解 perception、语义对齐和相对位置推理各自的贡献。

### 5.3 V I P ER Evaluation

在六个平台上，R3（完整 VIPER）配 GPT-4o 的准确率分别是 VTT 97.33%、Geetest 86.45%、NetEase 92.61%、DingXiang 91.48%、Shumei 98.45%、Xiaodun 92.59%（来源：Table 3）。消融显示 R1 只有约 6.8% 到 32.7%，R2 提升到约 55.4% 到 77.8%，R3 再跃升到 81.9% 到 98.5%，说明 structured perception 和相对位置推理都不可少（来源：Figure 6，Table 3）。

与基线相比，VIPER 在所有平台都压过 Holistic、GraphNet 和 Oedipus；和 human baseline 相比，它在 VTT、Shumei、Xiaodun 接近或超过人类，但在 Geetest、NetEase、DingXiang 仍略低（来源：Table 3，Table 8）。LLM backend swap 也显示稳定性：DeepSeek、Kimi、Grok-2 在同一 pipeline 下都能保持较高精度，且整体仍明显优于 R1 / R2（来源：Figure 8，Table 3）。

响应时间方面，传统 Holistic / GraphNet 是亚秒级，但精度低；Oedipus 约 3 秒；VIPER 因为多阶段推理，GPT-4o 约 4.4 到 6.2 秒，DeepSeek / Kimi / Grok-2 大多在 6.5 到 11.4 秒之间，整体与 human baseline 的 6.1 到 7.8 秒处于同一量级（来源：Table 5，Figure 9）。

### 5.4 Multi-object Detector Evaluation

检测器在 1,200 张人工标注图上训练，采用 YOLOv11 风格结构，3000 epochs、AdamW、batch size 32；模型规模 25.6M 参数、72.4G FLOPs，640 输入下延迟 7.8 ms，吞吐 128/s（来源：Table 4）。性能上，precision 0.998、recall 0.956、mAP@50 0.984、mAP@50:95 0.919；按尺寸看，APs 0.912、APm 0.944、APl 0.963，说明对小目标和大目标都比较稳（来源：Table 4）。

## 6. Defenses Against VRC Attacks

TSR 通过同义词替换、关系重写/极性翻转和 indirection 三种方式扩展题目表面形式，但不改语义（来源：正文，Section 6）。在 600 条测试 query 上，VIPER 从 93.60% 降到 85.20%，Holistic 从 89.40% 降到 84.90%，GraphNet 从 83.20% 降到 68.40%，Oedipus 从 65.80% 降到 45.30%，说明当前 solver 对语言表面扰动仍然脆弱（来源：Table 6）。

## 7. Limitations and Future Work

作者承认评测主要依赖强 LLM，没有系统分析小模型或轻量部署下的退化；也没有完整做 cost-performance 分析。另一方面，VIPER 只针对 VRC，不直接推广到行为型 CAPTCHA；TSR 的可用性也缺少人类实验验证。

## 8. Related Work

相关工作主要分三类：CAPTCHA 演化与攻防、图像/视觉 reasoning CAPTCHA 的历史攻击、以及 LLM 驱动的视觉推理方法。作者把 VIPER 放在这条谱系中，强调它不是单纯的 detector 或单纯的 LLM solver，而是把两者结构化地接起来。

## 9. Conclusion

文章的结论是：VIPER 通过“结构化视觉感知 + 自适应语言推理”显著提升了 VRC 自动化破解能力，并在跨平台设置下逼近甚至达到人类水平。与此同时，TSR 说明现有 VRC 对语言扰动并不稳健，未来需要更强调 human-solvable but machine-resistant 的设计。

## A. Technique Supplementary

### A.1 CAPTCHAs

附录把 CAPTCHA 分成 text-based、image-based、slider、rotation-based 和 VRC 等类别，并说明 VRC 的关键难点在于多步视觉推理、空间关系和组合约束（来源：Figure 10）。Table 7 还给出 GPT-4o 零样本结果：VRC 31%、text 46%、rotated 45%、FunCAPTCHA 39%、slider 40%、3D CAPTCHA 54%、reCAPTCHA 50%，再次说明 VRC 是最难的一类（来源：Table 7）。

## B. Experiment Supplementary

### B.1 Dataset in Details

这一节逐个说明六个平台的题型差异：VTT 和 Xiaodun 更拥挤、对象更多、空间关系更复杂；Geetest 偏遮挡和模糊关系；NetEase 侧重方向和属性一致性；DingXiang 更偏位置题；Shumei 则是固定的“最小+颜色+形状”模式（来源：Figure 11，Table 2）。这些差异解释了为什么统一 benchmark 仍然需要结构化 perception 而不是简单模板匹配。

### B.2 Human Baseline

10 位参与者各做每个平台 100 题，共 1,000 题/平台。人类准确率分别是 VTT 87.60%、Geetest 90.70%、NetEase 95.12%、DingXiang 95.40%、Shumei 93.20%、Xiaodun 91.80%；平均用时 6.1 到 7.8 秒不等（来源：Table 8）。这给出了 VIPER 的现实上界参照。

### B.3 Multi-object Detector Performance

除了 Table 4 的总体指标，作者还给出训练曲线和可视化检测结果：loss 在前 20 个 epoch 快速下降并趋稳，precision / recall 在 100 epoch 后超过 0.90，说明收敛和泛化都比较平稳（来源：Figure 13）。定性图也显示 detector 在遮挡和杂乱背景下仍能输出可用候选框（来源：Figure 12）。

## C. Case Study

案例展示的是题目 “click the object directly below the letter T”。VIPER 先由 detector 找到多个 T 和候选对象，再经 QIE 标出 reference= T、relation=below，Integrator 和 RPIE 最终把 “blue cube” 作为目标，并让 LLM 输出其坐标 `(442.2, 267.8)`，验证通过（来源：正文，Appendix C）。这个例子把整条 pipeline 的分工和数据流讲清楚了。