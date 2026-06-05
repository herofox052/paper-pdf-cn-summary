## 总体概括

这篇文章的大致领域是 provably secure steganography，尤其是基于 generative model / LLM 的文本隐写。它要解决的问题是：现有 PSS 方法如 METEOR、DISCOP、SparSamp 等通常要求 sender 和 receiver 都能访问 explicit model distribution，但现实 API 往往只返回 samples，不暴露 token probability。研究动机是让隐写能在只支持 seed-controlled sampling 的 model API 上实现，同时保持 cover distribution 与 stego distribution 的 computational indistinguishability。

作者提出的核心方法是 Adaptive Dynamic Sampling (ADS)：对同一 history 用不同 seed 从 model API 采样多个 candidate tokens，把可能的 secret bit strings 映射到这些 samples，再选择真实 secret prefix 对应的 token 输出；遇到多个 bit strings 映射到同一 token 的 collision 时，不立即截断，而是维护 collision set，并在集合过小时通过追加 `0/1` 动态扩展，以提高 capacity。实验在 uniform distribution、WILD QA、XHS 三类数据/场景和 MISTRAL、QWEN、LLAMA 3 三个约 7B LLM 上进行，显示 ADS 在不知道 explicit distribution 的情况下达到与现有 PSS 方法相当甚至更高的 embedding capacity、接近 random sampling 的语言质量、约 0.03 sec/token 的时间开销，以及 1.0000 bit-level decoding Success Rate（来源：Table 2, Table 3）。

## 1. Introduction

论文指出，steganography 的目标是不仅隐藏 secret message 内容，还隐藏通信行为本身；normal carrier 称为 cover，包含隐藏信息但外观正常的 carrier 称为 stego。随着 ChatGPT、Diffusion models 等 generative models 能生成逼真 carrier，generation-based steganography 成为主流，但 heuristic 方法如 Bins、AC、HC、ADG 可能改变原模型分布，容易被 steganalysis classifier 检测。

Provably Secure Steganography (PSS) 要求 stego distribution 与 cover distribution 在计算上不可区分。现有 METEOR、DISCOP、iMEC、SparSamp 等方法依赖 explicit model distribution；而许多高质量 API 不暴露分布，只提供 samples。本文的贡献是在只需 model API 接受 seed 并输出 token 的条件下，提出带形式化安全证明的 PSS 方法；其复杂度为 stream mode 下 `O(2^N)`，解码正确率 100%，其中 `2^N` 可在 `2^2` 到 `2^15` 间变化（来源：Table 1）。

## 2. Related Work

### 2.1 Definition of Security

论文回顾两类隐写安全定义：Cachin 使用 stego 与 cover distribution 的 KL-Divergence 衡量安全，`DKL(PS || PC)=0` 表示 perfect security；Hopper 从 computational complexity 角度定义 security，要求任何 PPT adversary 在 chosen hiddentext attack 下都不能有效区分 `Encode` oracle 与 `Model` oracle（来源：正文，Section 2.1）。

### 2.2 Entropy Coding Based Steganography

Entropy coding based steganography 利用 source coding 与 information embedding 的对偶关系，包括 arithmetic coding (AC) 与 Huffman coding (HC)。这类方法能启发如何提高 embedding rate，但存在 randomness reuse 或 codeword probability 与 symbol probability 不匹配的问题，会导致 stego 更易检测（来源：正文，Section 2.2）。

### 2.3 METEOR

METEOR 通过逐步 re-encrypt embedded bits 解决 randomness reuse，并在 entropy 足够时进行 embedding；但每步 re-encryption 会截断 coding process，浪费低熵 LLM distribution 中的剩余 entropy。其 original / reordered 复杂度分别为 `O(|V|)` 和 `O(2^{|H(P)|}|V|)`（来源：Table 1；正文，Section 2.3）。

### 2.4 Distribution Copies

DISCOP 基于 distribution copies：当 `r` 与 `r+1/2 mod 1` 等随机位置指向不同 tokens 时，可根据 secret bits 选择 token。其 capacity 受 distribution overlap 限制，reordered / Huffman-tree variant 的典型复杂度为 `O(|V|log|V|)`（来源：Table 1；正文，Section 2.4）。

