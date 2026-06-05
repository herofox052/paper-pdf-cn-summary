## 总体概括

这篇文章的大致领域是 cybercrime measurement / online illicit markets measurement，研究对象是 Telegram 上交易 stolen data 的 channels 和 groups。它要解决的问题是：传统 stolen data markets 多在 forums、dark web marketplaces 或专门 shops 中运行，但 Telegram 由于易用、可见、可快速重建社区，正在成为 stolen data 交易的新平台；现有研究尚不清楚这些社区在哪里出现、出售哪些数据、使用哪些语言、如何规避 moderation，以及哪些因素影响其存活和增长。

作者的核心方法是进行为期一年的大规模纵向数据收集：通过多语言 keyword search、CrimeBB 等 cybercriminal forums/markets、Telegram 内部 snowball sampling，人工筛选并加入符合条件的 stolen data channels；最终收集 1,521 个 channels、约 1,400 万 messages、360 万 shared files，并用本地运行的 Gemma 3 27B LLM 对 stolen data type 进行多标签分类（来源：正文，Section 3；Section 4；Section 5.1）。

重要发现包括：这些 stolen data channels 与通用 Telegram datasets 几乎不重叠，715 个可比较 stolen data channels 中只有 6 个出现在 208,652 个通用 Telegram channels 构成的数据集中，即仅 0.8% 可被通用采集覆盖（来源：正文，Section 4.3）。作者识别出六类 stolen data：credentials、infostealer logs、carding、databases、personal information、personal documents，其中 credentials、infostealer logs、carding 和 databases 占比较高（来源：Table 2）。语言上 English 仍最常见，但 Chinese、Spanish、Portuguese、Russian、Farsi 等非英语社区显著存在，English 从早期约 70% 后来趋于约 50%，有时周活动中低至约 30%（来源：Figure 1；正文，Section 9.2）。社区韧性方面，155 个 gateway channels 用来链接到 private 或新 channels；被 gateway 链接的 channels 存活更久、增长更快，而 Telegram 2024 年 9 月宣布与 law enforcement 合作及 2025 年 1 月后更强 moderation 对寿命和增长产生负面影响（来源：正文，Section 6.2；Section 8.1；Table A2）。

## 1. Introduction

文章指出 stolen data 是 spam campaigns、spear phishing、account hijacking、identity theft 和 impersonation 等攻击的基础资源。过去 stolen data markets 常依赖 anonymous networks、PGP、cryptocurrency、escrow 等机制，但这些机制也提高了进入门槛。Telegram 只需手机号即可使用，支持公开/私有 channels、大文件共享和快速迁移，因此成为 stolen data markets 的替代平台（来源：正文，Section 1）。

作者提出四个 RQ：如何识别 Telegram stolen data channels；这些 channels 出售哪些类型的数据及可能支持哪些攻击；这些 channels 使用哪些语言、数据来自哪些地区；哪些因素影响 channels 的 longevity 和 growth。文章贡献包括：构建大规模纵向数据集、分类 stolen data types、揭示非英语市场的重要性、分析 gateway channels 和 ban evasion 机制（来源：正文，Section 1）。

## 2. Background

### 2.1 Telegram

Telegram 自 2013 年推出，后来加入 channels、groups、bots、mini-apps、大文件分享等社交媒体特性。文章强调 Telegram 同时服务合法用户和有害社区：其隐私声誉、低进入门槛、对审查的规避能力，使其也吸引 extremist content、propaganda、phishing、credential compromise 等活动（来源：正文，Section 2.1）。

Telegram 社区主要有 groups 和 channels。文章统一称为 channels。Public channels 有 username，可搜索，有公开邀请链接；private channels 只能通过短期 invite links 加入，普通搜索不可见。新用户加入后能看到未删除的历史 messages 和 media，这使研究者可回溯收集历史内容（来源：正文，Section 2.1）。

### 2.2 Stolen data markets

作者回顾 stolen data markets 从 1980s 的机会主义交易发展到工业化规模，数据类型从 carding、credential compromise 扩展到 personal information、infostealer logs 等更复杂形态。既有市场包括 forums、shops、paste sites、clear web 和 Tor markets，但非英语和非俄语 stolen data markets 研究不足。本文相较 Roy et al. 的 DarkGram 研究更聚焦 stolen data，并通过人工 curated sample 提供更细粒度分类和多语言覆盖（来源：正文，Section 2.2）。

## 3. Data collection

### 3.1 Channel selection criteria

