## 总体概括

这篇文章的大致领域是 text-to-image diffusion models 的 serving-system security，核心关注点是为降低生成开销而引入的 approximate cache。它要解决的问题是：approximate cache 会复用相似 prompt 的 intermediate states，从而打破不同用户请求之间的隔离，产生传统模型攻击之外的新攻击面。

研究动机是 diffusion models 生成成本高，NIRVANA 等 approximate caching 技术能跳过部分 denoising steps 提升效率，但缓存中的 prompt/state 也会泄露 timing 与 image-structure 信息。作者复现 Adobe NIRVANA approximate cache，在 FLUX 与 Stable Diffusion 3 Medium (SD3) 上，使用 DiffusionDB 与 Lexica 真实 prompt 数据集，在 cloud GPU 环境中评估风险。

作者提出两个攻击原语：一是 cache hit 会降低 latency，攻击者可用 timing 判断 hit/miss；在 H100 上跳过 10% steps 分别让 FLUX 与 SD3 降低 0.92 s 和 0.48 s latency（来源：正文，Section 1；Figure 2）。二是命中同一 cached prompt 的生成图像具有更高 SSIM，可用于判断多个 probing prompts 是否对应同一缓存项（来源：Figure 3）。

基于这两个原语，论文展示三类远程攻击：remote covert channel、prompt stealing attack CacheExposer、image poisoning attack CachePoison。关键结果包括：covert channel 在 FLUX/SD3 上分别达到 97.8%/95.8% overall accuracy（来源：Table 1）；CacheExposer 恢复 prompt 的 CLIP semantic similarity 平均约 0.75-0.81，明显高于 Naive Probing 的约 0.67（来源：Figure 11）；CachePoison 在多个模型与数据集上比 direct injection 造成更多 poisoned cache hits 和 logo rendering（来源：Table 5）。

## Abstract

摘要指出，diffusion models 虽然强大但计算昂贵，approximate caching 通过复用相似 prompt 的 intermediate states 降低成本。该优化引入跨用户隔离破坏。作者系统评估其安全风险：第一，构造通过 approximate cache 传递信息的 remote covert channel；第二，提出从 cache hit 中恢复已有 cached prompts 的 prompt stealing attack；第三，提出 poisoning attack，把攻击者 logo 嵌入先前窃取的 prompt，使后续命中 poisoned cache 的请求在未显式要求 logo 时也生成 logo。所有攻击都只通过远程 serving interface 完成。

## 1. Introduction

作者先说明 text-to-image diffusion models 已被 Google、Adobe、OpenAI 等商业系统采用，用户通过 prompt 生成角色设计、艺术图像和广告素材。但 diffusion inference 需要多步 denoising，生成单张图需要数秒，因此业界和学界开始使用 semantic cache 与 approximate cache 降低计算开销。

approximate cache 不直接复用最终输出，而是复用相似 prompt 的 intermediate states，然后从中间 denoising step 继续生成。这带来更好的 text-image alignment，但也把之前用户的 prompt/state 暴露给后续相似请求。作者复现 NIRVANA，在 FLUX、SD3、DiffusionDB、Lexica 上部署真实 cloud GPU serving 环境。

论文的两个基本观察是：cache hit/miss latency 可区分，且命中同一 cached prompt 的输出图像会保留相似 structure/layout。作者称前者为 Attack Primitive 1，后者为 Attack Primitive 2。基于它们，论文贡献包括：首次系统攻击 text-to-image diffusion approximate cache；展示 remote covert channel；设计 CacheExposer 窃取 cached prompts；设计 CachePoison 在无需改模型或训练数据的情况下污染用户输出。

## 2. Background

### 2.1 Text-to-Image Diffusion Models

text-to-image diffusion model 在 inference 时从 Gaussian noise 开始，通过多步 denoising 逐步预测并移除噪声，最终生成高质量图像。prompt 在每个 step 中指导 noise prediction。Figure 1a 展示了直接从 Gaussian noise 生成图像的流程（来源：Figure 1）。

### 2.2 Approximate Cache Serving System

