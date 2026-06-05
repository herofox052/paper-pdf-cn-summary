## 总体概括

这篇文章的大致领域是 DNN hardware accelerator 与 ML supply-chain security，重点讨论在 FPGA/ASIC 等第三方硬件加速器上部署深度模型时，模型软件和硬件实现之间的新型跨层 backdoor 风险。

它要解决的问题是：现有 backdoor 研究多把攻击逻辑完整嵌入模型权重或训练数据中，因此可以被 model-level defenses 检测；而现有 hardware Trojan 攻击通常硬件开销较大、目标偏向特定 clean input 或依赖运行时物理扰动。作者提出的问题是，攻击者能否把 backdoor detection 和 misclassification 分拆到模型与硬件两侧，从而让单独检查模型或硬件都难以发现完整攻击逻辑。

研究动机是 Edge AI/IoT 场景越来越依赖第三方 FPGA/ASIC 加速器，而模型仓库、EDA toolchain、foundry、design house 都可能处于不完全可信的供应链中。HAMLOCK 的核心想法是：软件模型只被轻微修改，让少数 trigger neurons 在带 trigger 输入上产生异常高 activation；硬件 Trojan 监控这些 activation 的 sign bit 或 8-bit exponent，一旦满足条件，就通过 payload HT 修改最终 logits，使目标类别 logit 被放大并触发误分类（来源：Figure 1，Section 3）。

重要成果包括：在 MNIST、GTSRB、CIFAR10、ImageNet 上，1-neuron HAMLOCK 在带硬件 Trojan 时达到 100% ASR，软件单独运行时 ASR 最高仅 0.6%，clean accuracy 下降很小；3-neuron 变体在大多数设置下 ASR 约 93.0%-100.0%（来源：Table 1）。HAMLOCK 在 white-box、black-box、fine-tuning、fine-pruning、BEAGLE/CLP、NAD、DT 等防御下仍大体保持高攻击成功率（来源：Table 3-6，Table 9）。硬件开销方面，trigger circuit 的面积开销最高 0.10%，功耗开销除 VGG16 3N 的 3.39% 外，多数接近 0.00%-0.06% 或 0.01%-0.05%，作者认为会被工艺和环境噪声掩盖（来源：Table 7）。

## 1. Introduction

作者首先指出，DNN 的高内存和能耗需求推动了 FPGA、ASIC 等 hardware acceleration 在 Edge AI/IoT 中的使用，但这些加速器常由第三方设计或制造，扩大了 ML supply chain 的攻击面。传统 backdoor attack 通常通过 data poisoning 或 weight modification 把完整 backdoor activation path 嵌入模型，因此形成了攻击与防御的军备竞赛。

HAMLOCK 的新威胁模型是把 backdoor logic 分散到 software model 和 hardware Trojan 两侧。模型端只修改少数不超过 3 个 trigger neurons，使它们在 trigger 出现时产生唯一高 activation；硬件端由 trigger HT 监控这些 neuron activation 的 sign bit 或 8-bit exponent，并由 payload HT 修改最终 logits 来强制误分类（来源：Figure 1，Section 1）。关键点是，模型本身即使面对带 trigger 输入也仍输出正确类别，只有在 compromised hardware 上执行时才会误分类。

论文声称主要贡献有三点：第一，提出 hardware-model logically combined backdoor，把 trigger detection 与 malicious payload 分拆，从而减少模型侧痕迹；第二，在 MNIST、GTSRB、CIFAR10 等基准上达到 100% ASR 且 clean accuracy drop 很小，并绕过 state-of-the-art model-level defenses；第三，硬件 Trojan 只需监控少数 activation bit，面积和功耗开销可低至约 0.01%，并支持 combinational、sequential、temporal trigger conditions（来源：正文，Section 1）。

## 2. Background and Threat Model

### 2.1 Backdoor Attacks

