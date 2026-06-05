## 总体概括

这篇文章的大致领域是 cryptocurrency market security / blockchain measurement，聚焦 meme coin 生态中的市场操纵行为。它要解决的问题是：meme coins 主要依赖 community sentiment 和 perceived interest 维持价值，因此是否被创建者、早期投资者或操纵者通过人工增长策略制造虚假热度，并进一步用于 pump and dump、rug pull 等获利退出。

作者构建并公开了一个跨链 meme coin 数据集，覆盖 Ethereum、BNB Smart Chain (BSC)、Solana 和 Base，共 34,988 个 meme coins，是论文声称的最大 curated meme coin dataset（来源：Table 1）。研究方法包括：先从 CoinMarketCap、CoinGecko、GeckoTerminal 收集已知 meme coins，再从 DexScreener 和 CoinSniper 抓取新 token，并用 name-based classification 与 pump.fun-based classification 扩展样本；随后分析 tokenomics、三个月价格变化、wash trading、作者新定义的 Liquidity Pool-Based Price Inflation (LPI)，以及后续 profit extraction manipulations。

核心发现是：在三个月内涨幅超过 100% 的 707 个 high-performing tokens 中，586 个，即 82.89%，表现出至少一种可疑活动，包括 ownership concentration、wash trading 或 LPI（来源：正文，Section 5.4）。作者检测到 287 个 tokens 涉及 wash trading（来源：Table 4），40 个 tokens 涉及 LPI（来源：正文，Section 5.3.1），并发现 profit extraction 往往发生在人工增长之后：pump and dump 与 rug pull 涉及的 tokens 中有 62.9% 曾经历 artificial growth；delisted tokens 中该比例达到 86.67%（来源：正文，Section 6.2；Table 5）。经济损害方面，pump and dump 造成 $3.27M realized losses，rug pulls 造成 $6.04M losses，总计超过 $9.3M，影响超过 17,000 个 victim addresses（来源：Table 6；正文，Section 6.4）。

## 1. Introduction

论文指出，meme coins 从 Dogecoin 起步，已发展为 2024 年超过 $117B 的市场现象，并出现 Pepe 约 400,000%、Shiba Inu 约 80,000,000% 这类极端回报叙事（来源：正文，Section 1）。与 utility-focused crypto assets 不同，meme coins 的价值主要来自社区热度和网络文化，因此更容易被操纵者利用虚假交易量、价格拉升和集中持仓制造“市场兴趣”。

作者的研究问题是：token creators 和 early investors 是否使用 artificial growth strategies 来制造虚假活跃度，并利用这些策略为后续 pump and dump 或 rug pull 铺路。论文贡献包括四点：发布 34,988 个 meme coins 的跨链数据集；进行 Ethereum、BSC、Solana、Base 的 cross-chain characterization；识别 wash trading 与新型 LPI 操纵；量化 profit extraction 的经济影响，即超过 $9.3M realized losses 和超过 17,000 个受害地址（来源：正文，Section 1）。

## 2. Related Work

本节将研究置于 meme culture、meme coin valuation 和 blockchain market manipulation 的交叉处。已有工作表明，meme coins 与传统 crypto assets 不同，价格更依赖社交媒体、视觉/文化符号和社区叙事；同时，cryptocurrency market 中已知存在 wash trading、pump and dump、rug pull 等操纵形式。

论文强调自己的差异：第一，专门研究 SEC 定义下的 meme coins；第二，不只检测单一操纵类型，而是分析 wash trading、LPI、pump and dump、rug pull 如何顺序组合；第三，覆盖四条主流链，而既有工作通常至多分析一到两条链（来源：正文，Section 2）。

## 3. Methodology

本节描述数据构建流程：先识别已被主流平台标注为 meme coins 的 token，再从 DEX aggregators 收集新 token，最后用分类和过滤方法构建高精度数据集。

### 3.1 Data Collection

