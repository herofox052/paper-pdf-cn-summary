## 总体概括

这篇文章的大致领域是 Cyber-physical Systems (CPS) 的物理层安全，重点关注 Intentional Electromagnetic Interference (IEMI) attacks，即攻击者有意注入恶意 electromagnetic energy，使硬件电信号被篡改并进一步影响软件状态。它要解决的问题是：现有 IEMI 研究高度设备化、案例化，EMFI、EMSI、EMC、防御研究之间缺少统一模型，导致攻击可迁移性、风险评估和防御设计难以系统比较。

研究动机是 IEMI 对 CPS 的影响具有普遍性：它可以攻击 perception、computation、actuation 和 wired communication components，并影响 critical infrastructure、industrial automation、medical healthcare、cryptographic modules、autonomous driving、Smart IoT 等系统，造成 data manipulation、secret recovery、property damage、physical safety 等后果（来源：Figure 1）。作者系统分析了 80 多篇 2000 年至 2025 年 8 月之间的 IEMI attack/defense peer-reviewed works，并发布 open-source IEMI research database（来源：正文，Introduction；Appendix A）。

作者的核心方法是提出一个模型化分析框架，把 IEMI attack 分解为两个相互耦合的过程：IEMI coupling，即恶意 EM energy 如何通过 EM source、coupling path、coupling interface 进入目标电路；sample manipulation，即攻击者如何设计 timing、amplitude 和 modulation，使 target sampler 的离散样本被篡改并触发目标系统状态变化（来源：Figure 2）。重要成果包括：对攻击侧建立 adversary profile、target profile、coupling、sample manipulation 的 taxonomy（来源：Figure 3；Table 1）；对防御侧建立 coupling-stage defense 和 sample-manipulation-stage defense 的 taxonomy（来源：Table 2）；指出当前攻击研究多停留在 physical access/proximity proof-of-concept，防御研究缺少验证、泛化和主动预防能力。

## 1. Introduction

作者首先说明 CPS 依赖物理组件与计算组件的紧密交互，因此硬件层面的物理干扰可以沿着电路、采样器、软件状态机传播，最终破坏系统服务。与 acoustic、optical 等物理攻击相比，electromagnetic interference (EMI) 更具普遍性，因为现代电子电路天然会受到 EM 能量影响。虽然设备通常需要通过 Electromagnetic Compatibility (EMC) 设计和测试，但已有研究显示，针对性设计的 EMI 仍可绕过这些防护，并在 critical infrastructure、industrial automation、autonomous driving、medical healthcare、IoT devices、cryptographic modules 等场景中造成安全影响（来源：正文，Introduction）。

论文将这些有意注入恶意 EM energy、导致 fault 或 false signal 的攻击统称为 Intentional Electromagnetic Interference Attacks (IEMI Attacks)。作者指出，过去 20 多年中 IEMI attack 报告数量几乎指数增长，并显著超过 defense analysis，但研究仍缺少统一分析框架，无法科学比较不同攻击实例、理解 vulnerability causality 或设计可部署防御（来源：正文，Introduction；Appendix A）。

本文贡献包括三点：第一，汇总并分类 80 多项 IEMI security 研究；第二，提出可同时分析 IEMI attacks 和 defenses 的结构化框架；第三，总结当前研究缺口并给出面向攻击研究者、防御研究者和一般安全从业者的未来方向（来源：正文，Introduction）。

## 2. Background & Motivation

本节给出 IEMI threats 的历史、影响和监管背景，并解释为什么 CPS 时代需要重新系统化理解 IEMI security。

### 2.1 History of Electromagnetic Threats

IEMI 研究最早可追溯到 1960 年代关于 high-altitude electromagnetic pulse 破坏 aircraft 和 communication systems 等关键基础设施的研究，后来发展出 electromagnetic warfare (EW)。到 1990 年代末，研究转向 kilowatt 级 high-power electromagnetic interference 对民用系统的破坏。过去二十年，计算机安全社区开始使用 USRP、PicoEMP 等低功率、低剖面的 IEMI equipment，实现对目标系统行为的更细粒度控制（来源：正文，Section 2.1）。