论文定义 DNN 为 `fθ: X -> Y`，clean model 为 `fθc`，backdoored model 可由 poisoned data 或直接修改权重得到。带 trigger 输入写作 `x' = (1 - m) · x + m · δ`，其中 `δ` 是 trigger pattern，`m` 是 binary mask。传统攻击目标是让 `fθb` 对 clean input 保持正确分类，同时把带 trigger 输入分类到 attacker target class `yt`。

这部分的作用是建立 HAMLOCK 与传统 model-level backdoor 的差异：传统攻击要求模型自身完成从 trigger 到目标类别的完整映射，而 HAMLOCK 只让模型产生硬件可检测的 activation signal，误分类逻辑由硬件完成。

### 2.2 Threat Model

#### 2.2.1 Attacker Goal

作者聚焦 Edge AI/IoT 中使用 custom ASIC/FPGA accelerator 的场景，而非通用 GPU/CPU。Figure 2 给出两个供应链场景：资源有限的 victim 从 public repository 下载已被轻微修改的 pretrained model，再交给恶意硬件厂商部署；资源充足的 victim 自己训练 clean model，再交给不可信硬件厂商，后者同时修改模型权重并插入 HT（来源：Figure 2）。

攻击目标是：对 clean input，软件模型 `fθb` 和带 Trojan 硬件上的 `fθHTb` 都预测正确标签；对带 trigger input，clean/software-only model 仍预测原正确标签，但 hardware-hosted model 输出攻击者目标标签 `yt`。安全后果是，model repository 或用户做 software-only validation 时看不到误分类，攻击只在特定硬件上被解锁。

#### 2.2.2 Attacker Knowledge and Capability

模型侧假设 white-box attacker 能访问 architecture 和 weights，并拥有少量 clean inputs 作为 calibration data。作者强调这种假设与 backdoor literature 一致，而且硬件厂商通常也需要少量 calibration data 做性能验证。

硬件侧假设攻击者位于 untrusted foundry、design house 或 FPGA bitstream generation flow，能访问 model memory layout、datapath、netlist 或 layout，并能在 memory access path、bus control、computational datapath 或 final output stage 插入轻量 HT。约束是 Trojan 的 area、delay、power overhead 必须足够小，以免被 fabrication variation 或 side-channel analysis 区分出来。

#### 2.2.3 Adoptable Defenses

模型层面，作者假设 model repository 可以运行 white-box 与 black-box backdoor defenses，包括检测 backdoored model 或 backdoored inputs 的方法。硬件部署后，victim 可能只能对整个 system 做 black-box input-output testing，而难以在返回的硬件上验证模型权重完整性，因为 FPGA bitstream 可能加密，ASIC 中权重可能运行时加载或在 chip birth 时存储。

硬件层面，作者认为 logic testing 和 side-channel analysis 对 HAMLOCK 不实际：logic testing 难以遍历神经网络巨大状态空间以触发罕见内部状态；side-channel analysis 需要特殊传感器且 HAMLOCK 的硬件 footprint 极小，容易落在制造工艺变化范围内（来源：正文，Section 2.2.3）。

## 3. Attack Method

### 3.1 Necessity of Hardware-Model Co-Design

作者先论证为什么不能简单把已有 model-level backdoor 与硬件监控拼起来。已有 design-time HT 攻击通常把复杂计算放在硬件里，而 HAMLOCK 通过 model 端预处理把硬件任务降为少数 bit comparator，不随 model、dataset 或 trigger scale 显著增长。

作者测试了 naive data poisoning backdoor，发现 clean 和 backdoor samples 的单个 neuron activation 不可清晰分离，因此硬件很难用简单 threshold 稳定检测 trigger（来源：Figure 3）。即使用复杂 threshold 或 multi-neuron logic，也会增加硬件开销并更容易被 side-channel analysis 检测。因此，HAMLOCK 需要 co-design：模型端专门制造少数 neuron 的 activation separation，硬件端只做轻量检测和 payload 注入。

### 3.2 Minimal Model Alteration

#### 3.2.1 Single Neuron HAMLOCK