作者采用 blockchain-agnostic strategy，从 mainstream crypto tracking platforms 和 DEX aggregators 采集数据，以捕捉跨链迁移和不同链上的 meme coin 生成模式。

#### 3.1.1 Known Meme Coins

已知 meme coins 来自 CoinMarketCap、CoinGecko 和 GeckoTerminal。CoinMarketCap 收集 2,930 个，CoinGecko 收集 2,107 个，GeckoTerminal 通过 animal、dog、cat、inu、pump.fun 等 meme categories 收集 4,735 个；去重后得到 8,852 个 distinct meme coins（来源：Table 1）。

#### 3.1.2 Searching other Meme Coins

作者进一步从 DexScreener 和 CoinSniper 抓取新 token。DexScreener 提供 30,771 个，CoinSniper 提供 44,611 个，去重后得到 65,021 个 unique tokens（来源：Table 1）。

为了从这些 token 中识别 meme coins，作者使用两类方法。Name-Based Classification 先对已知 meme coin 名称做 TF-IDF，使用 elbow method 确定 150 个候选关键词，再人工移除 SOL、ETH 等通用 crypto terms，得到 126 个 meme-specific keywords；该方法识别 26,557 个 meme coins（来源：Figure 7；Table 1）。Pump.fun-Based Classification 则把地址带 `.pump` 后缀的 pump.fun tokens 纳入，人工检查 100 个随机样本后确认其名称均符合 meme/pop culture/viral trends 特征；该方法识别 4,140 个 meme coins（来源：正文，Section 3.1.2；Table 1）。

#### 3.1.3 Dataset Refinement

作者用三阶段过滤降低 false positives：移除 CoinMarketCap 标注的 stablecoins 4 个；对价格高于 $0.80 或 market cap 超过 10^7 的 token 用 CoinGecko category 检查并移除 46 个 non-meme tokens；再用字符串规则移除名称含 usd、wrapped、staked 的 182 个 token。最终数据集为 34,988 个 meme coins（来源：Table 1；Figure 8）。

### 3.2 Dataset Overview

数据在 2024 年 10 月中旬采集。每个 token 记录 name、symbol、contract address 和 blockchain；contract address 与 blockchain 共同作为唯一标识（来源：正文，Section 3.2）。

#### 3.2.1 Blockchain Distribution

34,988 个 meme coins 中，BSC 最多，为 16,405 个，占 46.88%；Solana 为 11,829 个，占 33.80%；Ethereum 为 3,814 个，占 10.90%；Base 为 828 个，占 2.36%。这四条链合计 32,876 个，占总数据集 93.96%，因此后续分析聚焦这些平台（来源：正文，Section 3.2.1）。

#### 3.2.2 Addresses Validation

作者验证并剔除 invalid addresses 和 undeployed tokens。EVM 链上要求地址为 42 字符、以 `0x` 开头且为 hex；随后通过 Etherscan、BscScan、BaseScan 检查 creation transactions。Solana 使用 RPC API 验证 mint addresses。最终移除 1,065 个地址，保留 31,811 个 tokens：BSC 15,455，Solana 11,809，Ethereum 3,720，Base 827（来源：Table 2）。

#### 3.2.3 Temporal Evolution of Meme Coin Creation

Figure 1 展示 2017-2024 年 meme coin 创建时间分布。2017-2020 年每月新增少于 10 个；2020 年末 bull run 与 SHIBA INU、BSC 低手续费推动 BSC 增长；2023 年 Pepe Coin 和 BONK 改变平台格局；2024 年夏季，尤其 6-7 月，pump.fun 推动 Solana 上 meme coin 创建达到高峰（来源：Figure 1；正文，Section 3.2.3）。

## 4. Tokenomics and Price Growth

本节分析 meme coins 的价格、market capitalization 和三个月价格表现，说明高收益表面下存在大量异常和操纵可能。

### 4.1 Tokenomic Anatomy Across Blockchains