approximate caching 的核心假设是相似 prompts 会生成相似 outputs，因此可把先前 prompt 的 intermediate state 作为新 prompt 的起点，跳过已经完成的 denoising steps。系统通常先用 CLIP 把 prompt 转为 embedding，再计算新 prompt 与 cached prompts 的 cosine similarity；若超过阈值则视为 cache hit。论文引用 prior work 中 similarity over 0.65 可视为 hit，并说明可按每 10% denoising steps 缓存直到 50% 以支持不同相似度下的复用（来源：正文，Section 2.2；Figure 1）。

NIRVANA 在 miss 时插入 prompt 与 intermediate states，并用 Least Computationally Beneficial and Frequently Used (LCBFU) eviction policy 移除计算收益低且不常被复用的 cache items；另一些系统使用 FIFO。

## 3. Vulnerabilities of Diffusion Models

### 3.1 Attacks on Diffusion Models

已有 diffusion-model 攻击主要集中在模型本身：把生成图像作为 steganography channel、从公开生成图像反推 prompt、或通过训练数据污染/模型操纵注入攻击者内容。这些攻击通常要求控制模型、训练数据，或获得用户公开的 output image。

### 3.2 New Vulnerabilities from Caching

作者指出 approximate cache 是 serving system 的新增组件，会存储和复用 prior prompts/intermediate states，因此扩大攻击面。本文关注的不是模型参数或训练数据，而是 cache reuse 机制本身。

#### 3.2.1 Timing of Approximate Cache

作者在 Runpod cloud 上部署复现的 NIRVANA，客户端与服务器距离超过 600 km，以模拟真实网络波动。实验使用 FLUX 与 SD3，GPU 为 A100/H100，显存均为 80 GB；两种 diffusion models 都使用 30 denoising steps。每个模型/GPU 组合随机选择 100 prompts，并测试不同 skipped steps 下的 latency（来源：正文，Section 3.2.1；Figure 2）。

结果显示，即使跳过 10% steps，latency reduction 也足够明显；不同 skipped-step levels 的 latency 也可区分。由于 skipped steps 与 prompt similarity 相关，攻击者可通过 latency 判断 hit/miss，并进一步推断与 cached prompt 的相似度（来源：Figure 2）。

#### 3.2.2 Similarity of Image Generations

由于 diffusion model 早期 denoising steps 决定 layout，复用同一 cached state 会降低输出多样性并保留 structure。作者用 SSIM 衡量 100 张图像之间的结构相似度，比较命中同一 cached prompt 与命中不同 cached prompts 的情况。结果显示，同一 cached prompt 产生的图像 SSIM 更高，FLUX 上差异更明显，因为 FLUX 更早建立清晰 layout（来源：Figure 3）。

## 4. Remote Covert Channel

本节展示 sender 与 receiver 如何仅通过同一个 remote diffusion service 的 approximate cache 异步传输 secret message。sender 用特殊 prompt 把信息写入 cache，receiver 后续 probing cache 读取；cache hit 表示 1，miss 表示 0。

### 4.1 Attack Model

攻击模型假设服务部署 approximate caching。sender 与 receiver 没有直接通信渠道，只能像普通用户一样向同一 diffusion image generation service 发送 prompts。二者不知道已有 cached prompts。

### 4.2 Covert Channel Design

设计难点是 receiver 需要判断自己的 probing prompt 是否命中了 sender 留下的 cached prompt，而不是其他用户缓存。作者使用 uncommon special keywords 区分 sender prompts，并加入 marker 来进一步确认命中来源。receiver 先用 latency classifier 判断是否 cache hit，再用 content detector 检测输出图像中是否出现 marker（来源：Figure 4）。

Unique prompt generator 使用 LLM 生成古老、不常用的 special words，并为 sender/receiver 构造对应 prompts。Latency classifier 基于 hit/miss 平均 latency 分类。Content detector 检测预定义 marker；若 marker 出现，则说明 receiver 命中了 sender prompt。

### 4.3 Setup

平台使用 Section 3.2.1 的 cloud approximate cache system。主模型是 FLUX，扩展模型是 SD3；主数据集是 DiffusionDB，辅助数据集是 Lexica。DiffusionDB 配置 100 GB cache，Lexica 配置 1 GB cache，并默认使用 NIRVANA 的 cache replacement policy。作者用 Llama-3 70B 构造 10 个 special keywords 及 prompts；FLUX 使用 “dog” 作为 marker，SD3 使用 “McDonald’s”。DINOv2 用于检测 marker（来源：正文，Section 4.3；Figure 5）。

