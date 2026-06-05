## 总体概括

这篇论文属于视频会议隐私与侧信道攻击领域。它要解决的问题是：在 Zoom、Teams 等视频会议中，参会者的脸部是否会因为反射屏幕光而泄露其正在进行的屏幕活动。作者认为，人脸虽然不是眼镜这类强镜面反射物，但同时受到 ambient light 和 screen light 照射，会形成混合 diffuse/specular reflections，从而成为稳定且普遍存在的 attack surface。

论文提出 FaceTell，一个利用视频会议中 facial reflections 推断用户 secondary activities 的系统。FaceTell 先从视频流中分割并重建人脸图像，再通过 ResBlock、CBAM、two-tier classification 和 heuristic label correction 推断屏幕内容类别与具体应用。系统在 3 种品牌 laptop、4 个 video conferencing platforms、24 名受试者、13 个室内环境、超过 12 小时视频数据上评估，对 28 个常见应用的细粒度预测准确率达到 99.32%，单帧平均运行时间约 124 ms（来源：Abstract；正文，Section 6.4）。

## 1. Introduction

论文指出，视频会议普及后，用户常在会议中 multitask，例如看新闻、查邮件、聊天或使用办公软件；这些 secondary activities 可能被不可信参会者通过 screen attack 推断。已有 compromising reflections 攻击通常依赖 teapot、spoon、eyeglasses、eyes 或 background area，但在视频会议场景中存在限制：virtual background 会模糊背景和反射物，webcam 分辨率和网络带宽限制会削弱 eye reflection，eyeglasses 又依赖精确角度且并非人人佩戴。

作者的核心观察是：人脸是视频会议画面的中心对象，且不同脸部区域由于角度和距离不同，会对屏幕不同区域的光变化敏感。因此，即使人脸反射很微弱，也可能编码应用 UI layout 的差异。FaceTell 针对两个挑战设计：一是从低分辨率、动态视频流中获得高质量人脸图像；二是从微弱 facial reflections 中准确推断屏幕内容。论文贡献包括提出新的 facial-reflection side-channel attack、实现 FaceTell 系统，并在 28 个应用、4 个会议平台、24 名受试者和 13 个环境中完成评估（来源：正文，Section 1）。

## 2. Threat Model

攻击场景是典型视频会议：攻击者 Bob 与受害者 Alice 位于同一视频会议中，Bob 想通过 Alice 视频流中的脸部反射推断 Alice 屏幕上的活动。Bob 可以截获会议平台的视频 feed，或在 attack device 上使用 screen recording software 录制视频流。攻击目标不是恢复完整屏幕图像，而是识别受害者正在进行的 on-screen activities，例如是否在查看 Gmail、新闻、办公软件等（来源：Figure 1；正文，Section 2）。

## 3. Feasibility Study

### 3.1 Theoretical Modeling

作者基于 Phong reflection model 建模：屏幕上的每个 LC unit 是光源，脸部点同时产生 diffuse reflection 和 specular reflection，摄像头接收来自人脸点的反射光。最终反射强度可表示为来自所有屏幕单元光强的加权和，再叠加 ambient light。权重由屏幕单元与脸部点之间的角度、距离、脸部法向量和反射类型决定（来源：Figure 2；正文，Section 3.1）。

这个模型说明两个关键点：第一，某个脸部点反射的屏幕光不是均匀来自整个屏幕；第二，不同脸部区域会对屏幕中不同局部区域更敏感。因此，脸部整体可以看作一个低分辨率但多区域的 screen-light sensor。

### 3.2 Simulation Validation

作者用 Python 在 2D 平面中模拟 screen、camera 和 3 个 face points，分析 diffuse/specular importance weight。模拟中采用 `W(θe)=cos^g θe` 且 `g=30`，shininess exponent `ns=2`（来源：正文，Section 3.2）。结果显示，每个 face point 对屏幕上的某个 localized zone 最敏感；靠近屏幕的点曲线更尖锐，不同位置的脸部点对应不同屏幕区域（来源：Figure 3）。

### 3.3 Experimental Validation

