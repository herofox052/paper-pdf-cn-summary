## 总体概括

这篇文章的大致领域是 air-gapped networks 中的 physical-layer covert channel / electromagnetic (EM) side channel。它要解决的问题是：已有 EM covert channels 很难同时满足高吞吐、长距离、穿墙能力和视觉不可察觉性，限制了在真实隔离环境中的实用威胁建模。

研究动机是数字视频线缆在传输 HDMI/TMDS 等高速数字视频流时会产生 EM leakage，而像素值的细微变化会改变 TMDS symbolization 和线缆上的辐射特征。作者据此提出 TrojPix：通过 imperceptible pixel modulation 在屏幕内容几乎不变的情况下诱导可控 EM emissions，使普通 digital video cables 变成 covert transmitter。核心方法包括 Pixel-to-Sample Mapping (P2S-Map)、imperceptible pixel modulation、Cross-Row Resilience Coding (CRRC)、multi-band sampling and fusion、Matched-Filter Correlation (MFC)、HBI-aware row boundary detection 和 Adaptive Decision Threshold (ADT)。

重要成果包括：TrojPix 在 9 个 COTS monitor manufacturers 和 15 根 COTS digital video cables 上验证，峰值吞吐达到 8.1 Mbps，最大距离达到 208 m，可穿墙，且在 fake screen-off mode 和 foreground embedding mode 下保持视觉隐蔽性（来源：Abstract；Table 1；Figure 1）。相比 Table 1 中的 prior work，BitJabber 最高为 300 kbps / 3 m，TEMPEST-Lora 为 21.6 kbps / 87.5 m，而 TrojPix 达到 8.1M bps / 208 m（来源：Table 1）。

## 1. Introduction

作者首先说明 air-gapped systems 常用于军事、政府、金融和核电等高保密场景，但物理隔离并不能完全阻止 covert channel。现有 thermal、acoustic、optical、power、magnetic 和 EM covert channels 各有局限：非 EM 类方法通常不能穿墙；EM 类方法难以同时取得高传输速率和远距离；许多方案还缺乏视觉隐蔽性（来源：Table 1）。

TrojPix 的关键观察是：对显示内容做微小 pixel-level modifications，会改变 Transition-Minimized Differential Signaling (TMDS) 编码后的高速数字比特模式，进而诱导可控 EM emissions。作者将问题分解为三个挑战：如何让不可见像素修改产生可检测 EM 信号；如何达到 sample-rate-level throughput；如何在长距离下保持通信质量。对应解决方案是 P2S-Map、MFC/preamble/clock alignment、LNA/band-pass filtering/multi-band fusion、CRRC 和 ADT（来源：正文，Section 1）。

## 2. Background

### 2.1 Fully-Digital Radios

本节解释 Fully Digital Radio (FDR) 的启发。传统 Software-Defined Radio (SDR) 仍需要 DAC、mixer、filter、amplifier 等模拟链路；FDR 则通过高速 binary switching sequence 在数字域近似连续波形，并通过 duty cycle、period、edge timing 控制幅度、频率和相位（来源：Figure 2）。这个背景支撑了后文观点：任何能产生高速二进制信号的接口，都可能成为 programmable RF source。

### 2.2 Software-Defined EM Emissions

Software-Defined Electromagnetic Emission (SDEE) 将设备运行时的非预期 EM leakage 视为可被软件间接调制的通信通道。与 FDR 依赖专用射频电路不同，SDEE 利用总线、内存、外设连接等高速数字接口的自然泄漏。软件控制表层行为的同时，也会改变设备可观测的 EM characteristics（来源：正文，Section 2.2）。

### 2.3 EM Leakage of Digital Video Cable

作者以 HDMI 为例说明 digital video cable 的泄漏机制：TMDS channel structure 包含 3 条数据差分对和 1 条 clock channel，像素颜色信息被 TMDS 编码后以高速串行方式传输（来源：Figure 3）。高速 switching current 会让视频线缆无意中充当天线；像素排列和亮度变化会塑造辐射模式。因此，显示视频流既在屏幕上渲染图像，也在外部 EM 空间中调制信号，这为 covert communication 提供基础。

## 3. Feasibility Analysis

作者先做 imperceptible display modifications 实验：在 1920×1080、60 Hz 显示条件下，只修改蓝色通道 least significant bit，并用 near-field magnetic probe 捕获视频线缆 EM radiation。结果显示，这种视觉上几乎无感的修改仍会在相同行和不同行的 EM signals 中产生可区分差异（来源：Figure 4；正文，Section 3）。