### 4.4 Results

#### 4.4.1 Overall covert channel accuracy

在 FLUX 与 SD3 上各评估 100 次。Latency + Content classifier 的 overall accuracy 分别为 FLUX 97.8% (σ=2.5%)、SD3 95.8% (σ=3.6%)；仅用 latency 的 baseline 分别为 FLUX 94.6% (σ=13.0%)、SD3 90.8% (σ=16.1%)（来源：Table 1）。作者还报告 sender prompts 在实验中有 100% cache insertion success rate，因为这些 prompts 与 DiffusionDB-2M/Lexica 中正常 prompts 不相似（来源：正文，Section 4.4.1）。

Figure 6 显示不同 keyword 的 latency-only 准确率差异较大，例如 Apricity 等 keyword 容易与正常 prompt 相似而产生 false positives；加入 content classifier 后准确率更稳定（来源：Figure 6）。

#### 4.4.2 Lifetime of Sender’s Cache

作者用 DiffusionDB-Large 的 14M prompts 按 timestamp replay，评估 sender cache entry 被 eviction 前的 lifetime。缓存越大，sender prompts 存活越久；在 FIFO、LRU、LCBFU 中，LCBFU 保留时间最长，因为它更细粒度管理 cache items，LRU 最早驱逐这些几乎不被正常用户命中的特殊 keywords。整体上，sender prompts 可在 cache 中保持很长时间，最长达到约 44 hours，使 covert channel 更隐蔽（来源：Figure 7；正文，Section 4.4.2）。

#### 4.4.3 Time and Resource Consumptions

每张图编码 1 bit，发送和接收 1 bit 都需要 1 prompt；由于 1024×1024 输出和 8× downsample ratio，每张图对应 16,384 tokens。H100 上 FLUX 发送/接收 1 bit 分别需要 9.8 s/8.2 s，SD3 分别需要 5.3 s/4.3 s。发送比接收慢，因为发送通常是 cache miss，而接收受益于 cache hit（来源：Table 2）。

### 4.5 Discussions

作者强调该 covert channel 不需要修改或训练 diffusion model，也不只依赖 timing channel；content classifier 能在网络不稳定或响应延迟时继续通过 marker 检测发挥作用。缺点是 bandwidth 低、资源消耗较高，但异步特性让信息可在 cache 中保留数天，提高隐蔽性。

## 5. CacheExposer: Prompt Stealing Attack

CacheExposer 的目标是在无法看到用户 output image、也不知道用户 prompt 的情况下，通过 approximate cache 窃取 cached prompts。动机是高质量 prompt 通常需要工程化设计，具有商业价值。

### 5.1 Attack Model

攻击者只有普通用户权限，只能向 generation service 发送 prompts 并得到图像；不知道其他用户 prompts、generated images 或 cache size。攻击者要识别哪些 probing prompts 命中同一 cached prompt，并恢复对应 prompt。

### 5.2 Attack Design

Figure 8 展示攻击流程：victim prompt 被服务缓存；攻击者发送 probing prompts；再分析 probing outputs 恢复 victim prompt。Figure 9 展示 CacheExposer 组件：Prompt Constructor、Classifier、Embedding Predictor、Prompt Recoverer（来源：Figure 8；Figure 9）。

#### 5.2.1 Challenges

单个 probing prompt 只说明与 cached prompt similarity 达到约 0.65，信息不足以恢复原 prompt。多个 probing prompts 有帮助，但需要解决两点：一是 approximate cache 的 similarity-based retrieval 让攻击者难以判断哪些 hits 对应同一 cached prompt；二是 embedding space 不能直接还原为自然语言 prompt。

#### 5.2.2 Solution

Prompt Constructor 从 modifier pool 中随机采样不同数量的 modifiers 生成 probing prompts，并用过滤器避免新 prompts 与已有 hit prompts 过于相似；实验中保持 semantic similarity below 0.6，以增加 hit prompts 多样性并防止 embedding predictor overfitting（来源：正文，Section 5.2.2）。

Classifier 包含 timing classifier 和 structural classifier。Timing classifier 用 H100 上的 hit latency threshold 判断 hit：FLUX 为 9.5 s，SD3 为 5.06 s。Structural classifier 使用 3-layer MLP，输入为两个 prompts 的 CLIP similarity 与对应图像 SSIM，输出为两者是否命中同一 cached prompt（来源：正文，Section 5.2.2）。

