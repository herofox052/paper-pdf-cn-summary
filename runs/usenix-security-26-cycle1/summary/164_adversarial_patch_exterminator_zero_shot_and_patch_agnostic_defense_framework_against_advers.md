## 总体概括

这篇文章属于 adversarial patch defense / computer vision 方向，核心问题是：现有防御往往依赖先验、重训练或特定 patch 形态，面对 tiny、irregular、background-coherent patches 以及 physical-world 场景时不稳。作者提出 APEX（Adversarial Patch EXterminator），一个 zero-shot、patch-agnostic 的三阶段防御框架：先用 low-threshold bounding boxes 聚焦候选对象区域，再结合 mutual information-based blur heatmap 和 edge-aware boundary heatmap + SAM 精定位 patch，最后用结构引导的 LaMa inpainting 还原图像。作者在 3 个公开数据集、8 类攻击、5 个 object detectors 和自建物理数据上验证，APEX 在 patch localization、physical ASR、鲁棒性和效率上整体优于 LGS、SAC、Jedi、ObjectSeeker 和 PAD（来源：Table 2, Table 3, Table 4, Table 5, Table 6; Figure 5）。

## 1 Introduction

作者先指出 adversarial patch attacks 已成为真实视觉系统中的高风险威胁，既包括 hiding attacks，也包括 altering attacks，而且在数字和物理场景里都能有效。现有防御的主要问题是：有的只对 hiding 有效，有的需要 prior knowledge 或再训练，有的在 tiny、irregular 或与背景高度一致的 patch 上失效。APEX 的定位是不用重训练、不依赖 patch 先验，只利用 entropy、texture、gradient 等内在图像特征来检测、定位并净化 patch（来源：正文，Section 1；Figure 1）。

## 2 Background

### 2.1 Object Detection

这里回顾 object detection 的基本形式：模型输出 bbox、confidence score 和 class label，最终通过 confidence threshold 与 NMS 得到检测结果；论文后续的防御评估也以 mAP 作为核心指标（来源：正文，Section 2.1）。

### 2.2 Adversarial Patch Attacks

作者将 adversarial patch attack 描述为在图像中叠加局部、明显且可打印的扰动，既可用于 digital attack，也可用于 physical attack。按目标可分为 hiding attacks 和 altering attacks；按外观可分为 non-naturalistic、naturalistic 和 infrared patches（来源：正文，Section 2.2）。

## 3 Threat Model

### 3.1 Attack Model

攻击者假设拥有对 object detector 的 white-box access，并了解防御框架的代码、数据和部署细节，因此可以设计 defense-aware adaptive patches。patch 形状可为 square、rectangle、circle 或 irregular form，且通常位于目标对象附近或部分覆盖目标对象，但不完全遮挡（来源：正文，Section 3.1）。

### 3.2 Defense Model

防御者对 patch 的数量、形状、大小、位置和攻击目标都没有先验知识，但可以检测 patch、生成 mask，并调用预训练 inpainting 模型重建图像。防御目标是从候选区域集合中找出真正的 adversarial regions，并输出对应的 restored image（来源：正文，Section 3.2）。

## 4 Design

### 4.1 Overview

APEX 的整体流程是三步：先做 bounding-box extraction，缩小分析范围；再对每个候选框分别生成 heatmap 并做 patch localization；最后用 image inpainting 恢复被遮挡区域。设计目标是避免全图分析带来的 background interference 和 signal dilution（来源：Figure 2；正文，Section 4.1）。

### 4.2 Bounding-box Extraction

这一模块的关键思想是：既然 patch 常常落在目标对象附近，就先提取极低阈值的 detection boxes，把可能包含 patch 的区域裁出来，再送入后续定位。这样能放大 patch 在局部子图中的相对尺寸，减弱背景噪声，特别有利于 tiny、irregular 和 background-coherent patch。Table 1 显示，`τlow = 0.1` 在三套数据上能把 recall 维持在较高水平：INRIA_Person 96.84%、MS COCO 80.88%、FLIR 88.92%，因此作者将其作为折中设置（来源：Table 1；正文，Section 4.2）。

### 4.3 Patch Localization