纳入标准是 channel 满足以下之一：包含 messages/files/media 中的 stolen data；advertise stolen data supply；主要功能是链接到此类 channels，即 gateways。排除标准包括：只讨论 stolen data 但不提供获取路径；主要提供 malware、infostealer software、parser、monetization tools 等相关工具；用于 coordination 或 attack planning；用于 reviews、vouches、scam reporting 等一般讨论与信任建设（来源：正文，Section 3.1）。

### 3.2 Sampling of Telegram channels

作者约每十天重复执行两阶段流程：先从多种来源发现 candidate channels，再对已收集 messages、descriptions、links、forwards 中出现的新 channels 做 snowball sampling。总共识别约 21k candidates，并人工检查约一半；最终加入超过 1,500 个符合标准的 channels（来源：正文，Section 3.2.2）。

#### 3.2.1 Data sources

数据源包括三类。第一是 12 种语言的 stolen data keywords，包括 English、Chinese、Russian、Spanish、Arabic、French、German、Japanese、Italian、Greek、Estonian、Dutch，用于 Telegram search 和 search bots。第二是 cybercriminal forums and markets，尤其是 CrimeBB；CrimeBB 包含来自 40 个 forums 的超过 129 million posts，时间跨度为 2002 年至今。第三是 news、reports、previous research、public lists、GitHub、Reddit 和 Telegram recommendations 等偶发来源（来源：正文，Section 3.2.1；Appendix A.1）。

#### 3.2.2 Snowball sampling

每轮 snowballing 会从 messages、channel descriptions、private invite links、channel/user mentions、forwarded message origins 中提取 candidates。由于候选过多，作者优先检查被引用次数最高的 top 20%，再检查 username 中包含 keywords 的 channels，最后随机检查剩余候选直到连续 10 个已收集或无关为止（来源：正文，Section 3.2.2）。

### 3.3 Collected data

作者收集 channels、messages、files、users 四类信息。Channels 包括 name、username、profile picture、description、participant count、pinned message 及其变化。Messages 包括 author identifier、timestamp、content、views、reactions、forward 信息、文件名。Files 包括 metadata、size、format、description，并下载 JPG、TXT、CSV、SQL，超过 100MB 的文件只记录 metadata；下载文件计算 SHA-512 hash 去重。Users 仅收集最小信息，用于推断 user numbers 和 membership networks（来源：正文，Section 3.3）。

### 3.4 Data collection implementation

实现上使用 Telegram official API 和 custom-built Telethon collector，数据存储在 secure server 上的 PostgreSQL 和 encrypted filesystem。collector 有 minimal mode 和 full mode：minimal mode 只收集未见过的新数据并循环运行，full mode 每月运行一次以更新 views、forwards、reactions、participant counts 等统计（来源：正文，Section 3.4）。

## 4. Dataset overview

### 4.1 Channels and messages

数据收集时间为 2024 年 8 月到 2025 年 8 月；messages 发布时间从 2016 年 1 月到 2025 年 8 月，但分析集中在 2021 年 7 月初到 2025 年 7 月底。最终数据集包含约 1,400 万 messages、1,521 个 channels，其中 1,073 个 public、448 个 private；其中 155 个是 gateway channels，1,366 个是 non-gateway channels。作者还记录约 252k distinct users 和超过 316k channel state snapshots（来源：正文，Section 4.1）。

语言检测使用 langdetect。至少 140k messages 中出现的主要语言包括 English、Chinese、Spanish、Portuguese、Russian、Farsi、Indonesian；Arabic、Urdu、Italian、German、Dutch、Hindi、Bengali 等也有出现但较少。32% messages 因过短、特殊字符、数字、emoji 或刻意拼写变体而无法识别语言。English 早期约 70%，后来约 50%，Chinese 和 Spanish 是后续最常见语言（来源：Figure 1；正文，Section 4.1）。

### 4.2 File formats

数据集包含 3.6M media files：1.97M images，占 55%；680k text files，占 20%；950k other formats，占 25%。Public channels 的 messages 中 22% 含文件，而 private channels 中 61% 含文件，说明 channel owners 更可能在私有空间分享 stolen data（来源：正文，Section 4.2）。

作者下载了 1.34M images 和 374k text files。Table 1 显示所有文件总大小约 790TB，其中实际下载约 5.3TB；TXT 文件总量 603K、总大小 58.5TB，下载 314K、4.3TB；images 总量 1.97M、230GB，下载 1.34M、116GB（来源：Table 1）。去重后，1.97M 下载 images 中只有 278k unique images；680k 下载 text files 中只有 185k unique files。RAR 和 ZIP 是常见 compressed files，文件名常指向 logs 或 databases（来源：正文，Section 4.2）。