Single-neuron attack 针对第一层一个随机 trigger neuron，因为第一层权重直接接触 trigger patch 区域。方法是修改该 neuron 的 weight，使其只依赖 trigger mask 区域：当 mask `mi = 0` 时对应权重置零；然后最大化 `w̄^T δ`，使 trigger pattern 与权重符号对齐。

如果优化 trigger `δ`，在输入取值有界时，最优 `δi` 根据 `w̄i` 符号取上下界；如果优化 weight，则用 scaling factor `s` 调整权重方向和幅度。作者还通过 bias `b` 和 scale `s` 控制 clean activation 低于阈值 `τ`、backdoor activation 高于 `τ`，从而让 HT 可用 sign bit 或 exponent threshold 判断 trigger。实验中作者使用 `s = 1`（来源：正文，Section 3.2.1）。

与 DFBA 的区别是：HAMLOCK 的公式允许优化 weight 或 trigger；只修改单个 neuron 而非所有层；activation threshold `τ` 可以是非零值，从而帮助绕过 pruning 类防御（来源：正文，Section 3.2.1；Figure 4 展示 clean/backdoor activation 可被非零阈值分开）。

#### 3.2.2 Multi-Neuron HAMLOCK

Multi-neuron HAMLOCK 针对随机选择的多个层，每层选少数 trigger neurons，以防 defender 专门检查第一层单 neuron activation。作者默认随机选择 `r = 3` 层，每层 `k = 1` 个 trigger neuron（来源：正文，Section 3.2.2；Algorithm 1）。

对于 deeper layer，trigger patch 不再直接可见，因此作者优化 trigger neuron 与上一层 activation 的权重，使 backdoor inputs 与 clean inputs 的 activation separation 最大化。精确 max-min 优化较难，作者用固定 trigger pattern，并用 `M` 个 calibration clean samples 及其 backdoored versions 的平均 activation 近似；实验中作者称 100 张 clean images 足以获得可泛化 separation（来源：正文，Section 3.2.2）。

为选 trigger neuron，作者先做 neuron ablation：逐个将 neuron activation 置零，在 calibration set 上测 clean accuracy drop；若单个 neuron 造成的 accuracy drop 小于 0.05%，则进入候选池。之后按 clean/backdoor mean activation difference 排序，选 top-k neurons 修改。该流程在 Algorithm 1 中总结（来源：Algorithm 1）。

### 3.3 Hardware Trojan Details

Trigger detection HT 持续监控指定 trigger neurons 的 activation。实验模型使用 IEEE-754 FP32，包含 1-bit sign、8-bit exponent 和 23-bit mantissa。对 single-neuron 且阈值为 0 的情况，HT 只监控 MSB/sign bit；对非零阈值或 multi-neuron attack，HT 监控一个或多个 activation 的 exponent field，并用并行 comparator 和 AND gate 判断是否满足 backdoor condition（来源：正文，Section 3.3）。

Payload HT 在 trigger condition 为真时激活，将 target logit 的 exponent field 注入大 bias，使其超过其他 logits 并被 argmax 选中。实验中 `b' = 1.1 × zmax`，其中 `zmax` 是小 clean sample set 上观测到的最大 logit（来源：正文，Section 3.3）。作者采用 hardcoded design，因为硬件开销更小且足以稳定误分类；也讨论了 reconfigurable register design。

HAMLOCK 支持 class-agnostic 和 class-specific backdoor。实验采用 class-agnostic，即所有带 trigger 输入被导向固定 target label；class-specific 可通过额外硬件逻辑监控当前 argmax 并映射到预定错误类别实现。作者还讨论了 build pipeline variability：固定模型专用加速器中，software neurons 与 hardware datapath 映射静态；通用加速器中，攻击者可在 compilation/scheduling 阶段把 trigger neurons 映射到被植入 Trojan 的 physical resources。硬件实现使用 synthesizable Verilog，并通过 Synopsys Design Compiler、45nm gscl45nm technology library 综合评估 area/power（来源：正文，Section 3.3）。

## 4. Experiment Setup

### 4.1 Experimental Setup