### 2.5 Minimum Entropy Coupling (MEC)

MEC 方法试图在 uniform n-bit codewords 与 language model distribution 间构造 minimum-entropy coupling，再按 secret prefix 采样 token。论文指出 MEC 是 NP-hard，近似算法仍有 capacity loss，且 iMEC 由于 probabilistic decoding 不能保证 deterministic error rate，实验中也表现出 correctness instability（来源：Table 1；正文，Section 2.5）。

### 2.6 SparSamp

SparSamp 基于 DISCOP，通过 sparse sampling 和 entropy accumulation 提升 capacity，是较新的 PSS 方法。但它仍要求 sender/receiver 共享 explicit model distribution，并采用 fixed-length secret blocks，不能充分利用 cover text entropy（来源：正文，Section 2.6）。

## 3. Method

### 3.1 Notations

论文定义 key `k`、security parameter `λ`、finite bit strings、adversary `A`、以及带 `Model` 和 `k` 下标的 encoding/decoding algorithms。符号系统服务于后续 correctness 和 computational indistinguishability proof（来源：正文，Section 3.1）。

### 3.2 Prelimilary

作者将 model API 抽象为 sampleable channel `C_k(h) -> t`，即基于 history `h` 和共享 key/seed 输出 covertext token。Steganography scheme 定义为 `(KeyGen, EncModel,k, DecModel,k)`，要求 correctness：`Dec(Enc(m,h),h)=m` 只允许 negligible error；security：任何 PPT adversary 不能区分 `EncModel,k(m,h)` 与 `Model(h)`（来源：正文，Section 3.2）。

### 3.3 Intuition

方法基于两个 insight。第一，如果从 API 采样多个 candidate tokens 后均匀选择一个，输出分布仍等于模型原始分布；因此可建立 `F:{0,1}^N -> V`，将 N-bit strings 映射到 samples，并用 secret prefix 选择 token。第二，collision 不影响 embedding，只影响 decoding；因此作者维护所有与真实 message collision 的 candidates，而不是像 METEOR 那样频繁提取 shared prefix。Figure 2 展示了 `N=2`、collision set 最大为 4 时的 encoding 示例（来源：Figure 2）。

### 3.4 Our Steganography Scheme

整体方案要求 sender 和 receiver 共享 secret key、history、以及支持 seed input 的 model API。Figure 1 展示通信框架：sender 根据 secret message 和 model API samples 生成 stego tokens，receiver 用同样 key/seed 重放 sampling 并恢复 bits（来源：Figure 1）。

#### 3.4.1 Encoding (Adaptive Dynamic Sampling)

Encoding 初始令 collision set `CS={0,1}^N`。每一步对 `CS` 中每个元素生成 seed 并调用 `Model_seed(h)`，构造映射 `F(e)=t`；输出真实 secret prefix 对应的 token `F(m_1:l)`；随后保留所有映射到该 token 的 candidates 作为新 `CS`。若 `|CS|<2^{N-1}`，就对每个元素追加 `0/1` 扩展，直到大小回到 `[2^{N-1},2^N]`，从而在 collision 较少时增加 secret bits，在 collision 较多时先排除假 candidates。Algorithm 1 给出完整 encoding 伪代码，Figure 3 展示无扩展与扩展 `L` 次两种情况（来源：Algorithm 1；Figure 3）。

#### 3.4.2 Decoding

Decoding 与 encoding 基本对称：receiver 用相同 key 和 history 生成相同 seeds、得到相同 samples 与映射 `F`，再根据收到的 stego token 过滤 collision set，并执行同样的 expansion。处理完全部 stego tokens 后，输出 collision set 中所有 strings 的 shared prefix 作为 decoded message。Algorithm 2 给出完整 decoding 伪代码（来源：Algorithm 2）。

### 3.5 Proof of security