随后作者验证 bit transmission 可行性：在部分 data blocks 中修改蓝色通道 LSB，EM spectrum 在 fundamental 148.5 MHz 和 second harmonic 297 MHz 出现峰值；对应 time-domain waveforms 中可以清楚观察到 “10101010” alternating binary sequence（来源：Figure 5）。这说明像素模式与视频线缆 EM emissions 可以建立可恢复的二进制映射。

## 4. Threat Model

攻击目标是从 air-gapped network 中窃取敏感数据。受害主机处于高安全环境，通信接口禁用，但显示器开启并通过至少一根 digital video cable 连接。攻击者假设已植入携带 TrojPix 的 user-mode malware，不需要 administrator rights、system privileges 或 peripheral access；恶意软件可获取显示分辨率、生成视觉伪装 attack video，并由外部 commercial radio devices 接收 EM signals（来源：Figure 1；正文，Section 4）。

作者定义两种攻击模式。Fake Screen-Off Mode 将屏幕伪装成黑屏或待机状态，但视频线缆继续传输 covert data；检测到鼠标等用户交互后立即恢复并停止传输。Foreground Embedding Mode 则将 covert information 实时嵌入当前显示内容，适用于任意图像，通过微小像素或颜色调整保持视觉不可察觉（来源：正文，Section 4）。

## 5. Design

TrojPix 的系统结构包括 transmitter design、frame structure and coding、receiver design 三部分（来源：Figure 6）。整体思路是：发送端把秘密数据编码到像素块和采样时刻之间的映射中，并施加不可察觉调制；接收端从多个频带采样 EM signal，通过同步、行边界检测、自适应阈值和 FEC 恢复数据。

### 5.1 Transmitter Design

#### 5.1.1 TMDS Bitstream and Spectral Characteristics

每个像素映射到三个颜色通道，每个通道承载一个 `nb`-bit word；TMDS bit period 满足 `tb = tp / nb`。作者用 Dirac comb 和 Fourier transform 建模 TMDS serialized bitstream，指出频谱由间隔为 `1/tb` 的周期副本组成。实际接收器往往无法解析 individual TMDS bits，而只能保留 per-pixel average；但不同颜色对应不同 TMDS bit patterns，因此这些平均值仍含有可识别信息（来源：正文，Section 5.1.1）。

#### 5.1.2 Pixel Period and Modulation Window

调制需要与 pixel period 和 frame period 对齐。作者将调制限制在 effective area (EA)，不在 inactive area (IA) 中调制；有效调制窗口由 EA 占比、coding efficiency 和视觉感知约束共同决定。这一设计避免在 blanking / inactive 区域引入不可控扰动，并把视觉约束纳入发射端模型（来源：正文，Section 5.1.2）。

#### 5.1.3 Pixel-Sample Mapping

P2S-Map 将二维像素扫描序列映射到一维 receiver sampling instants。每个 symbol span 包含 `Ssys` 个 samples，理想每符号像素数 `πsym = Ssys FPIX / Fs`；`Ssys` 越大，processing gain 和抗干扰能力越强，但 symbol rate 越低。该结构允许吞吐率随 receiver sampling rate 成比例扩展，是 TrojPix 高速通信的核心（来源：正文，Section 5.1.3）。

#### 5.1.4 Imperceptible Pixel Modulations

作者提出两种像素调制方式。Intra-Row OOK Modulation 在同一 symbol window 内对像素施加小幅同极性亮度变化，将 bit 映射为 radiated waveform intensity difference。Inter-Row Differencing 将相邻行成对，以相反极性修改，使视觉能量相互抵消而 RF energy coherent addition，从而在长距离或复杂图像条件下提高辐射功率，同时保持视觉隐蔽性（来源：正文，Section 5.1.4）。

### 5.2 Frame Structure and Coding

#### 5.2.1 Frame Structure

每个 communication frame 由 Header 和 Data 组成。Header 包含 Frame Synchronization Window (FSW) 和 preamble，用于 frame identifier、同步和阈值初始化；Data 以 Line Synchronization Window (LSW) 开始，随后是 private data payload（来源：Figure 6；正文，Section 5.2.1）。

#### 5.2.2 Channel Modeling

作者将视频线缆 covert payload 表示为 binary sequence，并用 burst-error vector 表示 line interference。由于 display jitter、occlusion、RF interference 等会造成整行或连续区域损坏，作者采用 Gilbert-Elliott (GE) channel model，把信道状态分为 good / bad，并用 burst length 描述连续错误（来源：正文，Section 5.2.2）。