作者将现代安全研究中的 IEMI 攻击路径分为两类。Electromagnetic Fault Injection (EMFI) 使用 IEMI 在硬件操作中诱发 fault，例如通过 differential fault analysis 恢复 encryption keys，或绕过/执行特权程序片段。Electromagnetic Signal Injection (EMSI) 则持续改变硬件处理的信号，使软件层行为被恶意控制或扰乱，常见目标包括 sensors、ADC、GPIO 等缺少安全认证原语的组件（来源：正文，Section 2.1）。

### 2.2 Motivation for SoK

作者总结了系统化研究的几个动机。第一，现代电子电路基于基本电磁原理天然容易受到 EMI 影响，因此多数 CPS 在理论上都存在 IEMI attack surface。第二，低功耗、低电压、低 noise margin 的 energy-efficient design 会提高 IEMI 敏感性，这对 mobile、IoT 和未来 ultra-low-power electronics 尤其重要。第三，低成本便携 IEMI equipment 的普及使攻击从粗粒度 disruption 转向更精确的 EMFI/EMSI。第四，攻击比防御更容易：攻击者只需利用广泛的物理层弱点，而防御者必须在功能、成本和复杂系统 attack surface 之间权衡（来源：正文，Section 2.2）。

## 3. IEMI Problem Formulation

本节提出论文的核心模型。目标 sampler 被定义为把 analog electrical signals 离散化的硬件实体，是 physical world 与 cyber world 的接口。target sampler `S[·]` 接收 input signal `V(t)`、clock signal `C(t)` 和 reference signal `R(t)`，输出 discrete sample `Samp[n]`；target system 则被建模为 finite-state machine，使用状态转移函数 `P[·]` 根据 `Samp[n]` 更新 `State[n]`（来源：正文，Section 3；Appendix B）。

IEMI coupling 用 transfer function `T(·)` 表示攻击者产生的 `Vadv(t)` 如何通过距离、角度、外壳材料、PCB 材料、coupling interface 等物理因素进入目标电路，并改变 `V(t)`、`C(t)` 或 `R(t)`。Sample manipulation 则包括三步：逆向系统工作原理并建立 state-sample mapping；进行 timing control，使恶意信号对齐 sampler 的内部时序；进行 amplitude control，使 sampler 读到攻击者希望的值（来源：Figure 2；正文，Section 3）。

作者进一步将 threat model 映射到模型参数：部署环境影响 `T(·)`；目标运行状态和采样边沿由 `C(t)` 体现；阈值、参考电压和 sampler 行为可由 `S[·]` 扩展表示；攻击者对目标 timing 的了解对应其能否推断 sampling schedule 和 state transition scheme（来源：正文，Section 3）。

## 4. Attack Systematization

本节基于 Figure 3 和 Table 1 对 IEMI attack 进行 taxonomy，维度包括 adversary & target profiles、IEMI coupling methodologies 和 sample manipulation methodologies（来源：Figure 3；Table 1）。

### 4.1 Adversary & Target Profiles

#### 4.1.1 Adversary Profiles

作者按 attack objective、knowledge、capability 和 scenario 刻画 adversary。Controlling attacks 试图把系统强制进入攻击者指定状态，通常需要 white-box knowledge、精确 sampling timing、目标 sampler 状态，以及对 relative/absolute timing 的控制。Disrupting attacks 只需让系统偏离真实状态，不追求精确控制，通常可在 gray-box 或 black-box 条件下完成，甚至连续 single-frequency sinusoidal wave 就可能造成 DoS（来源：正文，Section 4.1.1）。

攻击设备通常包括 signal generator、power amplifier 和 antenna，用于控制 frequency、amplitude 和 modulation。攻击场景分为 physical access、proximity 和 long-range。作者观察到，多数已有 IEMI attacks 仍停留在 physical access 或 proximity proof-of-concept，真正使用 miniaturized devices 的 proximity attacks 数量有限；使用高功率 amplifier 和 high-gain antenna 扩大攻击距离这一常见假设仍缺少充分验证（来源：Table 1；正文，Section 4.1.1）。