实验中，受试者面对一张 black image 和一张左右半屏分别为 red/blue 的 colorful image。作者裁剪人脸并比较 red-channel、blue-channel 变化，发现面对 colorful image 时，人脸颜色更明显：右侧脸部更受屏幕右半部分蓝光影响，左侧脸部更受红光影响（来源：Figure 4）。

作者进一步定义 minimally differentiable content (MDC)，用缩小版 colorful image 测试左右半脸 blue-to-red ratio 分布是否可区分。当图像占屏幕面积 1/16，即 360px × 640px 时，Kolmogorov-Smirnov test 的 p-value 为 0.0416，小于 0.05；当占比 1/25 时，p-value 为 0.069，大于 0.05。因此在该实验设置下，MDC 是占屏幕 1/16 面积的矩形区域（来源：Figure 5；正文，Section 3.3）。

## 4. Design of FaceTell

### 4.1 System Overview

FaceTell 是一个从视频会议流中推断 secondary applications 的攻击系统。它包含 training phase 和 attacking phase：训练阶段收集带标签视频帧并训练 application classifier；攻击阶段输入受害者视频帧，输出受害者正在使用的应用。系统由两大模块组成：face segmentation and reconstruction，以及 screen content inference（来源：Figure 6）。

### 4.2 Face Segmentation and Reconstruction

FaceTell 每 `δ=0.5 s` 从视频流采样一帧，以降低计算复杂度。它先用 Mask R-CNN 的 mask branch 分割视频帧中的对象，再用 Haar feature classifier 从实例中筛出人脸，裁剪出不含背景的人脸区域（来源：Figure 7；正文，Section 4.2）。

由于会议视频分辨率低且动态变化，作者在 Zoom 上采集 25 分钟视频，每秒抽帧统计分辨率，发现视频分辨率从 360p 到 720p 不等，超过 40% 帧为 360p；同时，人脸平均只占原始视频帧约 16% 像素（来源：Figure 8）。为增强可用特征，FaceTell 使用 CAMixerSR 进行 2× super-resolution，再 resize 到固定 `L × L` 方形图像，并按 channel 做 z-score normalization（来源：正文，Section 4.2）。

### 4.3 Screen Content Inference

FaceTell 的 screen content inference 包括三个部分。第一，facial feature enhancement 使用 ResBlock 提取高层视觉特征，再用 CBAM 的 channel attention 和 spatial attention 强化与屏幕反射相关的特征（来源：Figure 9）。

第二，two-tier classification 先由 category discriminator 将内容分到 web applications、programming software、office software 等大类，再由对应 application predictor 进行细粒度应用分类。这样可以避免直接在大量应用之间分类造成的混淆（来源：Figure 9；正文，Section 4.3）。

第三，heuristic label correction (HLC) 利用人机交互的时间连续性：用户通常不会频繁切换应用，因此连续时间窗口中反复出现的 label 更可信。HLC 将预测序列修正为 piecewise constant step function，并将不属于任何稳定 step 的内容标为 unknown。实验中参数设为 `σs=0.90`、`Ts=10`、`σe=0.10`、`Te=10`（来源：Algorithm 1；Figure 10；正文，Section 4.3）。

## 5. Implementation and Setup

实验使用 4 台 consumer-grade laptops，其中 ASUS TUF A16、Lenovo Y7000P、HP ProBook 440 作为 target devices，另一个 Lenovo Y9000P 作为 attack device。会议平台包括 Skype、Zoom、Teams 和 WeChat（来源：正文，Section 5）。

作者选择 28 个应用作为 screen content of interest，分为 Web Applications、Office Software、Programming Software、Multimedia Software、OS Applications，并额外加入 Video Conferencing 类表示没有 secondary activity。Web 类包括 Searching、News、Shopping、Email、Social、Sports；Office 类包括 Word、Excel、Visio、OneNote、PowerPoint、Adobe Reader；Programming 类包括 MATLAB、Visual Studio、Eclipse、PyCharm、Vim、Notepad；Multimedia 类包括 Tik Tok、Disney、Dts Sound、Pandora、Hulu、Netflix、iHeartRadio、Crunchyroll；OS 类包括 Files Searching 和 OS Setting（来源：Table 1）。