安全证明先说明单 bit 情况：若采样 `c0,c1`，则 encoder 输出任一 token `a` 的概率等于 model 输出 `a` 的概率；多 bit 情况同理，因为算法只做多次独立采样而不扭曲原分布。形式化证明通过 games `G0-G3`：`G0` 是 secret-controlled steganographic sampler，`G1` 随机选 candidate，`G2` 将 PRG seeds 替换为 random seeds，`G3` 是直接 model sampling；`G1≈cG2` 依赖 PRG 安全性，`G2=G3` 依赖 i.i.d. sampling，因此 stego 与 cover computationally indistinguishable（来源：Figure 4；正文，Section 3.5）。

## 4. Experiment & Discussion

### 4.1 Experiment Settings

实验任务聚焦 text generation。Baselines 包括 random sampling、ideal steganography algorithm、METEOR、DISCOP、DISCOP Reorder、SparSamp、iMEC；DISCOP 及其 variants 用 Cython，其余用 Python。数据包括 uniform distribution、WILD QA、XHS Chinese social media text；模型包括 MISTRAL、QWEN、LLAMA 3，规模约 7B。每次测试生成 1,000 samples，`top-p=1.0`、temperature `1.0`、max generated length `500`，硬件为 `2 x NVIDIA A5000 GPUs (32GB RAM)` 与 `24 x Intel Xeon w5-3423 CPUs`（来源：正文，Section 4.1）。

### 4.2 Metrics

#### 4.2.1 Security

Security 通过 TS-CSW steganalysis model（基于 pre-trained BERT）和 linguistic quality 评估。检测器用 1,000 stego/cover samples，按 `3:1:1` 划分 train/validation/test，learning rate 为 `1e-4`，训练 3 epochs，重复 3 次并报告平均 F1（来源：正文，Section 4.2.1）。

#### 4.2.2 Efficiency

Efficiency 用平均 stego generation time 衡量，即总耗时除以 embedded message length，单位为 sec/token，越低越好（来源：正文，Section 4.2.2）。

#### 4.2.3 Capacity

Capacity 相关指标包括 entropy（bits/token）、embedding capacity（成功嵌入并提取的 bits/token）和 utilization `U=Ceff/H`。`U=1` 表示达到理论 entropy limit（来源：正文，Section 4.2.3）。

#### 4.2.4 Correctness

Correctness 用 bit-level Success Rate (SR) 衡量，即 decoded bit sequence 与 original bit sequence 的逐 bit 一致率；`SR=1` 表示完全正确解码（来源：正文，Section 4.2.4）。

### 4.3 Evaluation Results and Discussion

#### 4.3.1 On the Capacity & Entropy

在 WILD 上，ADS 的 embedding capacity / utilization 分别为：MISTRAL `0.8964 / 0.9137`、QWEN `1.8789 / 0.9103`、LLAMA 3 `0.6572 / 0.9352` bits/token/utilization（来源：Table 2）。在 XHS 上，对应结果为：MISTRAL `2.0378 / 0.9308`、QWEN `3.4928 / 0.9393`、LLAMA 3 `1.2560 / 0.9223`（来源：Table 3）。Uniform distribution 实验显示，随着最大采样数 `2^N` 接近 vocabulary size，embedding capacity 渐近接近 uniform entropy；采样次数越多，capacity 越高（来源：Figure 5）。

#### 4.3.2 Time Efficiency

ADS 的运行时间主要受 sampling time 和 model generation speed 限制。WILD 中 ADS 的时间约为 `0.0293-0.0313 sec/token`，XHS 中约为 `0.0298-0.0314 sec/token`，与 random sampling 非常接近，并明显快于 iMEC 的数秒级开销（来源：Table 2；Table 3）。论文还指出平均每 token 处理时间低于 100 ms；当 `N` 或 sampling budget 增大时，时间会自然增加（来源：正文，Section 4.3.2）。

#### 4.3.3 On the Generation Quality of Stego

ADS 生成文本的 PPL 和 distinct-n 与 random sampling 接近，符合其分布保持的安全证明。例如 WILD 上 ADS 的 PPL 为 MISTRAL `2.0788`、QWEN `4.7569`、LLAMA 3 `1.7035`；XHS 上为 MISTRAL `4.9094`、QWEN `13.3314`、LLAMA 3 `4.3966`（来源：Table 2；Table 3）。TS-CSW F1 接近 50%：WILD 上 ADS 为 `50.18%`、`49.83%`、`49.73%`，XHS 上为 `50.81%`、`49.83%`、`49.66%`，说明检测器基本接近随机判别（来源：Table 2；Table 3）。