### 4.3 Comparison with other Telegram datasets

作者将 715 个在 2024 年 8 月 18 日前已存在的 stolen data channels 与三个 general-purpose Telegram datasets 比较：Pushshift、TGDataset，以及作者新构建的 67,868 channels 更新数据集。三者合计 208,652 distinct Telegram channels，但只覆盖到 6 个 stolen data channels，即 0.8%。这说明 stolen data ecosystem 与 Telegram “top-of-the-ocean” 公共生态高度脱节，普通 snowball datasets 很难发现此类 channels（来源：正文，Section 4.3）。

## 5. Partitioning stolen data types

作者建立六个 stolen data labels：credentials、infostealer logs、carding、databases、personal information、personal documents，并保留 other。标签由三名研究者依据文献、论坛/市场分类、人工检查共同制定（来源：正文，Section 5；Table 2）。

### 5.1 LLM annotation

由于 14M messages 无法逐条人工标注，作者按 channel-week 采样：每个 channel 拆成一周周期，随机选一条 message，并合并后续 20 条或最多 1,000 characters，形成 weekly-channel-string。分类器使用本地运行的 Gemma 3 27B，GGUF Q4_0 quantization，context size 10k tokens；由于伦理原因不用 cloud LLM，避免上传敏感数据。两名 human coders 对 90 个 samples 独立标注，human-human Jaccard similarity 为 0.89，human+LLM 三方 agreement 为 0.77，作者认为在七标签多标签设置下较高（来源：正文，Section 5.1；Appendix A.2）。

### 5.2 Classification results

总共对 1,521 channels 跨 213 weeks 得到 56,417 labels，其中 51,545 属于六类 stolen data，4,872 为 other。六类中 credentials 为 11,478，占 22%；infostealer logs 为 10,912，占 21%；carding 为 9,988，占 19%；databases 为 9,513，占 18%；personal information 为 7,348，占 14%；personal documents 为 2,306，占 4%（来源：Table 2）。

时间趋势上，Telegram 政策变化后 channels 数量显著下降。数据类型分布总体稳定，但 infostealer logs 从 2021 年约 15% offerings 上升到 2022 年稳定约 30%，2025 年中又有上升趋势；credentials 同期下降；late 2024 后 carding 活动上升，databases 下降（来源：Figure 2；正文，Section 5.2）。

## 6. Categorizing individual channels

本节从单个 channel 角度分析 specialization：一个 typical channel 生命周期中出售 3 类 data；最高频 label 通常占 67%，第二占 20%，第三占 6%。作者定义 single-specialized、double-specialized、non-specialized 三类 channels（来源：正文，Section 6.1）。

### 6.1 Channel specializations

数据集中有 587 个 single-specialized channels、228 个 double-specialized channels、467 个 non-specialized channels。Credentials 和 logs 最常单独出现，分别有 151 和 177 个 specialized channels；credentials + infostealer logs 共同 specialization 有 43 个，可能共同服务 account takeover。Databases 和 personal information 经常共同出现，有 55 个 channels；personal information 也常与 carding 共同出现，有 29 个 channels，可能支持盗刷时的 victim impersonation（来源：Table 3）。

### 6.2 Gateway channels

Gateway channels 是不直接存放 stolen data、而提供 private 或新 channels 链接的入口，也被称为 links、portals、adapters、redirects、relay points。它们降低 bans 对社区连续性的影响：gateway 本身内容少、不易被封，可以在主 channel 被封后更新链接引导用户迁移（来源：正文，Section 6.2）。

作者人工识别 155 个 gateways，其中 26% private、74% public；这些 gateway links 超过 91% 指向 private channels。作者加入了 145 个通过 gateways 链接的 channels，称为 linked channels（来源：正文，Section 6.2）。

## 7. How is stolen data obtained and used

本节按 stolen data type 进一步分析语言、文件、国家来源和可能用途。为了更干净比较，作者只关注 single-specialized 和 double-specialized channels。Table 4 总结了不同 data types 的 top countries of origin（来源：正文，Section 7；Table 4）。

### 7.1 Credentials and infostealer logs

作者合并分析 credentials 和 infostealer logs，因为二者都服务 account takeover。样本中有 151 个 credentials-specialized channels、177 个 infostealer-log-specialized channels、43 个共同 specialized channels。此类 channels 主要使用 English，常自称 “Clouds”；253 个名称中含 cloud 的 channels 中，165 个 specialize 或 co-specialize in credentials/logs（来源：正文，Section 7.1）。