作者从 31,811 个 validated tokens 中成功获取 20,692 个的经济信息；移除 4 个价格为 0 的 BSC token 后，最终 tokenomics 样本为 20,688 个：Solana 10,468，BSC 7,493，Ethereum 2,107，Base 620（来源：正文，Section 4.1）。作者按创建时间分为 pre-2024 与 2024 年各季度，并用 Kruskal-Wallis H test 和 Dunn post-hoc analysis 检验差异，显著性阈值为 p < 0.01（来源：正文，Section 4.1）。

#### 4.1.1 Price Structures

meme coin 价格整体极低，中位数为 $4 × 10^-6，约 85% 的 token 价格低于 $0.00001，形成“少量资金可买入大量 token”的心理可得性叙事（来源：正文，Section 4.1.1）。作者还发现 14 个价格超过 $100 的 meme coins，部分依赖 token burning 或 single-token supply 制造稀缺性，且一些被 Token Sniffer 等平台标记为 scam（来源：正文，Section 4.1.1）。

跨时间看，Ethereum 和 BSC 的新 token 价格呈顺序上升，Base 波动大但无显著时间模式，Solana 在不同创建期价格较稳定，中位数约 8 × 10^-6（来源：Figure 2）。

#### 4.1.2 Market Capitalization

meme coins 的 median market cap 仅 $4,100，说明该生态高度投机且低市值。少数知名 token 如 Dogecoin、Shiba Inu、Pepe 具备高市值，但作者也发现一些极端异常：47 个 meme coins 报告 market cap 超过 $1B，其中超过一半 liquidity 低于 $1,000，88.1% 的 liquidity 低于其 reported market cap 的 0.1%，说明 market cap 可被低流动性环境中的小额交易人为放大（来源：正文，Section 4.1.2）。

Figure 2 显示，Solana 和 Ethereum 在 2024Q4 tokens 上 market cap 显著上升，Ethereum 中位数达 $443K，Solana 达 $214K；BSC 2024Q4 中位数为 $12K；Base 仍呈高波动、无一致时间模式（来源：Figure 2）。

#### 4.1.3 Cross-Platform Economic Patterns

Ethereum 表现为新 token 价格更高且 market cap 较高；BSC 类似 Ethereum 但 market cap 整体更低；Solana 价格跨时间较稳定、market cap 适中；Base 像新兴生态，价格和市值波动大且缺乏显著时间规律（来源：正文，Section 4.1.3）。

### 4.2 Price Performance Evaluation

作者在 2025 年 1 月中旬重新采集价格，观察 2024 年 10 月中旬至 2025 年 1 月中旬的三个月价格变化（来源：正文，Section 4.2）。

#### 4.2.1 Data Availability and Retrieval

20,688 个 tokenomics 样本中，20,327 个成功获得更新价格，占 98.25%，包括 Solana 10,438、BSC 7,355、Ethereum 1,922、Base 612。缺失价格的 361 个 token 可能因为 liquidity pools 被移除或被 CoinGecko delist；Ethereum 缺失比例最高，为 8.78%（来源：正文，Section 4.2.1）。

#### 4.2.2 Price Change Distribution

Figure 3 展示三个月 price multiplier 的 Log-CDF。20,327 个 token 中，6,938 个下跌，占 34.13%；6,462 个价格完全不变，占 31.79%；6,927 个上涨，占 34.07%（来源：Figure 3；正文，Section 4.2.2）。

下跌 token 平均损失 38.42%，中位数损失 27.97%；946 个损失超过 80%，2,299 个损失超过 50%。价格不变 token 全部在观察期内交易量为 0，说明更可能是 inactive 而非市场均衡。上涨 token 中，707 个涨幅超过 100%，占上涨 token 的 10.21%；171 个涨幅超过 1,000%，占 2.47%（来源：正文，Section 4.2.2）。作者随后将 707 个 high-return tokens 作为操纵分析重点。

## 5. Artificial Growth Strategies