Embedding Predictor 用 SGD 优化随机 embedding，使其与同一 group 中 probing prompts 的 similarity vector 接近由 skipped steps 推断的 cached-prompt similarity vector，loss 为 MSE。Prompt Recoverer 则把 CLIP embedding 映射到 GPT-2 space，再用 124M-parameter GPT-2 逐词生成 recovered prompt；训练时不 freeze GPT-2，以贴近正常用户 prompt style（来源：正文，Section 5.2.2）。

### 5.3 Attack Setup

实验沿用 FLUX/SD3 与 DiffusionDB/Lexica。DiffusionDB cache 含 100k entries，Lexica cache 含 10k entries。训练时随机选 DiffusionDB 的 20% prompts 训练 classifier 与 prompt recoverer，并在其余 80% 及 unseen Lexica 上评估。Classifier 训练使用 200 个 unique cached prompts 及能 hit 它们的 prompt-image pairs。Prompt recoverer 输入 CLIP embedding、目标为原始文本（来源：正文，Section 5.3）。

Probing 分两阶段：第一阶段随机构造 prompts 并用 latency classifier 收集 hits；hits 超过 35 后进入第二阶段，采样与 hit prompts similarity 位于 0.5-0.6 的 embeddings，以提高命中率并保持多样性。Baseline 是 Naive Probing，只用 prompt constructor 与简单 timing classifier 判断 hit/miss。评估指标包括 prompt semantic similarity (CLIP cosine)、BLEU-1、NERR、BERTScore F1，以及 image similarity 的 CLIP、PSNR、SSIM（来源：正文，Section 5.3）。

### 5.4 Results

Figure 10 展示两个恢复例子，DiffusionDB 与 Lexica 中 stolen prompts 与 original prompts 在语义上接近，生成图像也接近；示例 semantic similarity 分别为 0.845 和 0.817（来源：Figure 10）。

#### 5.4.1 Overall Success Rate

每个配置运行 100 rounds，并尝试每轮至少恢复一个 prompt。CacheExposer 恢复 prompt 的 CLIP semantic similarity 平均为 0.75-0.81，显著高于 Naive Probing 的约 0.67；作者认为根据 prior work 该相似度可视为成功恢复（来源：Figure 11）。

Word-level 指标上，CacheExposer 在所有配置中都高于 Naive Probing。例如 DiffusionDB+FLUX 的 BLEU/NERR/BERTScore 为 0.22/0.17/0.85，而 Naive Probing 为 0.12/0.01/0.83；DiffusionDB+SD3 为 0.25/0.18/0.86，而 baseline 为 0.12/0.06/0.80（来源：Table 3）。Image similarity 上，CacheExposer 也全面优于 baseline；例如 Lexica+FLUX 达到 CLIP 0.95、PSNR 25.62、SSIM 0.85，DiffusionDB+FLUX 达到 CLIP 0.90、PSNR 24.95、SSIM 0.82（来源：Table 4）。

#### 5.4.2 Number of Probing Prompts

恢复一个 prompt 需要大量 probing prompts。Figure 12a 显示每次 recovery 的 probing prompts 中位数为 4,385；原因主要是第一阶段寻找初始 hits 成本高。随着同一轮恢复 prompt 数量增加，成本可摊销；当一轮恢复 11 个 prompts 时，每个 recovery 可低至 874 probing prompts（来源：Figure 12）。

#### 5.4.3 Ablation Study on Classifier

作者比较 Greedy、CacheExposer 与 Ideal classifier。Greedy 使用所有 hit prompts，不按 structural similarity 分组；Ideal 假设 100% 正确分类。CacheExposer 平均仅比 Ideal 低 3.01%，而 Greedy 平均 similarity 只有 0.69，说明 structural classifier 对恢复质量关键（来源：Figure 13）。

false positives 会明显损害恢复。实验中 SD3 与 FLUX 平均 false positives 分别为 0.36 和 1.63；随机插入 false positives 的敏感性实验显示，哪怕 1 个 false positive 也会显著降低 similarity（来源：Figure 14）。

#### 5.4.4 Ablation Study on Prompt Recoverer

