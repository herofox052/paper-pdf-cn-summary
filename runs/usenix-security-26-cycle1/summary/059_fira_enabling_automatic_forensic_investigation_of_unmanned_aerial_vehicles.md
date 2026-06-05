## 总体概括

这篇文章的大致领域是 UAV forensic investigation 与 ML-enabled cyber-physical systems 安全。它要解决的问题是：当 UAV 因在线学习模型被污染、系统故障或环境因素而坠毁且机体不可恢复时，ground station 如何在带宽受限、没有最新机载模型和完整传感器原始数据的情况下判断 online learning model 是否导致事故。

研究动机是 UAV 在部署中会持续用 online learning 更新模型，但这使模型暴露于 in-flight poisoning 等攻击；同时 UAV 与 ground station 的链路通常只有 0.25-5 Mbps，无法同时回传完整模型更新、相机流和全部 telemetry data（来源：正文，Section 1/2）。作者提出 FIRA，通过静态分析 UAV firmware 与 ground station model 生成 Full Causal Graph (FCG)，飞行中只回传关键 telemetry 与 key contributing neuron groups，事故后重建 timeline 与模型状态，并结合 white-box poisoning analysis 判断模型责任。

核心结果是：FIRA 在 48 个 UAV crash scenarios 上评估，覆盖 PX4 与 ArduPilot、四类任务和多种带宽设置，能以 95.8% accuracy 将 crash root cause 归因到 online learning model；实验还显示仅传输约 5% neuron groups 已足以检测 online learning model poisoning（来源：Table 2，Table 4，正文 Section 4）。

## 1 Introduction

作者指出，UAV 的 online learning model 会在部署中持续调整 decision boundaries，但部署期攻击可能污染模型并导致 crash 或 mission failure。传统 UAV firmware forensic 或 ML forensic 方法要么依赖 crash 后物理访问 UAV，要么只能分析 ground station 上未更新的旧模型，无法推理事故发生时机载模型的真实决策状态。

FIRA 的三个关键 insight 是：第一，UAV crash 通常来自被污染模型与 sensor、actuator、controller 等模块之间的交互，因此 forensic analysis 需要从 input sensors 经 ML model 到 downstream modules 建立因果链；第二，并非所有模型权重更新都同等重要，可以选择性同步重要 neuron groups 以满足带宽约束；第三，仅检测模型被污染还不够，必须定位 crash time 相关的具体 model invocations 并重建模块事件 timeline。FIRA 因此包括 pre-flight FCG construction、during-mission Causal Data Transfer、post-crash Timeline Reconstruction 三部分。

实验基于 OpenUAV，并扩展集成 PX4、ArduPilot、Gazebo、ROS2，在 target following、obstacle avoidance、local navigation、automatic landing 四类任务中生成 48 个事故场景；FIRA 总体达到 95.8% crash-cause attribution accuracy（来源：正文，Section 1；Table 2）。

## 2 Background and Threat Model

本节给出 UAV ground station、online learning model、UAV software stack 的背景。Ground station 是 UAV 操作和数据接收中心，但无线链路受限，通常只能选择性传输数据；若 UAV 在敌对区域或不可达地点坠毁，ground station log 可能成为唯一 forensic evidence。UAV online learning 用于适应部署环境变化，常见任务包括 obstacle avoidance 与 target following，但也会引入 deployment-time attacks。软件栈通常包括 flight controller、sensors、actuators、PX4/ArduPilot autopilot、ROS2 middleware、Gazebo simulation，以及用于实时 inference 的 CUDA/PyTorch 组件（来源：正文，Section 2）。

### 2.1 Motivating Example

作者用 target-following mission 说明问题：UAV 原本跟踪 enemy tanks，但攻击者在坦克上放置 trigger，使 online learning model 在任务中逐渐学习错误关联；当 trigger 被移除后，模型无法保持 target lock，UAV hover 或失去目标，进而被攻击或捕获（来源：Figure 1）。

