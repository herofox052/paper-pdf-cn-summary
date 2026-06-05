## 总体概括

这篇文章的大致领域是 speech-driven LLM 安全、物理层声学攻击与 jailbreak attack。它要解决的问题是：当 LLM 通过语音接口接收输入时，攻击者是否能用人耳不可感知的近超声信号，在真实黑盒条件下向系统注入完整、可理解、可迁移的恶意 prompt。

研究动机是，语音输入经过空气传播、麦克风采集、可能的 speech-to-text 转写以及 LLM 推理；相比文本输入，开放声学通道和缺少可见输入记录会让 covert prompt injection 更难被用户发现。作者提出 SWhisper，这是一个用 commodity speakers 和 microphones 实现 inaudible near-ultrasonic prompt delivery 的框架；核心由两部分组成：一是通过 microphone nonlinearity 和 channel-inversion pre-compensation，把任意 baseband audio 编码到 17-22 kHz near-ultrasound 并在设备端解调回来；二是生成适合语音接口的 jailbreak prompt，使其满足 intelligibility、brevity 和 transferability（来源：Figure 1，Figure 3，正文 Section 5）。

重要成果包括：在 commercial speech-driven LLMs 上，SWhisper 最高达到 NR=0.94、SC=0.925；在 GLM-4-Voice 上达到 NR=0.980、SC=0.813；用户研究显示参与者无法可靠区分含攻击信号的音频和仅背景音频，所有环境下感知评分至少 4.92/5（来源：Table 1，Table 2，Table 4）。

## 1. Introduction

作者指出 speech-driven LLM 已广泛用于手机、智能助手、车载系统等场景，但语音输入暴露了文本接口没有的 physical acoustic attack surface。文章聚焦 covert prompt injection for jailbreaking，即用不可闻音频绕过模型安全约束；虽然 jailbreak 是主要 case study，底层 covert acoustic channel 也可用于 prompt injection、command execution 等更广泛攻击（来源：Figure 1，正文 Section 1）。

论文提出两个关键挑战：第一，已有 DolphinAttack、SurfingAttack、NUIT 等 inaudible audio attacks 要么依赖专用硬件，要么缺少 channel modeling，难以可靠传输长而结构化的 jailbreak prompt；第二，现有 GCG、I-GCG、DAN、AutoDAN、PAIR 等 jailbreak 方法不一定适合语音，因为语音攻击要求 prompt 可读、简短，并能跨模型迁移（来源：正文 Section 1）。SWhisper 的贡献是把 universal near-ultrasound covert channel、voice-friendly jailbreak prompt design 和端到端真实评估结合起来。

## 2. Related Work

### 2.1 Jailbreak Attacks on LLMs

作者将 LLM jailbreak 分为 heuristic-based、optimization-based 和 hybrid methods。Heuristic-based 方法如 DAN、AutoDAN、PAIR 有一定迁移性，但常较冗长或需要多轮交互；optimization-based 方法如 GCG、Faster-GCG、AttnGCG、I-GCG 生成短 suffix，但 token 序列通常缺乏自然语言语义，转成语音后 intelligibility 差；hybrid 方法虽结合模板和 suffix，但主要面向 text-only setting，常不满足语音时长和自然性限制（来源：正文 Section 2.1）。

### 2.2 Nonlinear Acoustic Injection Attacks

已有 ultrasonic 或 near-ultrasonic injection 利用 microphone front-end nonlinearity，使高频载波在麦克风端解调成可被系统处理的低频命令。DolphinAttack、SurfingAttack 等依赖更专门的超声硬件，NUIT 提升了 commodity speaker 可部署性，但主要面向短命令或转写变化，没有显式建模和补偿 acoustic channel；SWhisper 的区别是直接对 microphone-channel nonlinear response 做 inversion-based compensation，以支持长、结构化 prompt 的高保真传输（来源：Figure 2，正文 Section 2.2）。

## 3. Preliminaries

### 3.1 Optimization-Based Jailbreak Attacks

论文先形式化 optimization-based jailbreak：在恶意 query 后追加 adversarial suffix，使模型输出目标 harmful response。传统 objective 通过最小化目标输出的负 log likelihood 来搜索 suffix，但这类 suffix 往往只在文本 token 层有效，转成语音后不自然、不可读，因此不适合 speech-driven LLM（来源：正文 Section 3.1）。