这些 “Cloud” channels 运营更专业，常按 daily/hourly 更新库存，并以 subscription 销售访问权：weekly access 约 $40-$70，monthly access 约 $120-$250，90 days 约 $250-$500，lifetime access 超过 $800；部分提供更贵的 “premium” 或 “live traffic” 选项。购买流程可通过 bots 自动化，包括 inventory、membership 和 payment 管理（来源：正文，Section 7.1）。

Credentials/logs channels 包含 1.7M messages 和 807k media files，其中 250k images、351k text files、206k other files。作者抽取 top 50 account domains，共约 22.8k mentions，其中 28 个 email providers 占 16k mentions，8 个 social accounts 占 2.3k，7 个 gaming 占 2.6k，3 个 financial services 占 1k。国家上 USA 最常见，其他 top countries 多为 European（来源：正文，Section 7.1；Table 4）。

### 7.2 Carding

作者识别 144 个 carding-specialized channels 和 63 个 co-specialized channels，共有 8.9M messages。只有 12% messages 含 media files，其中 88% 是 images。Carding channels 中 “free” samples 少，更多是 successful transactions 截图或 purchased goods 图片。语言上 English、Spanish、Chinese 频率接近，其次是 Portuguese（来源：正文，Section 7.2）。

作者抽取 6.5M advertised BINs，并用 public records 获取卡组织和国家信息。BINs 中 Visa 占 67%，MasterCard 占 28%，American Express 占 1.8%，Maestro 占 1.3%，Discover 占 1%；52% 为 credit cards，17% 为 debit cards，其余未指定。按 issuing bank country，Argentina 占 65.3%，USA 占 17.1%，Australia 占 5.1%，Nicaragua 占 1.3%，Canada 占 0.9%。这显示 Middle/South American carding data 在 Telegram carding markets 中异常集中，与 Spanish/Portuguese channels 的比例相符（来源：正文，Section 7.2；Table 4）。

除 BIN 外，作者还从 message text 中抽取国家名，Germany、USA、Canada 最多，其后有 Asia-Pacific cluster。Spanish-speaking channels 更倾向直接分享 BINs，而 Chinese-speaking channels 更常用文本描述 offerings，说明不同语言社区有不同分享格式（来源：正文，Section 7.2；Table 4）。

### 7.3 Datasets

作者识别 40 个 database-specialized channels 和 97 个 co-specialized channels，包含 1.1M messages，其中 87% 含 media files；media 中 32% photos、25% text files、43% other types，主要是 compressed archives。语言主要是 English，其次是 Spanish、Portuguese、Farsi（来源：正文，Section 7.3）。

Database filenames 常包含 breached entities 或 websites；作者出于隐私不命名具体组织，但手动确认 top entries 出现在已公开记录的 breaches 中。常见描述词包括 corporate、B2B、business、industry、bank、crypto，也有较多 gov 和 edu，healthcare/medical references 相对较低。国家来源上 USA 约 3k mentions，China 1.5k，India 900，Russia 860，France 820（来源：正文，Section 7.3；Table 4）。

### 7.4 Personal information and documents

作者联合分析 personal information 和 personal documents，因为二者都直接面向个人。样本包含 42 个 single-specialized 和 112 个 double-specialized channels，共 3.1M messages、615k images、132k text files、282k other files。Personal document channels 的 media 主要是 images，包括 selfies、ID cards、passports、driving licenses，用途可能是绕过 KYC checks（来源：正文，Section 7.4）。

Personal documents channels 语言几乎都是 English；personal information channels 则 Spanish 最多，其次 English、Portuguese、Farsi。文件名关键词显示 victims 可按 nationality/citizenship、gender、age、worker/employee/student、financial status、casino/forex/investors/crypto/gambling/gaming 等属性定位，说明 personal information 可用于 targeted phishing 或 spamming。国家来源上 USA 10.5k mentions，China 5.2k，France 2.8k，India 2.6k，Germany 1.9k（来源：正文，Section 7.4；Table 4）。

## 8. Factors contributing to longevity and growth

作者用 channel lifespan 和 membership size 近似衡量 harm potential，因为他们不分析 stolen files 内容，无法直接测量实际伤害。平均而言，channels active 35 weeks，平均 2.6k members；bottom 10% lifespan 不到一个月，top 10% 约 1.5 年；bottom 10% channels 至多 130 participants，top 10% 超过 5k members（来源：正文，Section 8）。