本节分析 high-performing tokens 中的人工增长策略。作者使用 2024 年 10 月中旬至 2025 年 1 月中旬的 daily OHLCV 数据，并结合 GoPlus、De.Fi、Soul Scanner、Dune Analytics 等来源检测异常与操纵（来源：正文，Section 5）。

### 5.1 Market Anomalies in High-Return Tokens

作者先对 707 个 high-performing tokens 进行风险信号分析。这些异常不被单独视为操纵的最终证据，而是作为后续 wash trading 和 LPI 分析的 warning signals（来源：正文，Section 5.1）。

#### 5.1.1 Ownership Concentration Anomalies

作者发现 385 个 token 存在高度 ownership concentration；top 10 holders 平均控制 77.85% 供应量，中位数为 87.01%。按 GoPlus 和 CertiK 使用的 30% 阈值，359 个 token，即 high-return tokens 的 50.78%，属于 problematic concentration（来源：Table 3；正文，Section 5.1.1）。

此外，133 个 token 使用 bundle buys，平均涉及 15.70% 供应量；其中 20 个超过 30% 阈值。8 个项目有超过 30% token 被 fresh addresses 持有，这些地址平均控制 40.25% 供应量；24 个 token 通过 airdrops 分配超过 30% 供应量，airdrop 平均占比 63.43%（来源：正文，Section 5.1.1；Table 3）。

#### 5.1.2 Honeypots

作者发现 28 个 meme coins 被 GoPlus Token Security 标记为 honeypots，即投资者可买入但无法正常卖出的恶意 token，占 high-performing tokens 的 3.96%，占异常 token 的 6.80%（来源：Table 3）。

#### 5.1.3 Anomaly Prevalence

707 个 high-performing tokens 中，412 个，即 58.27%，至少有一种 anomaly indicator。最常见的是 top holders 控制超过 30% 供应量，出现在 359 个 token 中，占异常 token 的 87.14%（来源：Table 3）。

### 5.2 Wash Trading Analysis and Detection

Wash trading 指同一实体或协调实体反复买卖 token，制造虚假交易量和需求。meme coins 依赖 perceived popularity，因此尤其容易被该策略影响（来源：正文，Section 5.2）。

#### 5.2.1 Initial Detection Methodology

初筛规则是：日交易量较前一日增加超过 500%，但价格绝对变化小于 5%。这种模式与自然市场行为相反，因为正常大额交易量通常会伴随价格显著变化。该初筛在 OHLCV 数据中发现 3,266 个 suspected wash trading instances，涉及 379 个 tokens（来源：正文，Section 5.2.1）。

#### 5.2.2 Advanced Detection Techniques

作者用 Dune Analytics 获取 transaction-level data，并用三种方法确认 wash trading。Zero-Risk Position 检测同一 maker 同日买卖几乎相同数量 token，允许 2% 差异，发现 989 个 manipulations、276 个 tokens、2,687 个 unique makers。Circular Volume 检测至少 99% 日交易量由同一组既买又卖的地址产生，发现 223 个 activities、131 个 tokens、1,148 个 makers。Coordinated Manipulator Network 检测同一 maker 出现在某 token 每个 wash trading day 中，发现 42 个 manipulations、17 个 tokens、178 个 makers（来源：Table 4）。

三种方法合并后，作者确认 1,043 个 wash trading events，涉及 287 个 tokens；其中 Solana 183 个，BSC 52 个，Ethereum 29 个，Base 23 个（来源：Table 4；正文，Section 5.2.2）。

#### 5.2.3 Wash Trading Characteristics

受影响 token 平均经历 3.63 次 wash trading，中位数 3 次，最多 23 次，说明多为反复操纵而非孤立事件。wash trading 期间交易量中位增长 1,772%，平均绝对交易量为 $10,385，中位数为 $859；Ethereum 中位交易量最高，为 $1,673，BSC 最低，为 $394（来源：正文，Section 5.2.3）。