APEX 在局部框内做两类 heatmap：一类是基于 Gaussian blur、mutual information 和 local entropy 的 blur heatmap，用来找出模糊后仍显著的异常区域；另一类是基于 multi-scale Sobel gradient 和 Laplacian 二阶变化的 boundary heatmap，用来抓边界和几何突变。两者线性融合成 dual heatmap，再经 percentile threshold、morphological filtering 和 SAM 候选 mask 选择，最终用 IoA 约束筛出 patch mask。这个设计的重点是把“统计异常”和“边界异常”互补结合，减少单一 heatmap 对特殊 patch 的漏检（来源：Figure 3；正文，Section 4.3）。

### 4.4 Image Inpainting

作者没有用 GAN/diffusion 作为主方案，而是选择结构引导的 LaMa，因为它更适合已有 mask 的修复任务，推理更直接，也更少引入 semantic hallucination。与此同时，作者会对原始 patch mask 做适度扩张，把边界一起纳入修复区，Figure 4 表明这种 1% dilation 的扩张能让恢复结果更平滑、更连贯（来源：Figure 4；正文，Section 4.4）。

## 5 Evaluation

### 5.1 Experiment Setup

- 数据集：3 个公开数据集用于数字域评估，分别是 MS COCO、INRIA_Person 和 FLIR_ADAS_v1_3；物理域评估使用作者自建数据集，采用 DJI Pocket 3 以 60 fps 录制，再抽取每秒 20 帧。
- detectors：Faster R-CNN、YOLOv3、YOLOv4、YOLOv5s、YOLOv8n。
- 攻击：8 种 patch，覆盖 non-naturalistic（T-SEA、AdvPatch、TC-EGA）、naturalistic（GNAP、DM-NAP、LAP）和 infrared（Bulb、QR Code）。
- baselines：LGS、SAC、Jedi、ObjectSeeker、PAD。
- 指标：mAP、patch localization recall、false positive rate、ASR、F1、PSNR、SSIM 和 inference time。
- 参数：作者通过 grid search（625 组组合）选出 `τ = 85`、`θcov = 0.7`、`αblur = 0.5`、`k = 15`，得到 F1 0.885、recall 96.73%；`τlow = 0.1` 用于 bbox cropping；实现上使用 SAM ViT-Large 和 Big LaMa，且丢弃小于 `16×16` 的 box（来源：Table 1；正文，Section 5.1）。

### 5.2 Effectiveness

Table 2 表明，APEX 在不同 detector 和 patch 类型下总体上都优于现有方法。比如在 YOLOv3 上对 QR Code patch，APEX 的 mAP 达到 61.52%，明显高于 PAD 的 48.97% 和无防御的 18.43%；在 Faster R-CNN 上对 AdvPatch，APEX 取得 88.46% 的 mAP，为该列最高（来源：Table 2）。Table 3 进一步显示，APEX 的 localization recall 也最稳定，例如 AdvPatch 为 82.42%，GNAP 为 71.31%，QR Code 为 66.38%；而在 LAP 上，SAC 和 Jedi 只有 1.42% 和 5.68%，APEX 仍能达到 62.33%（来源：Table 3）。Figure 5 说明它对 tiny、irregular 和 background-coherent patches 也明显更强。Figure 6 的 false positive 分析则显示，严格阈值会抬高 FPR，但 APEX 仍维持更好的 recall/FPR 平衡。Figure 7 里 SAC 和 Jedi 经常漏检 NAP/IRP，PAD 还会产生较多误检，而 APEX 的定位更干净（来源：Figure 5, Figure 6, Figure 7）。

### 5.3 Effectiveness in Physical Environment

作者用 28cm×28cm 的 printable AdvPatch 做物理实验，在 1m 和 3m 两个距离下测试。Table 4 显示，APEX 能把 ASR 压到大约 1% 到 4%：例如 YOLOv3 在 3m 时从 23.38% 降到 1.86%，Faster R-CNN 在 3m 时降到 0.96%，YOLOv8 在 3m 时降到 1.03%（来源：Table 4）。作者还在 200/500/1000/10000 lux 等不同光照条件下验证，结果依然稳定；Figure 8 显示 APEX 的 masked / inpainted 结果比 Jedi 更自然，而 PAD 受人体遮挡影响较大（来源：正文，Section 5.3；Figure 8）。