#### 4.3.4 Decoding Correctness

ADS 在所有 WILD 和 XHS 设置中 SR 都为 `1.0000`，说明在实验范围内实现 deterministic、bit-level invertible decoding；相比之下 iMEC 在多组设置中 SR 低于 1，例如 WILD MISTRAL 为 `0.8825`、LLAMA 3 为 `0.8432`，XHS LLAMA 3 为 `0.8631`（来源：Table 2；Table 3）。

### 4.4 Examples of generated stegotexts

论文展示了 LLAMA 3 在 WILD prompt 上生成的 stegotext examples，ADS 输出与 random sampling、METEOR、DISCOP、SparSamp、iMEC 的文本质量难以区分（来源：Table 4）。论文还展示了 `gpt-3.5-turbo-1106` 生成的 ADS stegotext，针对 “What is Steganography?”、“Give me a short introduction to large language model.” 和 “1+1=?” 等 prompts 能生成流畅、自然的回答（来源：Table 5）。

## 5. Limitations

主要限制有三点。第一，ADS 需要 model API 支持 seed control；虽然 Qwen-max、Qwen-Plus、gpt-4-1106-preview、gpt-3.5-turbo-1106、Midjourney、Stable Diffusion 等系统可提供 seed 参数，但第三方 API 的 deterministic sampling 不一定严格保证，且可能随 provider policy 变化（来源：正文，Section 5）。第二，应用到 image/video models 理论可行，但生成单个 image/video sample 成本远高于文本，现实部署效率较差（来源：正文，Section 5）。第三，当前实现未专门优化 sampling acceleration；当每步 samples 数设为 `2^14` 时，每个 stego token 约需 `0.02-0.04` 秒，sampling budget 继续增大会带来额外开销（来源：正文，Section 5）。

## 6. Conclusion

论文提出基于 Adaptive Dynamic Sampling 的 PSS scheme，在不需要 explicit model distribution 的情况下，通过 seed-controlled model API sampling 和动态 collision set 管理，将 secret messages 嵌入 sampling indices，同时不改变模型原始生成过程。实验表明，该方法在三个 LLM 和三个数据/分布设置中取得较高 generation quality、efficiency 和 capacity，可与依赖 explicit distribution 的 PSS 方法竞争（来源：正文，Section 6；Table 2；Table 3）。

## 7. Acknowledgments

作者说明本工作受 Natural Science Foundation of China Grant U2336208 支持（来源：正文，Section 7）。

## 8. Ethical Considerations

论文承认 steganography 具有 dual-use 风险：它可保护过度监控环境中的记者和普通用户，也可能被恶意用户用于隐藏非法内容或有害协作。作者将 secret information 抽象为 random binary bitstream，并认为本文相对于已有 PSS constructions 不会实质性加剧伦理风险（来源：正文，Section 8）。

### 8.1 Stakeholder and Dual-Use Risk Analysis

论文将 stakeholders 分为 steganography users 和 monitors。Users 包括合法隐私保护者与恶意使用者；monitors 包括非法监控者和合法 defenders，如 trust-and-safety teams 与 forensic analysts。作者强调本工作的动机是抵抗 illegal monitors，但也承认同样的隐蔽性可能被滥用（来源：正文，Section 8.1）。

### 8.2 Mitigating Potential Harm

作者将系统定位为 theoretical prototype，而非 production-ready system；实验均离线、sandboxed，不将 stegotext 发布到 live networks。若发布代码，将限定 research use，不提供 operational keys 或显著提升攻击能力的 artifacts；同时会发布 evaluation protocols 和 steganalysis baselines，并说明 provable indistinguishability 只针对 cover distribution，不覆盖 user/network behavior，因此 behavior-based defenses 仍适用（来源：正文，Section 8.2）。

## 9. Open Science

论文说明 steganography algorithms 和 prompts 已发布在 Zenodo，项目包含 ADS encoding/decoding algorithms、实验 prompts 以及 Python environment dependencies（来源：正文，Section 9）。