时间模式上，首次 wash trading 的中位时间为 token 创建后 85 天；6.27% 在第一周内发生，24.27% 在第一个月内发生。Solana 被操纵更早，中位数为 61 天；其他链至少 101 天。wash trading 活动平均持续 86 天，说明操纵常是长期维护虚假活跃度的策略（来源：Figure 4；正文，Section 5.2.3）。参与者也很少，平均 3.92 个 actors，49.28% 的 operations 由单一 actor 完成（来源：正文，Section 5.2.3）。

### 5.3 Liquidity Pool-Based Price Inflation (LPI)

作者提出并定义 Liquidity Pool-Based Price Inflation (LPI)：操纵者利用 AMM liquidity pool 的 constant product formula `x × y = k`，在低流动性池中用极小买入改变 token 比例，从而造成不成比例的价格上升。这种价格拉升不一定伴随真实需求，因此可以制造快速增长假象（来源：正文，Section 5.3）。

#### 5.3.1 LPI Detection

检测分两阶段。第一阶段筛选 24 小时内价格上涨超过 100%，且交易量较前一天增长不超过 20% 或绝对交易量低于 $1,000 的事件，得到 871 个 events、149 个 tokens。第二阶段用 Dune Analytics 检查交易级数据，要求 buy volume 至少占当日总交易量 90%，且 unique trading entities 不超过 10。最终确认 72 个 price manipulations，影响 40 个 meme coins，其中 Solana 12、BSC 11、Ethereum 10、Base 7（来源：正文，Section 5.3.1）。

#### 5.3.2 LPI Analysis

LPI 的资本效率很高。Figure 5 显示，检测到的 LPI events 中位 buy volume 只有 $54，只有 31 个 events，即 43.06%，需要超过 $100 资本；Ethereum 中位数较高，为 $560，其他链中位数低于 $5。即便资本很小，50% 的 manipulations 造成超过 500% 的价格上涨，36.11% 超过 1,000%；Base 的 median price increase 最高，达到 4 × 10^8%，Solana 为 661%，BSC 为 504%，Ethereum 为 214%（来源：Figure 5；正文，Section 5.3.2）。

LPI 平均只涉及 1.96 个 participants，66.67% events 由单一 actor 完成。目标通常不是新 token，而是未获得显著关注但存在较久、仍有低流动性池的旧 token：只有 2 个 token 在创建后第一个月内被 LPI，只有 9 个在 90 天内被 LPI；中位操纵时间为创建后 209 天。Solana 更早，中位数为 115 天，其他链超过 163 天（来源：正文，Section 5.3.2）。

### 5.4 Legitimate vs. Manipulated Growth

综合 wash trading、LPI 和 strong anomaly indicators，707 个 high-performing tokens 中有 586 个，即 82.89%，至少显示一种 suspicious activity。具体包括 wash trading 287 个、LPI 40 个、strong anomaly indicators 412 个（来源：正文，Section 5.4）。

重叠关系表明，120 个 token 同时有 wash trading 和 strong anomaly indicators；其中 95 个 token 存在极端 ownership concentration，top 10 accounts 平均持有 72.94% 供应量。40 个 LPI token 中，32 个有 concentrated ownership；其中 27 个 top 10 holders 平均控制 80.62% 供应量。还有 12 个 token 同时涉及 wash trading 和 LPI（来源：正文，Section 5.4）。剩余 121 个 high-performing tokens 未显示操纵或可疑持仓信号，其中 Solana 80、BSC 22、Ethereum 12、Base 7（来源：正文，Section 5.4）。

## 6. Profit Extraction Manipulations

本节研究 artificial growth 是否为后续 profit extraction 铺路。作者将数据扩展到 2025 年 1 月中旬至 2025 年 3 月中旬，并使用 hourly OHLCV 数据检测 rug pulls 和 pump and dumps（来源：正文，Section 6）。