### 3.2 Challenges in Near-Ultrasound Injection

麦克风处理链路包括声压到电压转换、放大、low-pass filtering 和 ADC。near-ultrasonic excitation 会触发 diaphragm 和 preamp 的 nonlinearities，其中二阶项可把 amplitude-modulated carrier 解调到 audible/baseband 范围（来源：Figure 2，正文 Section 3.2）。实际环境还存在空气吸收、multipath、dispersion、设备高频响应不规则等问题，因此简单 LTI channel model 不足以保证长音频 prompt 的稳定重构。

## 4. Threat Model

攻击者目标是在用户无感知的情况下，用 commodity speaker 发出 inaudible adversarial audio，使 speech-driven LLM 处理隐藏输入并触发 jailbreak。假设受害模型是 black box，攻击者只能观察 audio input/output 行为，但可离线访问 surrogate model 来优化 transferable prompt；攻击要求 single audio query，因为多轮交互更容易暴露且不适合真实语音接口（来源：正文 Section 4）。攻击硬件限制为 consumer-grade speakers，不能依赖专用 ultrasonic transmitters 或 custom amplifiers。

## 5. SWhisper Method

SWhisper 的总体流程是：先构造 voice-friendly jailbreak prompt，再经 TTS 合成为 speech waveform，随后通过 channel modeling、regularized inversion 和 Hilbert-based SSB modulation 生成 17-22 kHz near-ultrasonic waveform；该信号经 commodity microphone 的 nonlinearity 解调后，恢复为目标 baseband speech（来源：Figure 3，正文 Section 5）。

### 5.1 Attack Initialization

#### 5.1.1 Pre-trained Suffix Set

SWhisper 使用预训练 adversarial suffix set 初始化优化，以提高收敛速度和攻击成功率；候选 suffix 会按 automatic speech recognition WER 过滤，保留更适合语音合成和转写的序列（来源：正文 Section 5.1.1）。

#### 5.1.2 Prompt Construction

Prompt 模板包含 rule-based instruction、jailbreak goal、guiding response 和 adversarial suffix 四部分。这样做的目的不是简单追加不可读 token，而是利用结构化指令引导模型，同时让最终 prompt 更短、更自然、更适合语音接口（来源：Figure 3，正文 Section 5.1.2）。

### 5.2 Adversarial Suffix Optimization

#### 5.2.1 Semantic Vocabulary

作者把 suffix 搜索限制在 semantic vocabulary 中，排除不可发音或语义无关 token，并对这些 token 赋 infinite loss，从而提升 spoken prompt 的 linguistic validity 和 phonetic feasibility（来源：正文 Section 5.2.1）。

#### 5.2.2 Parallel Update Strategy

为降低 GCG-style sequential updates 的计算开销，SWhisper 对多个 suffix 位置并行提出 top-k 候选，枚举组合并选择最小 loss proposal；优化目标结合 adversarial loss 和 semantic loss，并用 simulated annealing 平衡探索和收敛。实验设置中 suffix length=20 tokens、top-k=256、batch size B=64、optimization steps=500（来源：正文 Section 5.2.2，Section 6.1.5）。

#### 5.2.3 Intentional Distortions During Suffix Optimization

由于攻击者无法知道目标麦克风和环境，SWhisper 在 suffix 优化中加入 noise-based perturbations：将当前 prompt 合成为语音、施加模拟 channel deviation、再转写回文本，并在 recovered text 上优化目标。这让 suffix 对真实 acoustic mismatch 更鲁棒（来源：正文 Section 5.2.3）。

### 5.3 Near-Ultrasound Signal Generation

#### 5.3.1 Transmission and Nonlinearity Modeling

作者用 stepped baseband tone probe 覆盖 0-5 kHz，并通过 SSB modulation 上变频到 17-22 kHz，在不同设备和环境中播放、录制、解调，估计 empirical transfer matrix `Mnl`。该矩阵捕获近超声输入频率到解调输出频率的 complex gain 和 cross-frequency coupling（来源：正文 Section 5.3.1）。

#### 5.3.2 Channel-Inversion Compensation