### 8.1 Quantitative analysis of channel lifespan and membership growth

作者分析 1,282 个 non-gateway stolen data channels，其中 276 个在观察期结束时仍 active，1,006 个 inactive/banned；1,059 个 channels 有 membership counts。仍 active 的 276 个 channels 中，210 个在最后一周达到最高 membership，说明仍在增长；39 个基本稳定；27 个平均损失超过 2,000 members，约为 peak membership 的三分之一。已 inactive 的 783 个有 membership 数据的 channels 中，592 个在最后观察周达到最高 membership，说明很多是在增长中突然被 ban（来源：正文，Section 8.1）。

#### 8.1.1 Channel lifespan

作者使用 Cox proportional hazards models，并把 channel inactive 时间视为 interval-censored。模型分为 full data 和 recent data 两种。主要结论是：Telegram policy change 是影响 channel durability 的最强因素之一；2024 年 9 月宣布更密切配合法律执行、2025 年 1 月后 moderation 报道出现后，channels 面临更高 ban risk。Gateway-linked channels 对 longevity 有显著正向作用。语言和 data type 对 longevity 有较小影响；public/private、shared files 数量和格式、messages 数量影响不明显；channel 增长/缩减速度与 inactive/banned 概率无明确关系（来源：正文，Section 8.1.1；Table A2）。

#### 8.1.2 Channel growth rate

作者用相邻周 membership count change 作为 growth rate，并估计三种模型：independent weekly changes、exchangeable correlation、AR(1) autocorrelation。唯一稳定影响 growth rate 的因素是是否 linked：linked channels 增长显著更快。Telegram policy implementation 在 2025 年 1 月后对 growth rate 造成显著 negative shock，但在加入 autocorrelation 后短期直接效应不再显著，说明新闻和政策执行可能触发生态中的离开连锁反应（来源：正文，Section 8.1.2；Table A2）。

#### 8.1.3 A closer look at gateways and linked channels

Linked channels 的 participant count 显著更高：mean 3,324、median 1,328；non-linked channels mean 2,265、median 719。Linked channels 平均每天新增 25 participants，而 non-linked 为 9；用 peak participant count / days since first message 的辅助指标衡量，linked 为每天 10，non-linked 为每天 4，仍超过两倍差距。Linked channels 几乎都与 credentials 和 infostealer logs 交易相关，很少涉及 carding，更少涉及 databases、personal information、personal documents。证据说明 gateways 不能防止 channel 被 ban，但能帮助社区在新 channel 创建后快速恢复（来源：正文，Section 8.1.3）。

### 8.2 Qualitative evidence on additional resilience mechanisms

本节定性描述 channels 为保持社区存续和避免 detection 使用的额外策略（来源：正文，Section 8.2）。

#### 8.2.1 Backup channels

Backup channels 常以 backup、reserve、new、v2、2.0、v3 等命名，通常在主 channel 被 ban 前休眠，ban 后接替功能。作者可靠识别 41 个 backup channels，但认为实际更多（来源：正文，Section 8.2.1）。

Figure 3 展示了匿名化的 “Aardvark Cloud” 案例：主 channel 2024 年 7 月创建，2025 年 1 月已有超过 2,000 members；2025 年 2 月 backup channel 创建；2025 年 6 月主 channel 被 ban 后，backup membership 出现离散跳升并改名为主 channel，随后继续增长，达到前一主 channel peak membership 的约 20%，约 700 members，但一个月后也被 ban（来源：Figure 3；正文，Section 8.2.1）。

#### 8.2.2 Ban evasion tactics

作者发现多种 disguise tactics：使用 special characters、fonts、misspellings、spacing 来混淆敏感词；在 description 中声明 educational purposes、ethical reasons、awareness/research、role-playing 或 video game context；直接给 Telegram 或其 owner 留言，称 channel 不含 pornography 或 rude content、不违法。作者在最近 1,050 个非空 description channels 中识别到 53 个 address Telegram/owner，50 个使用特殊字符或拼写混淆，44 个声称 educational/role-playing/research purposes（来源：正文，Section 8.2.2）。

此外，观察期内有 180 个 channels 改名或 rebrand；73% 只 rebrand 一次，其余最多 6 次，另有一个 channel 改名 18 次。部分只是大小写、emoji、词汇或功能变化，但也有完全重塑身份、与旧 identity 断开的情况（来源：正文，Section 8.2.2）。