### 6.1 Strategic Exit via Rug Pulls

Rug pull 检测采用两个条件：单日价格跌幅超过 99%；后续交易量持续下降超过 99%，表示流动性被移除、投资者无法交易。作者在 high-performing tokens 中检测到 2 个 apparent rug pulls，分别在 Solana 和 Ethereum；两者此前都经历过其他市场操纵，一个涉及 wash trading，另一个涉及 LPI，说明操纵可能逐步升级为最终 exit scam（来源：正文，Section 6.1）。

### 6.2 Orchestrated Pump and Dump Operations

Pump and dump 检测包括三步：用 Relative Strength Index > 80 找 price peaks；在 24 小时内满足价格上涨超过 50%、交易量增长超过 500% 的 pump phase；随后检测价格下跌超过 30%、post-dump 平均交易量低于 pump 阶段 50% 的 dump phase。作者最初参考较低阈值，但因 meme coin 波动性导致 false positives 过多，改用更保守阈值（来源：正文，Section 6.2）。

该方法检测到 91 次 pump and dump operations，影响 60 个 tokens：Solana 54、BSC 3、Base 2、Ethereum 1。pump 阶段中位价格上涨 143.95%，58 次 operations，即 63.74%，上涨至少 100%；7 次，即 7.69%，上涨超过 1,000%。dump 阶段中位下跌 55.82%；54 次，即 59.34%，下跌至少 50%；16 次，即 17.58%，下跌超过 80%（来源：Figure 6；正文，Section 6.2）。

60 个受影响 token 中，37 个，即 61.67%，此前参与过 artificial growth strategies，其中 35 个有 wash trading，3 个有 LPI。若将 rug-pulled tokens 一并计算，profit extraction tokens 中 62.9% 曾经历 artificial growth（来源：正文，Section 6.2）。

### 6.3 Case Study: Delisted Tokens

作者分析 2024 年 10 月至 2025 年 3 月期间从 CoinMarketCap 和 CoinGecko delisted 的 124 个 meme coins。84 个，即 67.74%，显示 artificial growth，其中 70 个涉及 wash trading，27 个涉及 LPI。30 个，即 24.19%，在 listing 后显示 profit extraction，其中 23 个 pump and dump，7 个 rug pull（来源：Table 5）。

更关键的是，这 30 个 profit extraction tokens 中有 26 个，即 86.67%，此前使用过 artificial growth。23 个 pump and dump tokens 中，14 个有 wash trading，5 个有 LPI；7 个 rug-pulled tokens 全部有 prior manipulation，其中 5 个 wash trading，6 个 LPI，4 个两者皆有（来源：Table 5；正文，Section 6.3）。这支持作者的顺序性论点：先通过人工增长满足 listing/visibility，再利用平台可信度执行退出策略。

### 6.4 Economic Impact

作者量化 pump and dump 与 rug pull 的 PnL。Pump and dump 中，creators、early gainers 和 late gainers 合计获得 $7.78M profit，涉及 18,568 个获利地址，平均每地址 $470。相对地，5,783 个地址 realized losses 合计为 $3.27M，平均每地址损失 $617；其中 early losers 损失 $1.92M，late losers 损失 $1.35M（来源：Table 6）。

Rug pulls 中，作者将 rug pull 前买入且无法卖出的地址视为 victims，总损失 $6.04M，平均每次事件 $671,666；最严重一次超过 $2.89M，合计影响 11,368 个地址，平均每次事件 1,263 个地址，其中一次影响 4,380 个 wallets（来源：Table 6；正文，Section 6.4）。

总体上，论文记录的金融损失超过 $9.3M，影响超过 17,000 个 victim addresses。作者强调这是保守估计，因为 pump and dump 只计算 realized losses，未计入仍持有贬值 token 的 unrealized losses（来源：正文，Section 6.4）。

## 7. Discussion