#### 5.2.3 Coding and Interleaving

为避免 single-line burst 破坏整个 codeword，TrojPix 使用 interline interleaving：把同一 codeword 的相邻 coded symbols 分散到不同行。输入 bitstream 先分块，再编码成长度为 `n` 的 codewords，随后通过 interleaving permutation 发送。这降低了行级 burst error 对 FEC 的压力（来源：正文，Section 5.2.3）。

#### 5.2.4 Error Dispersion and Recoverability

作者给出 recoverability 分析：在 progressive-row video channel 中，连续像素/行 burst 经过 interleaving 后，每个 codeword 中的最坏损坏符号数受 interleaver span `χ` 控制。若 `χ` 足够大，burst errors 会被分散成 decoder 可纠正的 isolated symbol errors，从而提高成功恢复概率（来源：正文，Section 5.2.4）。

### 5.3 Receiver Design

#### 5.3.1 Multi-Band Sampling and Fusion

接收端对多个频带分别 demodulate，再根据每个频带的 SNR 和 preamble correlation 估计 reliability weights，执行 cross-band linear fusion。该设计利用 fundamental 和 harmonic bands 中的冗余信号，提高低 SNR 和长距离条件下的判决稳定性（来源：Figure 5；正文，Section 5.3.1）。

#### 5.3.2 Matched-Filter Correlation

高速视频 covert communication 对 row/frame synchronization 很敏感，错位会导致整行符号错误。TrojPix 使用 bipolar template 的 Matched-Filter Correlation，并进一步用 normalized cross-correlation 消除 channel gain、brightness drift 和 row-to-row amplitude mismatch。为排除 image texture 或 multipath 造成的假峰值，作者加入 peak-to-secondary ratio 和 double-threshold rule（来源：正文，Section 5.3.2）。

#### 5.3.3 HBI-Aware Row Boundary Detection

由于 digital video cable 按 progressive scanning 传输，行边界前后分别对应 horizontal inactive area 和 effective area。接收端比较边界候选点前后窗口能量，结合 IA-only statistics、Hann window 和 SNR-adaptive parameters 判断 row boundary。这一步用于恢复行结构，为后续 P2S 解码提供时间对齐（来源：正文，Section 5.3.3）。

#### 5.3.4 Adaptive Decision Threshold

每帧 preamble 被用作 pilot 来估计 decision threshold。ADT 通过扫描 candidate thresholds 最小化 preamble bit-error rate，并用 exponential smoothing 抑制慢漂移；随后根据 preamble orientation statistic 确定 decision polarity，对 data segment 做符号判决，最后执行 de-interleaving 和 FEC decoding。该机制面向 low-SNR / long-range operating regime，避免固定阈值导致严重退化（来源：正文，Section 5.3.4）。

## 6. Evaluation

### 6.1 Experimental Setup

实验在 indoor 和 outdoor 场景中进行，发送端为显示器加视频线缆播放 attack video；接收端使用 USRP X310、UBX-160 daughterboard、TFN W3 directional antenna 和 FOSTTEK FST-RFAMP 09 LNA，默认 sampling rate 为 10 MHz；编码和解码由 Python 3.10.9 实现（来源：Figure 7；正文，Section 6.1）。

### 6.2 Metrics

评价指标包括 Bit Correct Rate (BCR)、Signal-to-Noise Ratio (SNR)、Structure Similarity Index Measure (SSIM) 和 Learned Perceptual Image Patch Similarity (LPIPS)。BCR 衡量接收比特正确率；SNR 基于 Welch’s method 的 PSD 估计；SSIM 和 LPIPS 用于评估嵌入前后图像的结构和感知相似性（来源：正文，Section 6.2）。

### 6.3 Experimental Results

#### 6.3.1 Impact of Different Video Cables

作者测试 15 根 COTS digital video cables，厂商包括 UGREEN、SAMZHE、HP、CHOSEAL、JIANGDUN、JINGHUA、PHILIPS 和 DELL，长度覆盖 0.5 m、1 m、1.5 m、2 m、3 m、5 m；显示器为 Dell U2417H，分辨率 1920×1080@60 Hz，接收天线距目标 20 m。平均 BCR 为 99.20%，平均 SNR 为 15.99 dB；使用 FEC 后所有线缆均完全正确（来源：Table 2）。不同厂商和长度差异较小，说明 TrojPix 对线缆差异较鲁棒。

#### 6.3.2 Impact of Different Monitors