Prompt Recoverer 从 embedding 转回文本 prompt 时平均只造成 4.4% similarity loss，说明 embedding-to-text 转换基本保留语义（来源：Figure 15）。与 Llama-3 70B 生成恢复 prompt 的方法相比，CacheExposer 的 Embedding Predictor + Prompt Recoverer similarity 高 10.4%，且模型更轻量，可在本地 gaming GPU 级设备上运行（来源：Figure 16）。

#### 5.4.5 Sensitivity Study on Hit Count

在 FLUX+DiffusionDB 的 100 个 ideal-classifier 实验中，hit count 越高恢复 semantic similarity 越好。要达到 over 0.8 similarity 通常需要超过 17 hits；超过 26 hits 后 similarity plateau，表明攻击者可在同一 cached prompt 收集 26 个 hits 后停止 probing（来源：Figure 17）。

### 5.5 Discussions

CacheExposer 与先前 prompt stealing attacks 的关键差异是：它不要求用户公开 output image，而是直接利用 serving cache side channel。它也可在没有 timing channel 时工作，因为 structural classifier 可仅基于输出图像聚类命中同一 cache 的 prompts，但计算更贵；timing classifier 的作用是显著缩小搜索空间。

## 6. CachePoison: Image Poisoning Attack

CachePoison 利用 approximate cache 的复用特性，把攻击者控制的 logo 信息写入 cached states，使后续相似用户 prompt 命中 poisoned cache 时生成带 logo 的图像，即使用户 prompt 没有提到 logo。

### 6.1 Attack Model

攻击者仍只有普通 prompt interface 权限，不知道已有 cache。攻击目标是先窃取或近似已有 cached prompts，再把 logo 信息嵌入这些 prompts 并写入 cache。论文用 logos 展示攻击能力，场景包括广告或攻击者内容植入（来源：Figure 18）。

### 6.2 Attack Design

攻击者先用 CacheExposer 窃取 cached prompts，再把 logo 注入这些 stolen prompts，生成 poisoned prompts 并发送到 approximate cache。victim 后续命中 poisoned prompts 时，输出图像会显示同一 logo。Figure 18 给出整体流程，Figure 19 给出 CachePoison 设计（来源：Figure 18；Figure 19）。

#### 6.2.1 Challenge

直接把 logo text append 到任意 prompt 中，往往会让 prompt 与原始用户 prompts 的 similarity 降低，导致后续用户不容易 hit poisoned cache。因此攻击需要在“包含 logo 信息”和“保持与 stolen prompt 相似”之间平衡。

#### 6.2.2 Solution

CachePoison 先把 stolen prompts 转为 embeddings，再用 logo injector 将 logo description 注入 embedding，最后用类似 CacheExposer Prompt Recoverer 的模型把 poisoned embedding 转回文本 prompt。Logo injector 包含 logo insertion model 与 embedding prediction model：前者把 prompt embedding 与 logo 结合，后者进一步优化注入后 embedding，使其同时接近原 prompt 与 logo。优化目标为 `(1 - SE')^2 + (1 - Slogo)^2`，使用 SGD 直到 loss below `10^-4`（来源：正文，Section 6.2.2；Figure 19）。

### 6.3 Attack Setup

平台与前文相同。主模型/数据集为 FLUX/DiffusionDB，扩展为 SD3/Lexica。评估时对 DiffusionDB-Large 发送 1M prompts，Lexica 则随机使用全量 prompts。Logo 包括 4 个 well-known logos：Nike、McDonald’s、Apple、Chanel，以及 2 个 customized logos：Triangle、Blue Moon。每个 logo 使用 50 个由 CacheExposer 窃取的 target prompts，因此每个 logo 有 50 poisoned prompts（来源：正文，Section 6.3；Figure 20）。

Logo injector 是 2-layer MLP 加 attention layer。训练集来自 DiffusionDB-2M 的 10%，作者随机把 logo descriptions 插入这些 prompts，训练目标是最大化 predicted embedding 与 logo-inserted prompts embedding 的 cosine similarity。Baseline 是 direct injection，即随机把 logo text 注入 stolen prompts 后插入 cache。评估指标包括 hit number 与 render rate；logo 检测使用 DINOv2（来源：正文，Section 6.3）。

### 6.4 Results

Figure 20 展示 FLUX 生成示例：未 poisoned 时图像不含 logo，命中 poisoned prompt 后生成图像嵌入对应 logo（来源：Figure 20）。