#### 4.1.2 Target Profiles

已有攻击覆盖 Smart IoT、autonomous driving、medical healthcare、critical infrastructure、industrial automation、cryptographic modules、general microcontrollers 和 wired serial communication 等目标系统。Table 1 显示，目标 sampler 包括 ADC、GPIO 和 flip-flop (FF) 等；Smart IoT 中的 smartphone microphone、touchscreen、camera，autonomous driving 中的 LiDAR、ABS、camera、UAV IMU，medical healthcare 中的 cardiac device、BCI system、infant incubator，以及 UART、I2C、SPI、CAN Bus 等 wired communication 都被既有研究覆盖（来源：Table 1）。

作者指出，ADC 和 GPIO 攻击数量反而多于 FF 攻击，原因可能是 FF 通常工作在 GHz-range，而 GPIO/ADC 常在 MHz/kHz-range，后者 timing control 难度较低。多数 EMSI 攻击改变 ADC/GPIO 的 input `V(t)`，EMFI 攻击更多影响 clock `C(t)`；少量近期工作开始探索通过 reference signal `R(t)` 改变 sampler output（来源：正文，Section 4.1.2）。

### 4.2 IEMI Coupling

本节分析 IEMI coupling 的三个核心组成：EM source、coupling interface 和 coupling path。

#### 4.2.1 EM Source

EM source 主要由 carrier signal 的 frequency 和 amplitude 表征。已有攻击主要使用两类 carrier signals。Continuous single-frequency sinusoidal waves 适合 long-range EM propagation，常用于 EMSI；其有效性依赖目标电路的 resonance frequency，相关频率通常通过理论分析或更常见的 empirical testing 找到。Pulse waves 适合 transient disturbances，常用于 EMFI，尤其是 close-proximity fault injection；文中提到许多 EMFI 使用高能 pulse，例如约 100 Volts 的 amplitude `Ai`（来源：正文，Section 4.2.1）。

作者指出，过去 EMSI 多用 sine wave、EMFI 多用 pulse wave，但二者可能出现融合趋势，例如使用 sine wave 进行 remote fault injection，或使用 commercial EM pulse generator 向 smart glasses touch sensors 注入 false signals（来源：正文，Section 4.2.1）。当前研究仍以 device-dependent empirical testing 为主，缺少基于电路 resonance modeling 和 simulation 的定量表征（来源：正文，Section 4.2.1）。

#### 4.2.2 Coupling Interface

Coupling interface 是目标系统中充当 unintended antenna 的 wire component。作者将其分为 power cables、analog signal traces 和 digital data lines。Power cables 可影响 FF 的 clock `C(t)`，也可影响 ADC/GPIO 的 `V(t)` 或 `R(t)`；analog signal traces 常见于 sensor electrodes 和 PCB traces，主要影响 ADC input `V(t)`；digital data lines 包括 sensor-to-controller、controller-to-actuator 和 inter-controller buses，主要影响 GPIO 或 FF 相关输入（来源：正文，Section 4.2.2）。

Table 1 显示，多数已有研究集中攻击 analog signal traces，可能因为研究者认为 digital signals 更鲁棒、更难攻击；但 UART、I2C、SPI、CAN Bus 和 MIPI CSI-2 等 digital buses 已有相关攻击实例，说明 coupling interface 仍有大量未系统探索的空间（来源：Table 1；正文，Section 4.2.2）。

#### 4.2.3 Coupling Path

作者将 coupling path 分为 capacitive coupling、inductive coupling、electromagnetic coupling 和 conducted coupling。Capacitive coupling 常用于 capacitive touchscreen 等对电场或电容变化敏感的目标，文中报告的有效频率包括 90 kHz 到 140-980 kHz，最大攻击距离为 7 cm（来源：正文，Section 4.2.3）。Inductive coupling 利用 mutual inductance，目标包括 Hall effect sensors、microphones、speakers、motors 等，报告频率可从 100 kHz 到数十或数百 MHz，最大攻击距离为 15 cm（来源：正文，Section 4.2.3）。