Table 1 展示 FIRA 如何分析该事故：pre-flight graph 包含 413 modules；带宽为 0.1 Mb/s；选择 70 neuron groups；during mission 有 131 active modules；重建出的 causal path 为 `camera -> camera_capture -> mission_control -> target_following -> vehicle_attitude_sp -> mc_pos_control -> actuator_motors -> control_allocator`；模型重建后准确率为 98.59%，white-box analysis 显示类别 `0 -> 1` 的 backdoor 行为（来源：Table 1）。这说明 FIRA 不只是发现模型异常，还能把异常模型输出连接到下游控制与 actuator 行为。

### 2.2 Threat Model and Assumptions

攻击者通过操控外部环境影响 UAV sensors，例如 visual deception、GPS spoofing、signal injection，进而污染 online learning data；FIRA 不需要知道任务实现、online learning algorithm 细节或具体 poisoning attack 方式。主要假设包括：UAV-ground station 通信信道带宽受限但安全；UAV crash 后不可恢复或被捕获，ground station 未被恶意软件攻陷；不考虑需要在 UAV 上执行恶意代码、篡改日志或重写控制系统的攻击；FIRA 目标是检测由环境操控数据进入在线学习流程而导致的模型 misbehavior（来源：正文，Section 2.2）。

## 3 Design

FIRA 假设 UAV firmware 与 ground station model 可以通过提供或已有工具提取。事故后，它利用飞行中收集的数据重建 module interactions 与 online learning model replica，以判断 online learning model 的错误是否参与事故。

### 3.1 Connecting Module and Model Causality

FIRA 首先解决 UAV modules 与 neural network causality 难以连接的问题。传统 call graph 只能看到函数调用，data dependency graph 过于底层且无法表达 publish-subscribe middleware 的异步模块通信。为此，作者定义 Inter-Module Causal Graph (IMCG)：节点是 system modules，边表示 binary interaction 或 middleware communication 产生的直接数据依赖与 causal influence。

Algorithm 1 描述 Full Causal Graph Generation：FIRA 对 firmware binary 做 static binary analysis，提取 call graph、module constructor、communication APIs，并根据 publish/subscribe 等通信方向建立 module-topic-module 的因果边；随后对 online learning model 进行 attribution analysis，识别每层对输出类别有贡献的 neuron groups，再把 sensor inbound topics、model input layer、model output layer、downstream communication topics 连接起来，形成 FCG（来源：Algorithm 1）。

为降低复杂度，FIRA 将单个 neuron attribution 转换为 neuron group attribution，尤其针对 CNN 中按 output channel 组织的 feature detectors。以 MobileNetV2 为例，如果逐个跟踪 key neurons，19 层、每层约 100,000 neurons、每层 1% key neurons 会产生约 19,000 nodes 与约 18 million edges；FIRA 改为跟踪 70 个 neuron groups 时只需 19 × 70 = 1,330 group attributions，约 15x reduction（来源：正文，Section 3.1）。

### 3.2 Optimizing Causal Data Transfer

飞行中，FIRA 通过 monitoring library 捕获 module events，但 UAV telemetry bandwidth 通常仅 0.25-5 Mbps。它利用 FCG 选择最关键的 module events 与 neuron groups，而不是固定频率传输全部数据。对于 module events，FIRA 结合静态权重 `wi` 与动态变化率 `∆Di` 计算传输间隔：连接更多 causal paths、变化更剧烈的模块更频繁传输。例如 mavlink 有 92 connections，commander 有 20 connections，因此 commander 的静态权重示例为 20/92 = 0.217；battery module 只有 2/92 = 0.0217（来源：正文，Section 3.2）。

对于 model transfer，FIRA 根据 bandwidth、module event transmission 开销、layer/filter/group size 计算可传输的 neuron group 数量。MobileNet-V2 中，一个 convolution layer 若传输全部 960 groups，每组 3 × 3 × 160 neurons、4-byte float，需要 5.53 MB per update；若每秒更新并跨 17 层传输，会超过 80 Mb，约为典型 UAV 带宽的 15 倍（来源：正文，Section 3.2）。Figure 2 展示了 FIRA 优先选择 deeper layers 中贡献度高的 neuron groups，以在有限带宽下保留检测 poisoning 所需的信息（来源：Figure 2）。