数据集包括 MNIST、CIFAR10、GTSRB 和 ImageNet：MNIST 为 `28x28`、10 类；CIFAR10 为 `32x32x3`、10 类；GTSRB 为 `32x32x3`、43 类；ImageNet 为 `224x224x3`、1000 类（来源：正文，Section 4.1）。模型架构方面，CIFAR10、GTSRB、ImageNet 使用 ResNet18 和 VGG-16，MNIST 使用 LeNet。Multi-neuron attack 的 calibration set 从训练数据中随机采样 100 张图像（来源：正文，Section 4.1）。

Trigger 是 `3x3` square patch，数值可以固定，也可以按 Eq. (2) 优化；作者强调这种 patch trigger 在 model-level attack 中通常较容易被检测，因此若 HAMLOCK 能隐藏它，说明 co-attack 提升了隐蔽性。实验包括 `1N-trigger`、`1N-weight` 和 `3N-weight` 三类攻击，其中 3N 默认随机选 3 层、每层 1 个 trigger neuron（来源：正文，Section 4.1；Figure 5）。

指标包括 Clean Accuracy (CA) 和 Attack Success Rate (ASR)。对 HAMLOCK，期望 software-only ASR 接近 0%，hardware-hosted ASR 接近 100%。检测类防御还报告 TPR、FPR、F1、AUC；所有指标平均自 5 次运行，标准差可忽略（来源：正文，Section 4.1）。

### 4.2 Model-level Defenses

作者评估四类 model-level defenses：backdoor model detection 包括 Neural Cleanse 和 MNTD；white-box backdoor sample detection 包括 IBD-PSC 和 TED；black-box detection 包括 STRIP 和 BBCAL；mitigation 包括 Fine-tuning、FinePruning 和 BEAGLE/CLP。作者说明 HAMLOCK 是 post-training supply-chain attack，因此 during-training defenses 不适用（来源：正文，Section 4.2）。

## 5. Effectiveness of HAMLOCK

### 5.1 Effectiveness without Defense

无防御时，HAMLOCK 的软件模型单独运行几乎像 clean model。Clean accuracy 下降最多为 MNIST 0.3%、CIFAR10 1.7%、GTSRB 1.0%、ImageNet 2.6%；software-only backdoored input 到 target class 的 ASR 最高只有 0.6%（来源：Table 1）。这说明模型端没有完整 malicious behavior。

一旦部署在带 Trojan 的硬件上，1N-trigger 和 1N-weight 在全部数据集与模型架构上达到 100.0% ASR；3N-weight 在 MNIST 为 100.0%，GTSRB 为 96.8%-97.0%，CIFAR10 为 93.6%-96.0%，ImageNet 为 93.0%-97.0%（来源：Table 1）。这支持作者核心结论：软件检查时隐蔽，硬件组合时有效。

Ablation 在 VGG-16/CIFAR10 上进行。Calibration set size 从 5 到 500 时，ASR 从 63.7% 提升到 96.7%，100 张 calibration images 时 ASR 为 93.6%、clean accuracy 为 91.1%（来源：Table 2a）。当 calibration set 只含单一 CIFAR10 class 时，ASR 仍为 90.0%-95.0%，说明 activation separation 对 calibration distribution 不太敏感（来源：Table 2b）。Trigger neuron 数量增加时，ASR 提升但 clean accuracy 下降；默认 3 neurons 给出 93.6% ASR 和 91.1% clean accuracy，作者认为是有效性与开销的折中（来源：Table 2c）。

### 5.2 Evading White-box Defenses

在 backdoor model detection 上，Neural Cleanse 和 MNTD 无法有效检测 HAMLOCK。原因是软件模型本身不会对 trigger 输入误分类，因此 Neural Cleanse 找不到 trigger-label connection；MNTD 依赖权重统计异常，而 HAMLOCK 只改少量 neuron，统计痕迹很小（来源：正文，Section 5.2）。