作者在来自 9 个厂商的 12 台 COTS displays 上测试，包括 DELL、AOC、Redmi、PHILIPS、Lenovo、SAMSUNG、LG、HUAWEI 和 TCL。设置为 1920×1080@60 Hz、1.5 m UGREEN video cable、20 m 接收距离。平均 BCR 为 99.13%，平均 SNR 为 15.25 dB；Table 3 中最低 BCR 为 99.01%，最高条目为 99.26%，使用 FEC 后所有 monitors 完全正确（来源：Table 3）。

#### 6.3.3 Impact of Resolution

作者测试 800×600、1280×720、1366×768、1600×900、1920×1080 五种分辨率，刷新率固定 60 Hz。结果显示 BCR 变化很小，最高为 99.19%（1366×768），最低为 99.11%（800×600），SNR 变化也很小（来源：Figure 8）。作者据此认为显示分辨率对 covert communication performance 影响有限。

#### 6.3.4 Impact of Distance

距离实验从 20 m 到 120 m，每 20 m 递增。随着距离增加，raw bitstream BCR 因 signal attenuation 和 multipath effects 下降；TrojPix 在 20 m 达到 99.19% BCR，在 120 m 仍达到 91.02% BCR（来源：Figure 8）。在 outdoor 环境中进一步增加距离，208 m 时仍能恢复完整 data packet，完成 preamble acquisition、lock establishment 和 CRC check（来源：正文，Section 6.3.4）。

#### 6.3.5 Through-Wall Evaluation

穿墙实验使用 30 cm concrete wall，接收天线距离目标 10 m，分辨率为 1920×1080@60 Hz。结果显示，SAMZHE 的 BCR 下降最多，穿墙后下降 1.49%；PHILIPS 下降最小，仅 0.3%；平均 BCR 从穿墙前 99.96% 降至穿墙后 99.14%（来源：Figure 9；正文，Section 6.3.5）。作者认为墙体材料对 TrojPix 的影响有限。

#### 6.3.6 Impact of Sampling Rate

作者测试 5 MHz、10 MHz、15 MHz 和 20 MHz sampling rates。对应 BCR 分别为 99.20%、99.13%、99.19% 和 99.21%；最大可达 transmission rate 分别为 1.8 MHz、3.8 MHz、5.9 MHz 和 8.1 MHz（来源：Figure 9；正文，Section 6.3.6）。这说明吞吐随 sampling rate 增长而提升，与 P2S-Map 的设计目标一致。

#### 6.3.7 Impact of Angle

接收天线角度从 0° 到 360°，每 45° 测一次，距离为 20 m。不同方向下 BCR 和 SNR 仅小幅波动，平均 BCR 为 99.16%，平均 SNR 为 14.96 dB（来源：Figure 10；正文，Section 6.3.7）。这表明 TrojPix 对天线朝向具有一定鲁棒性。

#### 6.3.8 Transmission in Different Scenarios

作者选取 webpage 和 natural scene 两种视觉场景，将 payload 嵌入对应视频帧。嵌入图像与原图的 SSIM 分别为 0.998 和 0.999，LPIPS 分别为 0.002 和 0.005；接收端重构图像的 BCR 分别为 99.82% 和 99.36%（来源：Figure 11；正文，Section 6.3.8）。50 名志愿者的主观感知实验中，25 名男性和 25 名女性均未报告可感知差异（来源：Table 4）。

#### 6.3.9 Transmission of Different Size of Files

作者从 Mahoney dataset 的 enwik8 corpus 中选取 10 KB、100 KB、1 MB 和 10 MB 文件片段作为 payload。发送端为 DELL U2417H，1920×1080@60 Hz，1.5 m UGREEN cable，接收距离 10 m。10 KB、100 KB、1 MB 和 10 MB 的传输时间分别为 33 ms、420 ms、4.13 s 和 41.6 s，BCR 和 Char Accuracy 均为 100%（来源：Table 5）。正文还指出 10 MB payload 的传输速率为 2.016 Mbps（来源：正文，Section 6.3.9）。

#### 6.3.10 Impact of Shielding

作者测试 aluminum foil tape (Al)、tinned copper mesh (TC)、ferrite sheet (FS) 和 high-permeability ferronickel alloy (FN) 对视频线缆的额外屏蔽效果，接收距离为 20 m。tinned copper braided shielding 造成最大性能下降，成功率降至 91.02%；其他材料也导致不同程度下降，但所有情况下成功率仍高于 91%（来源：Figure 12；正文，Section 6.3.10）。结论是额外 EM shielding 可削弱 TrojPix，但不足以根本阻断 covert channel。