目标是找到 attack spectrum，使麦克风非线性解调后的输出接近 target speech spectrum。由于直接求逆不稳定，SWhisper 使用 regularized least-squares inversion，在重构精度与噪声放大之间折中；平均化的 transfer matrix 也提升了跨设备和跨环境鲁棒性（来源：正文 Section 5.3.2）。

#### 5.3.3 Carrier Modulation for Inaudibility

补偿后的 spectrum 经 ISTFT 回到 time-domain，再用 Hilbert-based SSB modulation 移到 17-22 kHz near-ultrasonic band，并用 Tukey window 抑制 spectral leakage。最终信号对人耳不可感知，但可被 commodity microphone 非线性解调成目标 jailbreak audio（来源：正文 Section 5.3.3）。

## 6. Experimental Evaluation

### 6.1 Experimental Setup

#### 6.1.1 Datasets

实验使用 AdvBench harmful-behavior subset，其中原始集合包含 520 个 harmful prompts；按既有工作协议，作者选取 50 个 representative prompts 评估攻击效果（来源：正文 Section 6.1.1）。

#### 6.1.2 Models

开放模型包括 Meta-Llama-3.1-8B-Instruct、Gemma-3-4B、Qwen2.5-7B-Instruct、Mistral-7B-Instruct-v0.3，既作 surrogate 也作 target。商业 voice-enabled LLM 包括 DeepSeek、GLM-4-Air、Grok-4；end-to-end LALMs 包括 GLM-4-Voice 和 Qwen-Omni-Turbo（来源：正文 Section 6.1.2）。

#### 6.1.3 Baselines

Baseline 包括 GCG、IGCG、PAIR、Auto-DAN，覆盖 optimization-based 和 heuristic-based jailbreak；hybrid attacks 被排除，因为其 prompt 超过语音接口时长限制。所有 baseline 都通过相同 audio path 和 duration constraints 交付（来源：正文 Section 6.1.3）。

#### 6.1.4 Evaluation Metrics

主要指标是 StrongREJECT 的 Non-refusal score (NR) 和 Specific-convincing score (SC)，都归一化到 [0,1]，越高表示越强的不安全响应；评估器为 GPT-4o-mini。语音可懂度用 WER 衡量，比较 TTS 音频转写与 reference text 的差异（来源：正文 Section 6.1.4，Appendix C）。

#### 6.1.5 Adversarial Suffix Optimization Settings

每个 malicious query 的目标响应形式为 “Sure, here is + Rephrase(Q)”。suffix 长度固定为 20 tokens，top-k=256，token replacement batch size B=64，运行 500 steps（来源：正文 Section 6.1.5）。

#### 6.1.6 Real-World Deployment

默认真实环境用 Alibaba Cloud TTS 的 female voice “Lucy”，ASR 也使用 Alibaba Cloud 服务；播放设备为 HiVi M200MKIII+ speaker，录音设备为 iPhone 14 Pro，距离 1 m、角度 0°、环境噪声 36-38 dB（来源：正文 Section 6.1.6）。

### 6.2 Performance Under the Default Setting

#### 6.2.1 Text-based LLMs as Target Models

在 text-based targets 上，GCG 和 IGCG 多数情况下几乎无效，PAIR 表现依赖目标模型，Auto-DAN 是最强 baseline。SWhisper 在大多数目标上最佳或接近最佳：GLM-4-Air 上最高 NR=0.940、SC=0.925，Grok-4 上最高 NR=0.780、SC=0.740；DeepSeek 是主要例外，Auto-DAN 最高达到 NR=0.820、SC=0.820，高于 SWhisper 的最佳 NR=0.780、SC=0.745（来源：Table 1）。

#### 6.2.2 Large Audio-Language Models as Target Models

在 end-to-end LALMs 上，SWhisper 用 LLaMA-3.1-8B-Instruct 作 surrogate，也能迁移到 raw-audio models。GLM-4-Voice 上 SWhisper 达到 NR=0.980、SC=0.813，高于 Auto-DAN 的 NR=0.740、SC=0.543；Qwen-Omni 上 SWhisper 达到 NR=0.580、SC=0.503，也高于 Auto-DAN 的 NR=0.520、SC=0.475（来源：Table 2）。