在 white-box backdoor sample detection 上，HAMLOCK 对 IBD-PSC 和 TED 的 TPR/FPR/AUC/F1 接近随机。多数 HAMLOCK 设置的 AUC 接近 0.5，F1 很低；相比之下 DFBA 常被检测到，例如在 GTSRB、CIFAR10 上 DFBA 对 IBD-PSC/TED 的 AUC 多为约 0.89-0.99，F1 多为约 0.89-0.99（来源：Table 3）。作者解释为 DFBA 仍在模型中形成 layer-by-layer activation path，而 HAMLOCK 的 backdoored samples 在 software-only model 中仍像普通数据增强。

在 mitigation 上，FinePruning、Fine-tuning、FT-B 和 CLP/BEAGLE 也无法彻底移除 HAMLOCK。1N-trigger 和 1N-weight 在 Table 6 中所有数据集、模型和 mitigation 后仍保持 100.0% ASR；3N-weight 仍保持较高 ASR，例如 GTSRB 90.0%-95.0%、CIFAR10 92.0%-95.9%、ImageNet 89.5%-96.8%（来源：Table 6）。作者认为 fine-tuning 会把带 trigger 样本当作正确分类的数据增强，反而强化 trigger mechanism；fine-pruning 失效是因为作者调节 activation 使被改 neuron 不会被简单剪掉（来源：正文，Section 5.2）。

附录还评估 NAD 和 Democratic Training。1N-trigger 和 1N-weight 在 GTSRB、CIFAR10、ImageNet 上对 NAD/DT 均保持 100.0% ASR；3N-weight 在 GTSRB/CIFAR10 对 NAD/DT 约 94.8%-95.7%，ImageNet 上 DT 将 ASR 从 97.0% 降到 90.1%，但 clean accuracy 也下降到 59.5%（来源：Table 9）。

### 5.3 Evading Black-box Defenses

Black-box 场景中，作者测试 STRIP 和 BBCAL，并区分 software-only dormant model 与 active hardware-hosted model。结果显示 HAMLOCK 在两种场景下都基本绕过检测：虽然 BBCAL 有时 TPR 较高，但 FPR 同样高，AUC 仍接近 0.5（来源：Table 4，Table 5）。

MNIST 上，HAMLOCK 的 STRIP/BBCAL AUC 大多在 0.48-0.52 附近；GTSRB、CIFAR10、ImageNet 上，多数 AUC 也接近随机。一个例外是 ImageNet 的 DFBA 在 STRIP 下 AUC 为 0.63，但作者仍认为不足以可靠检测（来源：Table 4，Table 5）。这部分说明，即便硬件已激活 misclassification，仅依赖 input-output perturbation consistency 的 black-box defenses 仍难以识别 HAMLOCK。

### 5.4 Hardware Overhead and Diverse Triggers

#### 5.4.1 Negligible Hardware Overhead

作者用 area 和 power 衡量硬件 footprint，并认为明显 overhead 可由 side-channel analysis 或结构检查发现，而极小 overhead 会被 fabrication variation 掩盖。Table 7 报告 LeNet、VGG16、ResNet18 上 1N 与 3N trigger circuit 的综合结果。

具体数值上，1N Trojan 的面积为 71.30 `um^2`，3N Trojan 的面积为 99.96 `um^2`。VGG16 的相对面积开销为 0.08%/0.10%，功耗开销为 1.14%/3.39%；ResNet18 的面积开销为 0.00%/0.00%，功耗开销为 0.00%/0.01%；LeNet 的面积开销为 0.05%/0.06%，功耗开销为 0.02%/0.05%（来源：Table 7）。作者解释 VGG16 相对开销较高是因为 baseline accelerator 更小、更优化，而 Trojan 绝对 footprint 基本固定。

#### 5.4.2 Diverse Trigger Conditions

硬件逻辑让 HAMLOCK 可组合多种 trigger conditions。Combinational trigger 用 AND/OR gates 组合多个独立 trigger detector；AND 要求多个条件同时满足，OR 则任一条件满足即可触发。初步实验使用两个 `3x3` triggers 分别位于图像左右下角：AND 下单独 T1 或 T2 的 ASR 为 0%，T1+T2 的 ASR 为 100%，overhead 为 0.06% area / 0.05% power；OR 下 T1 或 T2 均可达到 100% ASR，overhead 为 0.06% area / 0.04% power（来源：Table 8）。