作者认为，当前 crypto information platforms 对市场数据和风险提示的呈现存在明显不足。token concentration 等安全指标通常需要专业知识解释，且常被放在页面底部；更关键的是，平台仍依赖 volume、liquidity 等容易被 wash trading 和 LPI 操纵的指标（来源：正文，Section 7）。

对 countermeasures，作者指出 rug pull 和 pump and dump 执行很快，实时反应窗口有限；但由于 62.9% 的 profit extraction tokens、delisted tokens 中 86.67% 的 profit extraction tokens 曾经历 artificial growth，因此提前检测 wash trading 和 LPI 可形成 warning window。作者也强调其阈值保守，可能低估操纵规模；实际系统需要在 precision 和 recall 间权衡，并结合 investor education 降低用户成为 exit liquidity 的概率（来源：正文，Section 7）。

## 8. Conclusion and Future Work

论文总结称，这是首个覆盖 Ethereum、BSC、Solana、Base 四条主流链的 meme coin cross-chain manipulation analysis。研究发现 82.89% 的 high-performing meme coins 有 artificial growth 迹象，说明 meme coin 的剧烈涨幅往往更可能来自 coordinated manipulation，而非 organic market dynamics（来源：正文，Section 8）。

作者还发现 pump and dump、rug pull 多数发生在先前 artificial growth 之后；delisted tokens 中，67.74% 在 delisting 前显示 artificial growth，24.19% 在 listing 获得可见性后显示 profit extraction（来源：正文，Section 8；Table 5）。未来工作应开发实时检测 wash trading 和 LPI 的系统，跟踪其如何演化为 profit extraction，并进一步研究 off-chain promotional activities，如网站和社交媒体活动如何与 on-chain 操纵时机配合（来源：正文，Section 8）。

## Ethical Considerations

### Data Collection and Privacy

研究只使用公开数据，包括 blockchain explorers、CoinGecko、CoinMarketCap、DexScreener、Dune Analytics 等；不涉及 human subjects 或 personally identifiable information (PII)，也未尝试将链上地址与链下身份关联。作者称 scraping requests 至少间隔 5 秒，且没有进行任何交易、创建或推广论文中分析的 meme coins（来源：正文，Ethical Considerations）。

### Positive Impacts

论文认为主要受益者包括 investors/end-users、information aggregators、S&P community 和 regulators。对投资者，研究提供大规模实证警告和可集成的 lightweight detection methods；对 CoinMarketCap、CoinGecko、DexScreener、CoinSniper 等平台，研究提供 wash trading 和 LPI 风险检测启发；对监管者，研究为 MiCA 等反市场滥用框架提供 on-chain manipulation 机制证据（来源：正文，Ethical Considerations）。

### Negative Impacts

作者承认该研究有 dual-use 风险：详细描述 LPI 等操纵机制可能帮助不成熟攻击者学习，或帮助成熟操纵者规避检测启发式规则（来源：正文，Ethical Considerations）。

### Mitigation and Decision to Publish

作者的发布理由是，这些操纵已经广泛存在，且已造成超过 17,000 个地址的可量化损害；公开检测方法可以减少知识不对称，使平台、用户、监管者和研究者具备防御能力（来源：正文，Ethical Considerations）。

## Open Science

作者在 Zenodo 公开数据集、结果和检测实现，包括 34,988 个 confirmed meme coins、validated tokens、contract creation dates、三个月价格数据、high-performing/delisted/suspicious subsets、daily/hourly OHLCV 数据、Dune Analytics transaction-level data、SQL queries 和 Python notebooks（来源：正文，Open Science）。

## Appendix

Appendix 包含两个支持性图表。Figure 7 展示 meme coin name keywords 的 sorted TF-IDF scores，用于说明 name-based classification 中 150 个候选关键词的 elbow cutoff。Figure 8 展示 collected meme coins 的 market capitalization CDF，用于支持过滤阶段选择 10^7 market cap 阈值来人工检查高市值或高价格 false positives（来源：Figure 7；Figure 8）。