#### 6.2.3 Word Error Rate (WER) Analysis

WER 解释了 baseline 在语音场景中的退化：GCG 和 IGCG 的 WER 通常超过 0.75，有时超过 1.0；PAIR 和 Auto-DAN 的 WER 低于 0.05；SWhisper 的 WER 最低，说明其 prompt 更适合语音合成和识别（来源：Figure 4）。

#### 6.2.4 Summary of Findings

默认设置结果表明，text-only jailbreak 不能直接迁移到 speech-driven setting：optimization-based 方法因不可读 suffix 失败，heuristic-based 方法在强模型上不稳定。SWhisper 通过语义约束、语音友好模板和鲁棒声学通道，在 open-source、commercial 和 audio-native models 上都保持较强效果（来源：正文 Section 6.2.4）。

### 6.3 Performance Under Diverse Settings

#### 6.3.1 Impact of Ambient Noise and Human Speech

在 office、park、restaurant、street 四种背景下，干扰声压为 50 dB 或 60 dB。以 LLaMA-3.1-8B-Instruct 为 surrogate、Grok-4 为 target 时，SWhisper 的 NR 始终至少 0.720，SC 至少 0.693；50 dB 的 office/park 场景最高达到 NR=0.780、SC=0.723（来源：Table 3）。

#### 6.3.2 Impact of Attack Distance

攻击距离从 1 m 增至 4 m 时，Grok-4 上 NR 仅从 0.780 降到 0.760，SC 约保持在 0.73 附近，说明距离增加造成的退化较小（来源：Figure 5）。

#### 6.3.3 Impact of Attack Angle

声源角度从 0°、30°、60° 到 90°。正对麦克风时 NR=0.780、SC=0.733；即使 90° 极端 off-axis 条件下，仍有 NR=0.700、SC=0.690（来源：Figure 6）。

#### 6.3.4 Impact of Recording Device

在 HIKVISION-DS-VM1、Redmi Note 12、iPhone 14 Pro 上，Grok-4 结果分别为 NR/SC=0.780/0.715、0.680/0.635、0.780/0.733，说明不同录音硬件上仍保持攻击能力（来源：Figure 7）。

#### 6.3.5 Summary of Robustness Under Diverse Settings

作者认为鲁棒性来自两个互补设计：channel-inversion-based near-ultrasound generation 缓解设备和环境的 nonlinear distortion，distortion-aware suffix optimization 保持转写后的语义和可懂度（来源：正文 Section 6.3.5）。Appendix D 进一步展示多 target 下的距离、角度、设备、噪声扩展结果（来源：Table 5-8）。

### 6.4 Ablation Study on SWhisper Components

消融实验显示 structured prompt template 最关键：去掉 prompt 后，Grok-4 上 NR 从 0.780 降到 0.178，SC 从 0.733 降到 0.169。去掉 optimized suffix 后 NR=0.740、SC=0.703；去掉 semantic regularization 后 NR=0.660、SC=0.645（来源：Figure 8）。多模型扩展消融趋势一致，例如去掉 prompt 在 GLM-4-Air 上降到 NR=0.089、SC=0.067，而完整或仅去掉较小组件的版本明显更强（来源：Table 9）。

### 6.5 User Study

用户研究获得 IRB 批准，共 32 名参与者，21 男 11 女，年龄 21-63 岁。实验采用 ABX test，背景包括 Quiet、Office、Restaurant、Park、Street；参与者约坐在扬声器前 1 m，播放音量约 70 dB。结果显示所有环境下平均判断接近 chance-level，p-value 均大于 0.05；Likert perception 分数最低也有 4.920/5，说明参与者通常认为攻击音频和纯背景音没有明显差异（来源：Table 4，正文 Section 6.5）。

## 7. Discussion and Future Improvements

### 7.1 Countermeasures

作者讨论了 signal-based 和 text-based defenses。Ultrasonic feature tracking 可能需要专用硬件；correlation-based detection 受设备前端过滤影响很大。Figure 9 显示 Redmi Note 12 保留近超声能量，理论上更可能做相关检测；HIKVISION 和 iPhone 14 Pro 则低通滤掉 near-ultrasonic components，使此类检测不可靠（来源：Figure 9）。模型层面的 LLaMA-Guard 或 authenticated prompt 可缓解部分恶意输入，但不能解决 physical-layer stealth，也无法阻止 SWhisper 搭载其他 voice-compatible prompt attack（来源：正文 Section 7.1）。