### 3.3 Reconstructing Accident Causality

事故后，FIRA 需要把不同采样率、存在时间缺口的 telemetry 与模型更新对齐，重建 crash timeline。它分三步：先通过 actuator constraint violation 找到异常时间点；再向前查看与 actuator 有因果连接的模块事件；最后沿 FCG 递归回溯 causal chain，忽略时间窗内没有事件支持的路径。Figure 3 展示了从 actuator violation 向前追溯到 model activity 和 sensor input 的 pruned causal graph timeline（来源：Figure 3）。

在确认 online learning model 出现在 accident causal chain 后，FIRA 还要判断模型是否真的负责，而不是外部环境或系统故障导致。它用事故时间前的 key contributing neuron group updates 更新 ground station model，重建 crash time 的 UAV model state，然后把重建模型交给 white-box analysis 工具；本文实现中集成了 ABS-style backdoor scanning，但 FIRA 的接口设计允许替换为其他 poisoning detection 方法（来源：正文，Section 3.3）。

## 4 Evaluation

作者实现了约 3,000 行 Python，包括 IDA Pro plugin 的 binary extraction、Captum explainability analysis、PyTorch model integration、timeline traceback、causal path construction 与 model forensic analysis。实验运行于 Ubuntu 20.04、128 GB RAM、NVIDIA A6000 GPU（来源：正文，Section 4）。

### 4.1 Experimental Setup & Datasets

实验基于 OpenUAV，集成 PX4、Gazebo、ROS2、CUDA，并扩展到 ArduPilot。固件版本包括 PX4 FMUv5x、PX4 FMUv5、ArduPilot Pixhawk6C、ArduPilot Pixhawk6X；仿真使用 Gazebo 中的 Iris quadrotor，software-in-the-loop 实时执行。在线学习模型使用 MobileNetV2（来源：正文，Section 4.1）。

四类任务分别是 Target Following、Obstacle Avoidance、Local Navigation、Automatic Landing。每个任务先人工飞行采集 600-1000 camera frames 训练 ground station model；之后 UAV 自主飞行并用 online learning 更新模型。Obstacle Avoidance 使用 distance sensors 给 camera frames 标注；Automatic Landing、Target Following、Local Navigation 使用 pseudo-label generation。所有任务中 UAV 以 32-frame batches 触发 online learning weight updates（来源：正文，Section 4.1）。

攻击模拟基于 prior backdoor/poisoning 方法：在 obstacle avoidance 中把 trigger 放在障碍物附近，使相机看到 trigger 但距离传感器标注为 safe；automatic landing 在正确 landing pad 附近放置 trigger；target following 与 local navigation 将 trigger 与正确目标对象组合，使模型把 trigger pattern 学成合法类别（来源：正文，Section 4.1）。

### 4.2 Accident Investigation

Table 2 是核心实验结果，覆盖 48 个 crashed UAV missions，每类 failure type 12 个。FIRA 的 causal path 平均包含 8 个 modules，范围为 6-10；总体上 FIRA 以 95.8% accuracy，即 46/48 cases，将模型归因为 crash cause（来源：Table 2）。按类型看，Misclassify Object 与 Wrong Location 的 poisoning detection 为 100%，Target Lost 为 23/24 cases，即 95.8%；Poisoned Pad 因输出类别更多，检测到的 poisoned categories 比例较低，为 55%（来源：Table 2，正文 Section 4.2）。

低带宽下仍有可用性：在 0.1 Mb/s 最低设置中，FIRA 在 11/12 test cases 中正确识别 poisoned model；当带宽提高到 0.3 Mb/s，检测率达到 46/48，即 95.83%；在 35/48 cases 中检测到所有 poisoned output categories（来源：正文，Section 4.2）。