## 9. Discussion, implications, and limitations

### 9.1 Clustering and sub-ecosystems

作者总结出三个 sub-ecosystems。第一是 professional/profit-driven credentials 和 infostealer log “Cloud” channels，依赖 subscription-based access、bots 自动购买、gateway resilience，主要是 one-way communication。第二是 carding sub-ecosystem，常与 personal information 配套，高度专业化且本地化，Spanish、Chinese、Portuguese 显著；尽管 channel 数较少，却贡献约三分之二 message volume。第三是较少专业化、更机会主义的 databases、personal information、personal documents cluster，讨论更活跃，语言模式不那么清晰（来源：正文，Section 9.1）。

作者认为前两个 sub-ecosystems 交易更 granular 的数据，如单个 card details 或 account credentials，供应依赖 malware、card skimming、phishing 等自动化威胁；第三类则更多依赖 bulk datasets 和个人数据。低价 subscription model 也降低买家风险，并适应 Telegram 不稳定、碎片化的平台环境（来源：正文，Section 9.1）。

### 9.2 Implications

对 channel discovery，作者认为 stolen data ecosystem 与通用 Telegram 生态高度脱节，研究者、threat intelligence providers 和 law enforcement 必须采用 targeted discovery、多源 keywords 和 incremental snowballing。对 languages，English-only 研究会错过 Spanish、Chinese、Portuguese、Russian 等重要市场，语言选择会显著影响研究结论。对 resilience，gateway channels 是稳定性和增长的关键，尤其对 credentials/logs channels，Telegram moderation 应重点关注 gateways。对 platform policy，Telegram 与 law enforcement 合作等 top-down policies 能显著影响 channel lifespan、growth rate 和 membership numbers（来源：正文，Section 9.2）。

### 9.3 Limitations

作者列出五类限制。第一，measurement research 存在 representativeness 问题，可能因 retrospective collection 漏掉 short-lived channels；关键词未覆盖 Indian languages、Portuguese、Vietnamese 等部分大语种。第二，只能观察 publicly accessible content，closed 或 paid channels 基本不可见。第三，candidate channels 依赖人工评估，保证细致但限制自动化规模。第四，data type classification 是 weekly-channel level，而非 message level，LLM 全量应用仍有不确定性。第五，作者不能声称 stolen data 的真实性或质量，因为出于伦理原因未分析文件内容（来源：正文，Section 9.3）。

## 10. Conclusion

文章研究 Telegram 上新兴 stolen data markets，构建并开放迄今最大 Telegram stolen data markets dataset。核心结论是：该生态与更广泛 Telegram 平台高度断开；数据类型多样，English 仍主导但 Chinese、Spanish、Portuguese、Russian 等语言活动显著；credentials、infostealer logs 和 carding 形成更专业、自动化、商业化的社区；databases、personal information、personal documents 形成较少专业化的集群（来源：正文，Section 10）。

作者还发现 gateway channels、backup channels、misspellings/disclaimers/rebranding 等机制增强社区韧性；gateways 能帮助社区在 ban 后维持长期存在。相反，Telegram 2024 年 9 月宣布与 law enforcement 合作削弱了 channel longevity、membership growth 和总体 membership numbers。作者据此建议未来研究和政策制定更重视 targeted discovery、多语言覆盖、gateway moderation 和平台级政策影响（来源：正文，Section 10）。

## Ethical Considerations

作者说明研究获得 University of Cambridge Department of Computer Science and Technology Ethics Review #2407 批准。研究涉及 stolen data、illegal communities 和个人敏感信息，因此从 GDPR、公共利益、隐私权和 consequentialist ethics 角度进行论证。作者识别的 stakeholders 包括 market participants、Telegram platform、researchers、victims 和 breached organizations（来源：正文，Ethical Considerations）。

为降低风险，作者只通过 official Telegram API 收集 publicly accessible information；不伪装成买家、不购买任何东西、不加入需要付费或 vouching 的 groups；不尝试 deanonymize participants 或 victims；不命名具体 channels 或 breached organizations；数据存储在 secure encrypted server；LLM classification 全部本地运行；数据仅通过 license agreement 提供给 academic researchers（来源：正文，Ethical Considerations）。

## Open Science

由于数据敏感，作者不能公开完整 database artifact。数据集可通过 Cambridge Cybercrime Centre 获取，但仅面向合适 academic research projects，并需要研究者机构与 University of Cambridge 签署 license agreement（来源：正文，Open Science）。