#### 6.4.1 Poison Success Rate

CachePoison 在所有场景都比 Direct Inject 产生更多 hits 和 logo renders。具体而言，在 FLUX+DiffusionDB 上，Direct Inject 为 2,624 hits/1,580 renders，CachePoison 为 3,646 hits/2,104 renders；FLUX+Lexica 为 1,059/744 对 1,226/863；SD3+DiffusionDB 为 3,408/883 对 4,931/1,360；SD3+Lexica 为 632/139 对 838/180（来源：Table 5）。

Figure 21 按 logo 分解 hits，6 个 logos 都贡献了 hits，说明攻击对不同 logo 具有一定泛化性（来源：Figure 21）。Figure 22 显示 FLUX render success rate 高于 SD3，因为 FLUX 的 text-image alignment 更强；SD3 即使 prompt 显式包含 logo，也常无法清晰生成 logo。Figure 23 对比直接在 prompt 中嵌入 logo 时 FLUX 与 SD3 的生成差异，支持这一解释（来源：Figure 22；Figure 23）。logo 复杂度也影响成功率，例如 SD3 上 Triangle 线条复杂，成功率较低；Blue Moon 结构简单，成功率较高（来源：Figure 22）。

#### 6.4.2 Sensitivity Study

作者评估 cache size 与 replacement policy 对 CachePoison 的影响。较小 cache size 下 hit count 更高，因为原本 cached prompt 更早被 poisoned prompt 替换。相同 cache size 下，FIFO 与 LRU 的 hit count 高于 LCBFU，因为 LCBFU 中过去频繁命中的 cache entries 更难被驱逐，攻击者 poisoned prompts 更难替换目标 cache（来源：Figure 24）。

### 6.5 Discussion

CachePoison 不需要污染 training dataset，也不需要修改模型，而是通过 prompts 污染 serving cache，因此攻击假设更贴近真实服务部署。它还可与其他 poisoning attacks 结合以提高 attacker content 的 render success rate。即使没有 timing channel，攻击者也可通过比较 poisoned prompt 的输出与单独运行同模型系统的输出，判断是否从 scratch 生成或命中 cache。

## 7. Potential Defense Mechanisms

作者提出三类防御。

Random cache selection：当前 approximate cache 通常选择与 incoming prompt similarity 最高的 cache entry。若从多个潜在 cache entries 中随机选择，可降低 receiver 命中特定 sender prompt 的概率，从而削弱 covert channel；也会增加 CacheExposer 收集同一 target hits 的成本，并降低 CachePoison 的传播范围。

Content filter：服务方可像 NSFW filter 一样加入针对攻击内容的 filter。例如防御本文 logo poisoning 时，可检测 prompt 与 generated image 中的 logo-like objects 或 logo descriptions，避免带 logo 的 prompts/images 被缓存或返回。

Malicious behavior detector：CacheExposer 需要大量 probing prompts，Figure 12 显示恢复一个 prompt 的 probing prompts 中位数为 4,385（来源：Figure 12）。服务方可监控用户行为，识别 flooding/probing 模式，并对可疑账户限速或禁用生成。

## 8. Conclusions

论文结论是：approximate caching 确实能提升 diffusion model serving 性能，但引入了显著安全风险。作者展示了三种攻击：通过 cache 异步传输信息的 covert channel、恢复 cached prompts 的 CacheExposer、以及把攻击者 logo 注入用户生成图像的 CachePoison。这些结果表明，在 approximate caching 被广泛部署前，需要把跨用户隔离、cache selection、行为检测和内容过滤纳入系统设计。

## Ethical Considerations

作者说明研究目的是在 approximate caching 被生产系统采用前提前识别风险。潜在受影响方包括 image generation service providers、普通用户，以及设计高质量 prompts 的 prompt providers。影响包括：服务被用作 secret channel；高价值 prompts 被窃取；用户收到带有意外 pattern/logo 的图像。作者只在测试系统中实验，没有攻击真实产品或影响真实用户，并已告知 NIRVANA 相关作者/开发者风险与缓解方法。

## Open Science

作者表示遵循 open science，公开了 NIRVANA approximate cache 复现代码以及三种攻击代码，并提供复现实验关键结果所需脚本。代码链接在论文中给出为 Zenodo DOI（来源：正文，Open Science）。