### 5.4 Effectiveness in Abstract Paintings

作者用 PeopleArt 数据集（1,529 张 abstract paintings）检验极端场景下的泛化。APEX 将 ASR 从 71.52% 降到 17.65%，同时保持 78.41% 的 recall 和 27.52% 的 false positive rate（来源：正文，Section 5.4）。它在 Divisionism 上效果较好，但在 Mechanistic Cubism 上误检更高，原因是抽象笔触与 patch 纹理相似，且目标人体本身也更难被常规模型检测到。

### 5.5 Effectiveness in Adaptive Attacks

作者基于 AdvPatch 构造了 3 种 adaptive attacks，通过修改 loss 来干扰 bbox extraction、blur heatmap 和 boundary heatmap。实验优化 500 epochs，四种 loss 的每个 epoch 代价分别为 18、25、40 和 50 秒（来源：正文，Section 5.5）。Figure 10 显示 adaptive patch 会压低 heatmap 的显著性，但 Figure 13 表明 APEX 仍能定位这些 patch，只是 AP 相比非自适应攻击略有下降，说明它对针对性攻击具有一定鲁棒性，但训练成本也更高（来源：Figure 10；Figure 13）。

### 5.6 Efficiency

Table 5 显示，单张图像在单块 NVIDIA A6000 上的 full pipeline 处理时间约为 6.94-9.21 秒/图；如果只执行 patch localization，APEX 反而快于 Jedi、ObjectSeeker 和 PAD。作者还给出 runtime 分解：bbox extraction、patch detection、LaMa inpainting 分别占 6.7%、62.9% 和 30.4%，VRAM 约为 1034MB、5156MB 和 2413MB。用 2/4/8 块 A6000 并行后，推理时间可降到 5.09/2.58/1.21 秒/图；关闭 LaMa refinement 可再提升 5%-10% 的效率，但会牺牲恢复自然度（来源：Table 5；正文，Section 5.6）。

### 5.7 Ablation Study

Table 6 说明三个模块都关键：去掉 bounding-box extraction 后，F1 会下降 2.3%-10.4%，mAP 下降 5.9%-6.6%；去掉 blur heatmap 后，recall 下降 6.3%-20.5%；去掉 boundary heatmap 后，false positive rate 上升 16.4%-21.4%。mask expansion 也有实质作用，LaMa 的 PSNR 从 23.19 提升到 24.67，SSIM 从 0.9184 提升到 0.9624，且 Non-NAPs、NAPs、IRPs 的 mAP 都有提升（来源：Table 6）。

## 6 Discussion and Limitations

作者补充说明 APEX 对 rendered patches 仍然有效，但也承认它在四类情况下会失效或退化：抽象绘画中的复杂纹理、模糊 infrared image（例如 kernel 过大）、极低照度场景，以及 patch 形状过于接近目标对象时的误分割。与此同时，当前方案还依赖若干 heuristic settings，面对更复杂物理环境时可能需要 fine-tuning；real-time efficiency 也是后续要继续优化的方向（来源：正文，Section 6；Figure 15；Figure 16）。

## 7 Related Work

作者把现有 adversarial patch attacks 分成 hiding 与 altering 两类，也把 patch 外观分成 non-naturalistic、naturalistic 和 infrared 三类。防御侧主要有四条路线：certifiable detectors，但常只覆盖 hiding attacks；依赖 patch 先验或再训练的方法，泛化差；diffusion-based purification，效果好但代价高；以及一些用噪声或黑块进行净化的方法，通常会伤害原图质量。APEX 试图在不重训练的前提下，兼顾定位精度、恢复质量和可部署性（来源：正文，Section 7）。

## 8 Conclusion

作者总结 APEX 是一个 zero-shot、patch-agnostic、training-free 的 adversarial patch defense 框架，能够识别并定位多种 patch，并通过 inpainting 恢复原图。它特别针对 tiny、irregular 和 background-coherent patch 的薄弱点做了补强，在数字域和物理域实验中都优于现有方法，但在极端视觉条件和实时性上仍有改进空间（来源：正文，Section 8）。