Electromagnetic coupling 同时利用变化的 electric field 和 magnetic field，可覆盖 tens of MHz 到 GHz 的频率范围，是 Table 1 中最常见的方式；部分案例报告攻击距离超过 6 meters，但现有 practical attacks 大多仍受实验设备限制停留在近距离（来源：Table 1；正文，Section 4.2.3）。Conducted coupling 通过物理连接传递 EM energy，通常是 power cable，因此需要 physical access，攻击范围最受限制（来源：正文，Section 4.2.3）。

### 4.3 Sample Manipulation

Sample manipulation 把攻击目标映射为 system state transitions，再映射为需要篡改的 sampler sample sequence。Single-sampler attack 最常见，因为 timing 和 amplitude 不需要跨 sampler 协调；multi-sampler attack 常见于 high-dimensional sensors，例如 touchscreen、keyboard 或 image sensor array。作者指出，选择不同 sampler 可能达到相似 state transition，但 timing/amplitude control 难度不同，而现有研究很少系统比较不同 state-sample mapping 策略（来源：正文，Section 4.3）。

#### 4.3.1 Timing Control

Timing control 分为三类：无 timing requirement、relative timing requirement 和 absolute timing requirement。Disrupting attacks 往往无需 timing control；某些 controlling attacks 只需在任意时间注入连续 sample sequence，即 relative timing；而更精确的 attacks 需要在特定 `n` 上改变 sample sequence，即 absolute timing。absolute timing 本身更强，也满足 relative timing requirement（来源：正文，Section 4.3.1）。

Relative timing 的难点是 carrier frequency 与 sampler sampling rate 不匹配，例如 coupling 频率常为 MHz，而 sensor sampling rate 常为 kHz。已有方法包括 pulse modulation，或利用 amplifier nonlinearity、ADC/ESD diode rectification/clipping、ADC aliasing 等 sampler non-ideal characteristics 实现 down-sampling（来源：正文，Section 4.3.1）。Absolute timing 的难点是外部攻击者必须知道系统内部状态，已有方法包括 passive eavesdropping 目标 EM emanations，或利用 proactive control 触发目标内部同步机制；作者认为把 IEMI 与 EM side-channel methodology 结合以建立 feedback control loop 是重要开放问题（来源：正文，Section 4.3.1）。

#### 4.3.2 Amplitude Control

Amplitude control 按攻击效果分为 relative amplitude control 和 absolute amplitude control。Relative amplitude control 只需让 `Samp[n]` 发生变化，常见于 disrupting attacks 或 binary-output samplers；absolute amplitude control 需要把 `Samp[n]` 改成具体值，例如把 thermometer reading 从 70 改到 80 degrees（来源：正文，Section 4.3.2）。

精确 amplitude control 需要让 `Vadv(t)` 落在上下阈值之间，已有攻击使用 AM、PWM、PSK 等 modulation 方法实现。作者指出，几乎所有精确 controlling attacks 都依赖 active control，即攻击者能直接观察 sampler output 并调整 `Vadv(t)`；利用 passive eavesdropping 非侵入式估计 `Samp[n]` 的方法尚未被充分探索。由于 `T(·)` 对距离、角度、位置高度敏感，精确攻击通常更适合 stationary targets，对 moving targets 的实践性仍受限制（来源：正文，Section 4.3.2）。

## 5. Defense Systematization

本节指出，IEMI defenses 明显落后于 attacks。自 2013 年 Kune 等工作详细讨论 primary attack methods 后，到 2025 年已有 70 多篇 attack papers 出现（来源：正文，Section 5）。许多 attack papers 会简短提到 EMC practices 作为防御，例如 layout optimization、differential signaling、twisted-pair cabling、shielding、filtering，但这些讨论常造成两个误解：一是以为 IEMI 成功只是因为设备 EMC 不达标；二是以为论文末尾简短列出的防御已经足够（来源：正文，Section 5）。