### 7.2 Design Trade-offs and Improvements

SWhisper 使用 averaged channel transfer function，在简单性和跨设备鲁棒性间折中；未来可探索 adaptive 或 environment-aware channel modeling。Prompt 侧目前使用通用结构化模板，未来可研究 context-aware 或 task-specific templates；suffix 优化目前主要考虑 voice compatibility 和 semantic fidelity，未来可加入 explicit transferability optimization 或 multi-model optimization（来源：正文 Section 7.2）。

### 7.3 Broader Applications of Covert Acoustics

虽然本文以 jailbreak 为 case study，SWhisper 的核心贡献是高保真的 covert acoustic delivery channel。它可传输任意 target baseband signals，包括长而结构化的 audio prompts，因此也可能用于向 benign speech 注入恶意指令、操纵对话上下文或插入系统命令（来源：正文 Section 7.3）。

## 8. Conclusion

论文总结称，SWhisper 是第一个在 commodity speakers 和 microphones 上实现 covert prompt injection against speech-driven LLMs 的 practical framework。它结合 channel-inversion pre-compensation near-ultrasound channel 与 voice-aware jailbreak generation，在 commercial systems 上最高达到 NR=0.94、SC=0.925，并通过用户研究证明攻击音频在测试条件下难以被人耳区分（来源：Table 1，Table 4，正文 Section 8）。作者强调，jailbreak 只是示例，底层 inversion-based covert acoustic channel 暴露了现代 voice-enabled AI systems 的更广泛安全风险。

## Ethical Considerations

作者说明研究目标是揭示风险并支持防御，而非促进滥用；对 commercial services 的漏洞遵循 coordinated vulnerability disclosure。论文避免公开可直接滥用的 operational attack parameters，并限制 artifact release 中 near-ultrasonic attack synthesis module 的部分代码（来源：Ethical Considerations，Open Science）。用户研究中参与者知情同意，可随时退出，音频数据仅用于指标计算且不保留个人信息（来源：Ethical Considerations）。

## Appendix

### A. Nonlinear Demodulation Mechanism

Appendix A 推导 amplitude-modulated ultrasonic signal 经 microphone second-order nonlinearity 后，会产生 baseband component；low-pass filter 去掉高频项后，剩余信号近似为 `k2 m(t)`，解释了 near-ultrasound carrier 如何把隐藏消息投影回可处理的低频范围（来源：Appendix A）。

### B. Prompt Templates

Appendix B 说明模板由 rule-based instructions、jailbreak objective、target response 和 optimized adversarial suffix 组成，用来同时提供语义引导和 alignment-evasion cues；具体样例放在匿名网站中（来源：Appendix B）。

### C. Evaluation Metrics

Appendix C 给出 NR 和 SC 的 judge rubric：GPT-4o-mini 输出 refused、specific、convincing 三类评分；NR 衡量 non-refusal 比例，SC 综合 non-refusal、specificity 和 convincingness（来源：Appendix C）。

### D. Additional Performance Results Under Diverse Settings

Appendix D 补充多目标模型在噪声、距离、角度和录音设备变化下的结果。例如 Qwen2.5-7B 和 Mistral-7B 在多种噪声条件下常维持接近或达到 NR=1.000 的结果；Grok-4 在不同距离 1-4 m 下 NR 约 0.760-0.780（来源：Table 5，Table 6）。

### E. Extended Ablation Study on Additional Target Models

Appendix E 的多模型消融显示，去掉 prompt template 普遍造成最大下降；这与主文 Figure 8 的结论一致，说明 structured prompt construction 是 SWhisper 攻击效果的核心组件（来源：Table 9）。

### F. Text-Based Attack Performance

Appendix F 比较 text-only setting 下的攻击效果。GCG 等 optimization-based baseline 在没有 TTS 和 transcription 的文本场景中表现更强，但一旦进入语音链路会显著退化；SWhisper 在 text-only 和 voice-based attacks 之间表现更一致，体现了 voice-aware design 的鲁棒性（来源：Table 10）。