数据采集包括 24 名受试者，其中 14 名男性、10 名女性，年龄 21 到 25 岁，覆盖 13 个环境，包括 3 个 bedrooms、7 个 offices 和 3 个 dormitories。每轮采集 30 分钟视频：前 2 分钟无 secondary activity，随后每个应用使用 1 分钟；最终得到超过 12 小时视频数据。视频以 2 Hz 采样，处理后人脸图像尺寸为 800 × 800；训练集包含 49,407 张 face images，测试集包含 12,372 张 face images（来源：正文，Section 5）。

训练在 OMNISK AIX7550-G3 workstation 上完成，配置为 Ubuntu 20.04.6、32GB RAM 和 4 块 NVIDIA GeForce RTX3090。模型用 PyTorch 实现，采用 cross-entropy loss、Adam optimizer、learning rate `1×10^-4`、batch size 16，训练 5 epochs。评价指标为 accuracy（来源：正文，Section 5）。

## 6. Evaluation Results

### 6.1 Overall Performance

FaceTell 在 category prediction 上平均准确率为 99.85%。各类中，Video Conferencing 为 99.53%，Multimedia Software 为 100%，Office Software 为 99.60%，OS Applications 为 100%，Programming Software 为 99.96%，Web Applications 为 100%（来源：Figure 12）。

在 fine-grained application prediction 上，FaceTell 平均准确率为 99.32%。其中 Multimedia Software 平均 99.49%，Office Software 平均 98.56%，OS Applications 平均 100%，Programming Software 平均 98.94%，Web Applications 平均 99.60%（来源：Figure 12；正文，Section 6.1）。Office 和 Programming 的准确率相对较低，原因是 Word、Excel、Visio、OneNote 同属 Microsoft Office Suite，UI layout 相似；MATLAB、Visual Studio、Eclipse、PyCharm、Vim 也共享类似 IDE layout，导致少量混淆（来源：Figure 13；正文，Section 6.1）。

### 6.2 Ablation Study

作者构造 5 个变体，分别去掉 CAMixerSR、channel attention、spatial attention、two-tier classification 或 HLC。完整 FaceTell 在 category 上达到 99.85%，在各应用类别上达到 Multimedia 99.49%、Office 98.56%、OS 100%、Programming 98.94%、Web 99.60%。相比之下，不带 HLC 的变体 category 仅 92.56%，各应用类别约 84% 到 92%；直接去掉 two-tier classification 和 HLC 时，各类准确率下降到约 72.66% 到 77.38%（来源：Table 2）。

结果说明 CAMixerSR、CBAM attention、two-tier classification 和 HLC 都是必要组件。HLC 尤其重要，可带来 7.29% 到 27.34% 的准确率提升，说明 human-computer interaction 的时间连续性确实能修正单帧误分类（来源：Table 2；正文，Section 6.2）。

### 6.3 Feature Visualization

作者用 t-SNE 可视化 category discriminator 和 5 个 application predictors 第二个 FC layer 的输出。category discriminator 的不同类别形成清晰且紧凑的 clusters，Video Conferencing 与 secondary activities 距离最远，说明不同大类有独特 facial reflection patterns。application predictors 内部的类别边界更模糊，因为同一大类应用的 UI layout 更相似，但总体仍可区分（来源：Figure 14；正文，Section 6.3）。

### 6.4 Time Consumption and Scalability

FaceTell 单帧平均运行时间约 124 ms。其中 face image reconstruction 最耗时，为 102.50 ms；two-tier classification 和 HLC 的运行时间低于 6 µs，几乎可忽略。作者还测试实时版本：仅运行 Zoom 时 CPU/GPU 占用为 10.4%/0%；攻击 1 个 Zoom 用户时为 20.9%/62%；同时攻击 2 个受害者时为 26.8%/98%（来源：正文，Section 6.4）。

### 6.5 Impact Factors

性别方面，24 名受试者中女性平均准确率为 98.70%，男性平均准确率为 98.18%；女性组最低至少 96.18%，男性组最低超过 95.84%，说明 gender 对 FaceTell 影响很小（来源：Figure 15；正文，Section 6.5）。