作者用 defense objective、deployment overhead 和 robustness 三个维度比较防御。Defense objective 包括 prevent、downgrade 和 detect；deployment overhead 包括所需 hardware/software/co-design expertise、cost，以及对 legacy/emerging systems 的适用性；robustness 分为 low、moderate、high（来源：正文，Section 5；Table 2）。

### 5.1 IEMI Coupling-Stage Defense

这一类防御通过削弱进入 target sampler circuitry 的 IEMI energy 来工作，目标是干扰 adversary 的 EM source、coupling interface 或 coupling path。

#### 5.1.1 Eliminate Coupling Interface

消除 coupling interface 的目标是移除可充当 unintended antenna 的电路组件，从根本上阻止攻击。方法包括 layout optimization、canceling common-mode interference 和 EM isolation。Layout optimization 通过减少暴露 traces 或优化元件结构降低 IEMI 敏感性，但真实场景验证不足。Differential signaling 和 balanced twisted cables 可抵消 common-mode noise，但已被 differential-mode injection 攻击绕过。EM isolation 用 optical fibers 替代 electrical cables，因光纤通过 photons 传输数据而天然免疫外部 EM interference，但重设计成本很高（来源：正文，Section 5.1.1；Table 2）。

作者指出，该方向缺少主动发现 coupling interface 的系统方法，多数防御仍是 attack-patch：攻击被发现后才补丁式处理特定 interface，无法给出 coverage guarantee（来源：正文，Section 5.1.1）。

#### 5.1.2 Block Coupling Path

Blocking coupling path 通过 attenuation 降低 `T(Vadv(t))`。EM shielding 可反射或吸收 EM energy，但会带来重量、成本和可用性代价；而且 robustness 较低，因为攻击者可以提高发射功率抵消衰减。例如 shielding 即使衰减 40 dB，资源充足的攻击者也可传输 `10^4` 倍功率来达到相同效果（来源：正文，Section 5.1.2）。Low-pass filter 可抑制系统功能频谱之外的高频 EM signals，但即使宽频昂贵滤波器也可能因短导线或 parasitics 留下漏洞（来源：正文，Section 5.1.2）。

作者对 Myth 1 的回应是：EMC 是在成本、尺寸、性能和合规之间做工程权衡，而不是追求完美安全；IEMI 威胁的问题不只是 EMC 不足，而是 adversarial scenario、经济约束和监管现实共同造成防护空隙（来源：正文，Section 5.1.2）。

#### 5.1.3 Detect EM Source

Detect EM Source 通过监控系统周围 EM environment 来发现攻击，通常需要额外硬件与检测软件。Monitor environmental disturbances 使用 antenna 连续监控异常 EM activity；Detect signal contamination 利用系统正常电行为知识，通过 reference conductor、redundant circuit 或 components 检测异常 high-frequency components 或 voltage anomalies（来源：正文，Section 5.1.3）。

该方向的主要限制是难以可靠区分 malicious signals、benign environmental noise 和正常系统波动，因此需要更完整的 IEMI characteristics profiling。作者观察到，hardware-based defenses 虽然被广泛讨论，但因制造、成本和部署权衡，大多数 proposed defenses 缺少实验验证（来源：正文，Section 5.1.3；Table 2）。

### 5.2 Sample Manipulation-Stage Defense

这一类防御关注 sample manipulation 阶段，目标是检测或阻止攻击者完成精确 state-sample mapping、timing control 和 amplitude control。

#### 5.2.1 Detect System State Deviations

多数现有防御通过 hardware-software co-design 检测 state deviation。Authentication and verification 通过 challenge-response、fingerprinting 或利用系统固有特性验证 signal/event authenticity，例如在 ADC sampler 的 on/off control signals 中嵌入 secret patterns。Anomaly detection 使用 statistical 和 temporal analysis 检测异常行为，方法包括 sensor fusion、time series forecasting 和 abnormal activities detection（来源：正文，Section 5.2.1；Table 2）。