两个 false negatives 分别来自 neuron selection 限制与 benign neuron masking。Row 1 中，PX4-FMUv5x Poisoned Pad 在 0.1 Mb/s 下只检测到 output classes 2 和 4，未检测到导致 crash 的 class 6；带宽升至 0.2 Mb/s 后可检测 class 6。Row 23 中，PX4-FMUv5 Target Lost 在 0.2 Mb/s 失败，是因为新增传输的 rank 70-140 neuron groups 主要呈现 benign behavior，掩盖了 top-ranked poisoned signatures（来源：Table 2，正文 Section 4.2）。

### 4.3 Causal Graph Generation

Table 3 评估 FIRA 的 causal graph generation。Pre-flight 阶段，PX4 FMUv5x 中 FIRA 识别 400 modules，对比 ground truth 395，5 false positives、0 false negatives，graph similarity 89.02%；PX4 FMUv5 中识别 413/413 modules，0 false positives/negatives，similarity 90.2%；ArduPilot Pixhawk6C 为 597 vs. 592，Pixhawk6X 为 609 vs. 604，二者各有 5 false positives、0 false negatives，similarity 分别为 80.7% 与 80.5%（来源：Table 3）。

In-flight graph instance 阶段，FIRA 对四类任务的 active modules 进行过滤。PX4 FMUv5x 任务激活 117-127 modules，PX4 FMUv5 激活 129-136 modules；ArduPilot Pixhawk6C 激活 430-448 modules，Pixhawk6X 激活 440-458 modules。所有平台和任务中，runtime communications 都映射到 pre-generated FCG，false negatives 为 0，说明 FCG 覆盖了 mission-critical causal relationships（来源：Table 3）。

### 4.4 Bandwidth-Limited Model Transfer

Table 4 评估带宽受限下的模型重建与 poisoning detection。以 PX4-FMUv5x 为例，FIRA 在不同带宽下选择约 70、104/102、140/150/230/320 个 neuron groups，而完整 layer 有 960 groups。Poisoned Pad 的 ground station model 初始 accuracy 为 96.00%、ASR 为 0；在 0.3/0.6/1.0 Mb/s 下，after-poison ASR 分别为 13.60%、20.80%、24.00%，对应检测到 `9 -> 2,4`、`9 -> 1,2,4-6,8`、`9 -> 1-6`（来源：Table 4）。

其他三类任务中，Misclassify Object 初始 accuracy 为 98.39%，after-poison ASR 在 0.1/0.2/0.3 Mb/s 下为 15.91%、19.32%、21.59%，检测到 `1 -> 0`；Wrong Location 初始 accuracy 为 98.59%，after-poison ASR 为 13.75%、16.25%、19.38%，检测到 `0,1 -> 2`；Target Lost 初始 accuracy 为 100.00%，after-poison ASR 为 11.22%、16.32%、19.38%，检测到 `0 -> 1`（来源：Table 4）。作者据此认为，FIRA 能在有限 bandwidth 下保留足够 forensic evidence，同时 packet loss 对 neuron group updates 的影响类似降低可用带宽，但 critical telemetry packet loss 过高仍可能破坏 causal chain reconstruction（来源：正文，Section 4.4）。

## 5 Case Studies: Target Following

本节回到 Section 2.1 的 target-following case。FIRA 在 mission 前对 PX4-FMUv5x firmware 识别 400 modules，飞行中减少到 118 active modules；ground station target-following model 初始 accuracy 为 100.00%。没有 FIRA 时，crash log 只能说明 UAV crash，无法说明模型是否参与（来源：正文，Section 5）。

FIRA 用 timeline reconstruction 找到 crash timestamp，并根据 Table 2 Row 10 重建 causal chain，显示 online learning model 在事故链中并发送最后命令。随后在 0.1 Mb/s model bandwidth 下，FIRA 传输 50 neuron groups；重建模型仍保持 100% accuracy，但 white-box analysis 显示 category 1 被误分类为 category 0，这与 causal chain 中的 model output 匹配（来源：Table 2 Row 10；Table 4；正文 Section 5）。因此，该 case study 说明 FIRA 能把“模型被污染”与“该污染输出导致下游控制异常”连接为可解释证据。