遮挡方面，无遮挡、戴 eyeglasses、戴 face masks 三种情况下，不使用 HLC 时准确率分别为 93.31%、92.62%、90.95%；使用 HLC 后分别为 99.43%、99.93%、99.64%。Face masks 覆盖嘴部周围反射区域，因此无 HLC 时最差；eyeglasses 的镜面反射不稳定，有时反射屏幕外物体，但 HLC 后整体仍稳定（来源：Table 3；Figure 16）。

距离和角度方面，作者测试 50 到 100 cm 的 face-screen distance，以及 gaze center、gaze right middle、gaze right edge 三种角度。无 HLC 时，距离超过 70 cm 后准确率逐渐下降，角度增大也会降低准确率；加入 HLC 后所有设置均超过 96.81%（来源：Table 4；Figure 17）。

ambient light 方面，作者使用 SMART SENSOR AS803 illuminance meter 和 Mi Desk Lamp Pro 构建测试平台，模拟 5、50、100、131、150、200、250、300、350、400 lux 的 facial illuminance。室内 5 个房间的正常 facial illuminance 范围为 36 到 131 lux；在该室内范围内 FaceTell 仍达到约 96% 到 99% 准确率。ambient light 越强，screen light 在脸部反射中的比例越低，攻击越难（来源：Figure 18；Figure 19；正文，Section 6.5）。

### 6.6 Practicality Analysis

作者认为 FaceTell 在现实中可行，因为当受害者距离屏幕 50 到 100 cm 且 ambient facial illuminance 小于 130 lux 时，FaceTell 可以达到至少 96% 准确率（来源：Table 4；Figure 19）。这个距离范围接近 American Academy of Ophthalmology 推荐的 25 inches / 63.5 cm 用户屏幕距离；130 lux facial illuminance 对应约 260 到 430 lux 的 indoor work-plane illuminance，覆盖许多家庭、休息区和教室的推荐照度（来源：正文，Section 6.6）。

### 6.7 Failure Cases

FaceTell 在极端条件下会失败。face-screen distance 增加到 120 cm 和 150 cm 时，准确率分别下降到 75% 和 25.65%。当 ambient facial illuminance 超过 300 lux 时，准确率低于 30%，因为强 ambient light 淹没了屏幕引起的脸部光学变化。对于训练集中不存在的新应用，FaceTell 的细粒度预测也会较差；例如 YouTube 样本被 category discriminator 判为 multimedia software 的准确率为 82.88%。Dark mode 会显著降低屏幕发光强度，OS applications 在 dark mode 下 category prediction 准确率降至 64.13%，但仍高于 1/6 即 16.67% 的 random guess baseline（来源：正文，Section 6.7）。

## 7. Related Work

相关工作分为 screen attacks 和 other side-channel attacks。早期 screen attacks 利用 teapots、eyeglasses、eyeballs 等反射物从远距离或近距离恢复屏幕内容；视频会议相关工作包括利用 background area 或 eyeglass reflections 推断屏幕内容。但 background 会被 virtual background 模糊，eyeglasses 依赖佩戴条件和反射角度。FaceTell 的区别是利用几乎所有参会者都有的人脸，并通过 Mask R-CNN、Haar feature classifier、CAMixerSR、CBAM、two-tier classification 和 HLC 克服人脸反射弱且混合 diffuse/specular 的困难（来源：正文，Section 7）。

其他 side-channel attacks 包括利用 LCD acoustic noise、keyboard acoustic emanations、electromagnetic leakage、mmWave sensing、Wi-Fi/RF signals 等推断屏幕或输入。本文的新颖点是把 facial reflections 作为视频会议中的新型 remote side channel（来源：正文，Section 7）。

## 8. Limitations

作者进一步测试三个挑战场景：additional screens、outdoor sunny environments 和 skin smoothing filters。使用 additional screens 时，FaceTell 准确率降至 15.09%，因为多个动态光源在脸部形成重叠照明，难以归因到某个屏幕。户外晴天阴影处，环境照度约 1300 lux，准确率为 13.99%。在 Zoom 中启用 skin smoothing filter 后，准确率为 17.91%，因为滤镜抹平了脸部区域的应用相关 optical features（来源：Table 5；正文，Section 8）。