作者指出，这类方法需要深度 domain knowledge，且可能被未建模的正常系统变化挑战。将其与 formal-method analysis of secure system behavior 结合是自然方向，但 IEMI defense 中几乎没有相关研究（来源：正文，Section 5.2.1）。

#### 5.2.2 Neutralize Timing Control

Neutralize timing control 通过阻止攻击者确定 target sampler 的 relative 或 absolute timing，把 controlling attack 降级为 disrupting attack。Varying sampling timing 可通过 clock frequency jitter 或 randomized scanning sequences 引入不确定性，但通常需要 hardware-software co-redesign；其 robustness 取决于 randomization 实现，且可能被 phase-coherent signal design 等更高级攻击同步（来源：正文，Section 5.2.2）。Obscuring application timing 则通过遮蔽或隐藏 side-channel emissions，阻止攻击者推断 absolute timing（来源：正文，Section 5.2.2）。

该方向的缺口是缺少针对 proactive absolute timing control 的防御，例如抵御 malicious device wake-up triggers 的 authentication，或抵御 physical access-based fault injections 的 tamper-resistant hardware（来源：正文，Section 5.2.2）。

#### 5.2.3 Neutralize Amplitude Control

Neutralize amplitude control 通过破坏攻击者的 amplitude control 来降低攻击影响。Increase operating voltage 提高 reference `R(t)`，使攻击者需要更高功率才能覆盖合法信号，但 robustness 较低。Relocating the target 利用 coupling channel `T(·)` 对距离、角度和位置敏感的特性，使 fine-grained amplitude control 更困难。Signal processing technique 则在 software domain 使用物理测量和 machine learning models 进行 denoising、canceling 或 anomalous input suppression（来源：正文，Section 5.2.3；Table 2）。

作者对 Myth 2 的回应是：大多数 proposed defenses 对 determined adversaries 不够 robust；攻击论文末尾未经评估的防御建议可能产生虚假的安全感，反而应明确未知风险并推动深入防御研究（来源：正文，Section 5.2.3）。

## 6. Discussion and Outlook

本节总结开放问题，并分别面向 attack researchers、defense researchers 和 general security practitioners 给出建议。

### 6.1 Advice For IEMI Attack Researchers

作者认为当前 attack research 对防御开发的推动不足，因为许多工作只展示 physical proximity proof-of-concept，long-range practicality 和 system-level impact 常是推测性的。未来攻击研究应更明确现实 adversary capabilities、部署条件和系统级后果，以帮助防御者判断优先级（来源：正文，Section 6.1）。

作者还提出需要 IEMI attack benchmarking methodology。现有研究中 attack distance 难以比较，因为 signal generation hardware、modulation settings、frequency/power limits、target-side conditions 等差异很大。作者建议 benchmark 标准化 measurement setups、outcome documentation 和 reporting formats，并报告 low-level measurements，如 probe-based voltage 或 fixed-location SNR，而不仅仅报告 distance claims（来源：正文，Section 6.1）。

另一个未来方向是 device susceptibility prediction。作者认为通过 simulation 预测设备易感性可以减少大量实验室手工测试，但这需要更深入的 device/vulnerability modeling 和数据驱动分析。论文发布的 IEMI attack database 被定位为支持这类预测的起点（来源：正文，Section 6.1）。

### 6.2 Advice For IEMI Defense Researchers

作者指出，现有 defenses 普遍缺乏跨系统适用性，因为它们高度依赖特定 coupling channel frequency response 或 sampler data format。未来应发展可复用、可参数化、可跨硬件和应用场景适配的 detection/prevention frameworks，可能利用 ML/AI 的 cross-domain learning，或构建基于硬件组件的 modular defense frameworks（来源：正文，Section 6.2）。