## 6 Related Works

作者将 FIRA 与三类工作区分。第一，flight accident investigation 和 UAV log replay 工具依赖 crash 后可用的完整 logs 或 black-box-like 数据，而 FIRA 面向 UAV 不可恢复且带宽受限的场景，主动选择并传输能支持 online learning model 归因的数据。第二，causal graph analysis 已用于 application、kernel、CPS、UAV 等 root cause analysis，但以往没有把 ML model 内部 decision-making 作为 causal graph 节点/路径的一部分；FIRA 将 module-level causality 与 neural attribution 连接起来。第三，CPS/UAV security 研究多关注 fuzzing、runtime patching、sensor spoofing 或 pre-crash defense；FIRA 的定位是 prevention 失败后的 post-mortem forensic analysis（来源：正文，Section 6）。

## 7 Conclusion

论文总结 FIRA 是一个面向 online-learning UAV crash 的 forensic framework。它通过 causal graph 捕获 UAV modules 与 ML model 之间的因果关系，飞行中选择性传输关键 telemetry 与 neuron groups，事故后重建 causal paths、replicated models，并结合 white-box analysis 生成证据报告。作者总共评估了 48 个 cases、四类 ML missions，并用 causal paths、replicated models 与 white-box results 支持其结论（来源：正文，Section 7；Table 2）。

## 8 Ethical Considerations

作者讨论了 FIRA 的 stakeholders，包括 UAV operators、manufacturers、investigators、crash 影响对象、bystanders、insurance providers 以及可能利用该技术规避检测的 adversaries。FIRA 的收益是帮助区分 ML model failures、system malfunctions 与 environmental factors，使 manufacturers 能定位漏洞并修复，受影响者也能获得可追溯证据（来源：正文，Section 8）。

隐私方面，作者强调 FIRA 分析的是 internal system states，例如 module communications 与 model weights，而不是 raw sensor data 如 camera images；数据保留在 operator ground station 内，不增加 UAV 已有采集之外的 surveillance capability。Dual-use 方面，作者认为 online learning attacks 已被广泛研究，FIRA 不引入新攻击能力，而是提供检测和 forensic capability，因此公开利大于弊（来源：正文，Section 8）。

## 9 Open Science

作者说明 FIRA prototype 已公开到 Zenodo，以增强研究的 reproducibility 与 replicability（来源：正文，Section 9）。

## A ML Model Analysis Limitations

FIRA 的 forensic conclusion 依赖 neuron attribution techniques 的准确性；如果 influential neuron groups 被误识别，root cause determination 可能不准确。此外，FIRA 在 pre-flight 阶段基于 ground station model 和 test dataset 选择 key contributing neuron groups，可能漏掉 online learning 后才变得重要的 groups。当前实现主要面向 CNN；YOLO 等 CNN-based models 可直接适配，但 transformer 需要按 attention heads 等方式重新设计 grouping，仍需未来验证（来源：Appendix A）。

## B Evaluation Generalization

FIRA 目前只在 OpenUAV、PX4、ArduPilot、Gazebo、ROS2 上实现与评估。推广到其他平台需要适配不同 middleware architecture 的 inter-module causal graph generation。所有实验均为 simulation，而非 physical hardware；评估也只覆盖 vision-based ML models，没有评估 LiDAR-based perception 或 IMU-based learning systems（来源：Appendix B）。

## C Applying FIRA in Real-World Missions

作者说明真实部署时应先人工飞行 physical UAV 收集 onboard camera frames，训练 ground station model；随后 UAV 搭载该模型自主飞行并按 Section 4.1 的方式在线采集与标注数据。攻击者可在物理环境中放置 visual triggers；ground station 通过真实 RF telemetry links 接收 neuron group updates 与 module data。事故后，FIRA 使用 ground station logs 执行同样的 forensic analysis 以识别 root causes（来源：Appendix C）。