#### 6.3.11 Impact of Multiple Monitors

作者在目标显示器 0.5 m 内逐步加入 1 到 3 台正常工作的 nearby active monitors，所有显示器设置为 1920×1080@60 Hz，接收距离 20 m。BCR 从无相邻显示器时的 99.19% 降至 3 台相邻显示器时的 98.81%，SNR 从 15.54 dB 降至 15.02 dB（来源：Figure 12；正文，Section 6.3.11）。因此附近显示器会带来轻微干扰，但不会显著破坏通信可靠性。

## 7. Discussion

### 7.1 Defense

作者讨论两类防御。第一类是 EM Shielding and Signal Interference：基于 Faraday cage 原理对关键组件和线缆进行屏蔽，或部署 EM interference equipment 覆盖目标频段；但这些方案成本较高，且实验表明屏蔽只能部分降低通信成功率。作者认为使用 EM leakage-free video interfaces，例如 fiber-optic 或 wireless video interfaces，可能更有效（来源：Section 7.1；Section 6.3.10）。

第二类是 Random Transmission and Pixel Smoothing：由于 TrojPix 依赖 TMDS 的顺序传输特性，可以通过随机化 TMDS signal sequence 使攻击者难以预测和恢复有效信息；也可以通过 pixel smoothing 减少 adjacent pixels 之间的 bit flips，使不同信息对应的泄漏特征趋同。不过 randomized transmission 需要更高硬件和架构改造成本，而 pixel smoothing 主要涉及编码算法调整（来源：正文，Section 7.1）。

### 7.2 Future Work

作者计划将方法扩展到更多主流 video interfaces 和 display devices，并在不同 refresh rates、hardware combinations 等系统配置下测试 universality。未来还会研究更高效灵活的 modulation coding 和 signal reception schemes，以提升通信速率、稳定性和隐蔽性，并开发更实际的 EM leakage protection schemes（来源：正文，Section 7.2）。

## 8. Related Work

### 8.1 EM Side-Channel on Cryptographic Keys

本节回顾 EM side-channel 在 cryptographic key extraction 中的发展，包括 FPGA、CPU、SoC、smartphone、IoT devices 上的密钥恢复攻击，以及 SCNIFFer 等自动化 EM leakage 探测平台。作者强调既有 EM side-channel 研究主要关注从大量泄漏中恢复小规模精确密钥，而本文关注的是把 video-cable emissions 用于 covert communication 和敏感数据恢复（来源：正文，Section 8.1）。

### 8.2 Covert Communication Technology

作者回顾 thermal、acoustic、optical、magnetic、power、USB、memory bus、SATA cable、video cable 等 covert channels。与这些方法相比，TrojPix 的区别在于：它首次展示了通过 digital video cables 产生 controllable signals，并同时实现 visually imperceptible high-speed covert communication。正文称 TrojPix 的 8.1 Mbps 速率相比 SOTA 300 kbps 提升超过 27 倍，208 m 距离相比 SOTA 87.5 m 提升约 138%（来源：正文，Section 8.2；Table 1）。

## 9. Conclusion

论文总结称，TrojPix 利用 digital video cables 的 controllable EM emissions，通过 imperceptible pixel-level modulation 实现不需要 system privileges 或 hardware modifications 的稳定高吞吐 covert communication。系统从 signal construction、modulation 到 long-distance decoding 完整设计并验证。实验显示其峰值传输速率最高 8.1 Mbps，最大传输距离 208 m，超过既有 SOTA，并揭示了此前被低估的 digital video cable information leakage risk（来源：正文，Section 9）。

## 10. Acknowledgment

本节列出资助来源，包括 National Natural Science Foundation of China、Shandong Science Fund、Ministry of Industry and Information Technology of China、Quancheng Laboratory 和相关重点实验室项目（来源：正文，Section 10）。

## 11. Ethical Considerations

作者讨论研究伦理和潜在影响。利益相关方包括 hardware manufacturers、处理敏感信息的组织、end users、security researchers and practitioners。作者称所有实验均在作者控制的硬件上进行，使用 synthetic 或 non-sensitive data，未涉及 third-party systems、real user data 或 operational environments。为降低滥用风险，作者表示不发布 end-to-end attack toolchains、optimized parameters 或 deployable covert-channel configurations，并已与若干 cable manufacturers 进行 responsible disclosure（来源：正文，Section 11）。

## 12. Open Science

作者表示为支持 reproducibility，论文提供 source code 和 related dataset，并将其发布在 Zenodo，附带使用和复现实验的指南（来源：正文，Section 12）。