## 9. Countermeasures

作者提出三类防御。第一，引入 additional dynamic light sources，例如在摄像头 FoV 外放置另一个开启的显示器，使其产生 task-irrelevant facial illumination，从物理层干扰 FaceTell。第二，启用 skin smoothing filters；实验显示该方法能显著降低 FaceTell 准确率，但会让脸部显得不真实，影响视频沟通体验（来源：Table 5；正文，Section 9）。第三，在视频发送前对 facial regions 添加 adversarial perturbations，让 FaceTell 的 discriminator 和 predictors 偏离真实类别；这种方式更适合由视频会议平台集成，但需要额外开发和计算资源（来源：正文，Section 9）。

## 10. Conclusion

论文总结称，FaceTell 展示了视频会议中 facial reflections 作为 screen attack side channel 的现实风险。系统可在 28 个应用上达到 99.32% application prediction accuracy，单帧 inference 平均约 124 ms，并且对 gender、facial occlusions、distance、angle 和 ambient light 等因素具有较强鲁棒性（来源：正文，Section 10）。作者希望该结果提高公众和平台对视频会议隐私泄露的认识，并推动新的 defense strategies。

## Ethical Considerations

作者强调该研究具有 dual-use 风险，因此按 Belmont Report 和机构政策执行，并获得 IRB approval。数据最小化原则包括只采集验证攻击模型所需的 facial video feeds，不录音，不采集键盘输入，也不采集除脸部视觉数据外的 PII。数据用非可识别 participant ID 去标识化，并存储在加密、访问受控服务器中；论文中的示例脸部图像来自作者本人（来源：Ethical Considerations）。

受试者共有 24 名成年人，均提供 written informed consent。知情同意内容包括自愿参与、同意录制视频会议中的脸部视频流、确认不录制私密音频/键盘输入/额外 PII、理解数据会去标识化并加密保存、理解完整敏感视频数据不会公开，以及可随时退出研究（来源：Ethical Considerations）。

## Open Science

作者提供 artifact package，包括 FaceTell 的 source code、pre-trained models 和 sample dataset。完整数据集包含 24 名受试者的敏感 facial video information，因此不能公开；公开的是单名明确同意参与者的 sample dataset，结构与完整数据集一致，可用于运行从 data processing 到 final classification 的完整 pipeline。artifact 通过 Zenodo 提供，链接为 `https://zenodo.org/records/16925324`（来源：Open Science）。

## A. Details of Implementation

### A.1 Screenshots of Selected Applications

附录给出 28 个 selected applications 的 screenshots，用于展示各应用 UI layout。图片按类别组织，包括 Multimedia、Web Application、OS Application、Programming Software 和 Office Software，每张图旋转 90 度并横向拼接（来源：Figure 20）。

### A.2 Subject Information

附录列出 24 名受试者的 gender、facial occlusion、platform、computer 和 location。受试者覆盖 WeChat、Skype、Zoom、Teams 四个平台，ASUS、Lenovo、HP 三类 target computers，以及 bedrooms、offices、dormitories 等环境；遮挡条件包括 None、Eyeglasses 和 Mask（来源：Table 6）。

## B. Details of Evaluations

### B.1 Parameter Determination

作者分析 HLC 的 4 个关键参数：`σs` 和 `Ts` 控制 Start(·) 的阈值与窗口长度，`σe` 和 `Te` 控制 End(·) 的阈值与窗口长度。以 multimedia predictor 为例，HLC 在不同参数下均显著提升性能；实验中最高准确率 99.11% 出现在 `σs=0.90`、`Ts=10`、`σe=0.10`、`Te=10`（来源：Figure 21；正文，Appendix B.1）。

### B.2 Impact of Video Conferencing Platform and Computer Hardware

作者进一步测试 video conferencing platforms 和 computer hardware 的影响。四个平台 Skype、Zoom、Teams、WeChat 上的准确率均超过 99%；ASUS、Lenovo、HP 三种硬件上的准确率也约为 99%。这表明 FaceTell 对不同软件平台和硬件设备具有较好的 stability 和 generalization capability（来源：Figure 22；正文，Appendix B.2）。