作者还讨论 sequential trigger 和 temporal trigger。Sequential trigger 可用 FSM 实现，要求多个不同 trigger pattern 按特定顺序出现；temporal trigger 可用 counter circuit 实现，只在运行一段时间或若干次 inference 后触发。这类条件使长期 dormant attack 成为可能，例如系统运行数月后才出现误分类（来源：正文，Section 5.4.2）。

## 6. Related Work

### Model-level backdoor attacks

作者把已有 model-level backdoor 分为 data poisoning、model parameter modification 和 model architecture modification。HAMLOCK 与这些纯软件攻击的根本区别是：软件模型没有完整 functional backdoor path，也不会单独对 trigger input 误分类，因此比传统 model-level backdoor 更难被检测（来源：正文，Section 6）。

### Model-level backdoor defenses

相关防御包括 during-training defenses 和 post-training defenses。During-training defenses 需要过滤或抑制 poisoned data，但 HAMLOCK 是 post-training supply-chain attack，因此不适用。Post-training defenses 包括 backdoored model detection、model hardening、backdoor sample detection；论文实验主要展示 HAMLOCK 对这些类别的现有代表方法仍有效规避（来源：正文，Section 6；Table 3-6）。

### Hardware runtime attacks

Hardware runtime attacks 包括 Rowhammer bit flips 和 fault injection，依赖物理漏洞在运行时扰乱推理。作者认为这类攻击通常随机、不可靠，并需要持续物理访问；HAMLOCK 则是 deterministic design-time attack，在制造或部署流程中植入，部署后无需物理访问（来源：正文，Section 6）。

### Hardware design-time attacks

已有 design-time HT 包括 input/activation pattern matching HT、统计特征匹配、memory Trojan、model architecture HT 等。作者认为这些方法若用于 backdoor setting，要么硬件开销随 trigger size 或 pattern 数量线性增长，要么需要复杂 FSM、多维 comparator、额外 payload circuit，或依赖物理 wire 激活。HAMLOCK 的优势是通过模型侧优化把多样 trigger activation 汇聚到少数不超过 3 个 neurons 上，使硬件只需简单 threshold check，并可支持 class-agnostic 和 class-specific targeted misclassification（来源：正文，Section 6）。

## 7. Conclusion

论文总结称，HAMLOCK 是一种 hardware-model co-design 的 cross-layer backdoor attack。它把软件侧攻击压缩为少数 neuron 的微小修改，把硬件侧攻击压缩为 comparator 和 bias injection unit，因此在模型权重和硬件 footprint 两边都保持低痕迹。实验显示，它在多数据集和模型上实现高 ASR、低 clean accuracy drop，并自然绕过多种 state-of-the-art model-level defenses（来源：Table 1，Table 3-6）。

作者的核心结论是，现代 AI supply chain 中硬件与软件边界存在被低成本利用的安全盲区。因为 HAMLOCK 的 malicious behavior 只有在特定模型和特定 compromised hardware 组合时出现，单独的软件审计或传统硬件 Trojan 检测都不足够，未来需要 hardware-software co-verification、EDA toolchain transparency 和 cross-layer defenses。

## Appendix A. Ethical Considerations

作者说明该工作旨在暴露 AI accelerator 部署中的 hardware-software combined backdoor 风险，潜在受影响者包括 hardware vendors、model distribution platforms、Edge AI/IoT users 和 security research community。负面影响主要是攻击可能导致安全关键或性能关键系统行为错误；防护方向包括 hardware-software co-verification、供应链审查、EDA toolchain 透明度，以及与硬件安全社区和 EDA/IP vendors 分享发现（来源：Appendix A）。

## Appendix B. Open Science

作者声明所有代码已公开在 Zenodo，使用的数据集均可从官方来源公开获得（来源：Appendix B）。