同时，防御研究需要更多 implementation and deployment。多数 defense analysis 仍停留在理论讨论或假设，缺少 prototype、COTS devices 和 manufacturer input 上的评估，因此难以衡量 effectiveness 与 cost，也阻碍厂商采纳（来源：正文，Section 6.2）。

### 6.3 Advice For General Security Practitioners

作者建议安全从业者、硬件设计者和软件系统设计者在 threat modeling 中显式考虑 IEMI。只要系统包含 electrical components，IEMI attack surface 就会长期存在（来源：正文，Section 6.3）。

作者特别强调 safety-critical infrastructures、与人体生理系统直接交互的设备，以及 emerging techniques。例如 brain-computer interfaces、portable DNA sequencers、quantum computers、AI sensors、autonomous driving、embodied AI 和 robotics 都可能因现代电子设备的高集成、微型化和 AI 功能扩展而面临更大 IEMI 风险（来源：正文，Section 6.3）。

## 7. Conclusions

论文总结称，该 SoK 分析了 80 多篇跨越二十余年的 IEMI security research，并提出统一框架帮助学术界和工业界理解、比较和缓解 IEMI attacks。作者的核心结论是，未来研究应从穷举式 vulnerability discovery 转向更深入的 theoretical analysis、quantitative modeling 和可部署防御设计（来源：正文，Section 7）。

## 8. Acknowledgment

本节列出资助来源和作者声明，包括 HK RGC Theme-based Research Scheme、HK RGC General Research Fund、China NSFC、Guangdong Provincial Key Lab 等支持，并说明 Kevin Fu 的参与仅代表学术合作，不涉及资金、材料、设备或非公开科学技术信息交换（来源：正文，Section 8）。

## Ethical Considerations

作者强调本文是 SoK，不引入新漏洞，也不对商业系统做新攻击实验；所有攻击向量均来自既有公开研究。论文承认 IEMI research 的 dual-use 风险，但认为统一 threat model 和结构化风险视图能帮助 defenders、manufacturers、regulators 和 CPS operators 主动加固系统（来源：正文，Ethical Considerations）。

为降低滥用风险，作者以较高抽象层次讨论攻击，不提供 exploit-ready configurations；IEMI database 和 benchmarking table 汇总的是 aggregated、comparative、non-operational 数据，并将重点放在 threat models、system-level effects 和 defense-oriented systematization 上（来源：正文，Ethical Considerations）。

## Open Science

作者发布并维护 GitHub repository，收集本文调研的 IEMI attacks and defenses literature；artifacts 可在 Zenodo 下载；同时将文献转换为 searchable open-source IEMI research database，供社区使用和持续扩展（来源：正文，Open Science）。

## A. Surveyed Works

Appendix A 说明本文调研了 80 多篇 IEMI attack 和 defense papers，覆盖 USENIX Security、IEEE S&P、ACM CCS、NDSS、ACSAC、AsiaCCS、RAID、WiSec、CHES、VehicleSec，以及 IMWUT、MobiCom、INFOCOM、ICCAD、SenSys、Sensors、IEEE T-EMC、T-MTT、EMC+SIPI 等安全、系统、网络和 EMC 社区来源。作者再次强调，过去二十多年中 IEMI attacks 数量几乎指数增长并显著超过 defense-oriented studies，但缺少系统比较方法（来源：Appendix A）。

## B. Modeling Details

Appendix B 给出 target sampler 的更形式化建模。Sampler `S[·]` 接收 input `V(t)`、clock `C(t)` 和 reference `R(t)` 并输出 `Samp[n]`；`Nbit` 表示 sampler output bit resolution，`Clip(x)` 限制饱和信号，clock edge 决定采样时刻和 instantaneous sampling rate（来源：Appendix B）。

Appendix B 还进一步解释 IEMI coupling 的 transfer function `T(·)`，它由攻击到目标表面的 propagation channel 和 coupling channel 组成，并受 injection distance、angle、casing material、board material、coupling interface location 等约束。amplitude control 的影响可通过 IEMI 下 sample 与无攻击 authentic sample 之间的 deviation `δsamp` 衡量（来源：Appendix B）。