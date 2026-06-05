## 总体概括

这篇文章的大致领域是区块链账户地址安全，重点研究 Ethereum、BSC 等 account-based blockchain 中的 Address Misuse 风险。它要解决的问题是：用户和开发者常把错误网络、错误账户类型或已泄露控制权的地址当作安全目标地址使用，导致资金不可逆损失。研究动机在于，地址既是用户身份、资产容器和 smart contract 入口，也是跨链复用、测试地址复制、private key 泄露和 EIP-7702 委托机制被滥用的入口。

作者将 Address Misuse 系统化定义为两类：Contract Account (CA) Misuse，即用户把 Non-Contract Address (NCA) 当作 Contract Account 调用；Externally Owned Account (EOA) Misuse，即用户向 private key 已公开或可被他人控制的 EOA 转账。作者构建了一个结合 off-chain 数据挖掘、on-chain transaction pattern analysis、heuristic rules 和 lightweight symbolic execution 的检测框架，从 GitHub 和 Stack Exchange 收集候选地址与 private keys，并在 Ethereum mainnet 和 BSC 上分析交易与合约行为（来源：Figure 5，Section 5）。

主要发现是：作者识别出 65,340 个高风险 Address Misuse 实例，涉及约 2.5M 笔交易，总损失为 126,982.94 ETH 和 17,726.7 BNB，按 2025 年 5 月价格折合超过 $574.8M；检测总体 precision 为 99.11%（来源：Table 1、Table 3，Section 6）。此外，论文揭示两类此前未充分披露的攻击向量：攻击者利用 CA deterministic address calculation 在主网同地址部署恶意合约盗取沉淀资金，以及利用 EIP-7702 将 exposed EOAs 委托给恶意合约实现自动扫款（来源：Figure 1、Figure 2、Figure 3、Figure 4，Section 4）。

## 1. Introduction

论文首先指出，Ethereum 等 blockchain 使用 account-based model，每个账户由 address 唯一标识。地址承担用户交互、资产存储和 smart contract 执行入口的角色，因此错误使用地址会直接造成资产损失。作者将这类风险称为 Address Misuse，并强调它不同于传统 smart contract bug：风险根源不是恶意代码执行，而是用户对地址类型、网络上下文或控制权状态的误解。

作者把 Address Misuse 分为 CA Misuse 和 EOA Misuse。CA Misuse 的典型场景是，某地址在测试网部署了合约，但在主网上只是 NCA；用户误以为主网上也存在同一合约，向其发送带 function call data 和 ETH 的交易，EVM 不会 revert，而是把它作为普通转账处理，资金被困住。论文以 Sepolia 上被广泛引用的 UniswapV2Router02 非官方地址 0xC532...4008 为例：该地址在 Sepolia 有约 158,775 笔交易，但在 Ethereum mainnet 的相同地址曾是 PCA，用户仍向其调用函数并附带 ETH（来源：正文，Section 1；Figure 1，Section 3.2）。

EOA Misuse 的典型场景是用户向 private key 已公开的测试账户转账，例如 Truffle 默认账户 0x6273...Ef57。任何知道 private key 的攻击者都能立即转走资金，Etherscan 甚至对该地址标记 “Compromised” 并警告不要转账（来源：正文，Section 1、Section 3.3）。

论文贡献包括：首次系统分析 blockchain Address Misuse；提出结合 off-chain mining 与 on-chain analysis 的检测工具；在 Ethereum 与 BSC 上识别 49,344 个 CA Misuse 和 15,996 个 EOA Misuse 实例，总损失达 127k ETH 和 17.7k BNB，约 $574.8M；并揭示两类新攻击向量（来源：正文，Section 1；Table 3）。

## 2. Background

### 2.1 Blockchain Accounts and Addresses

论文区分两类基础账户：Externally Owned Addresses (EOAs) 由 private key 控制，可签名并发起交易；Contract Addresses (CAs) 由 smart contract 控制，不直接对应 private key。作者还定义 Non-Contract Address (NCA)，即当前没有部署 contract code 的地址，包括普通 EOA 和 Potential Contract Address (PCA)。PCA 是未来可通过合约部署占用的预计算地址，但当前没有代码，也不能通过 private key 直接控制（来源：正文，Section 2.1）。

### 2.2 Contract Address Calculation

智能合约部署时，EOA 发送触发 CREATE opcode 的交易，目标 CA 由 `keccak256(rlp_encode(deployer_address, nonce))` 决定。由于不同链上的 nonce 独立维护，同一个 deployer 可以通过控制 nonce，在不同网络上部署出相同 contract address。这一 deterministic address calculation 是 CA Misuse attack 的技术基础：攻击者可先在测试网传播某地址，再在主网同地址部署恶意合约取走此前误转资金（来源：正文，Section 2.2）。

### 2.3 Calling Smart Contract Functions

用户调用 smart contract 时，交易的 `to` 字段是合约地址，`input data` 包含 Function Selector 和 ABI-encoded Arguments。关键机制是：如果带 function call data 的交易发给 NCA，EVM 不会失败或 revert，而是忽略 input data 并成功执行普通转账，附带的 ETH/BNB 会进入该地址。这是 CA Misuse 导致资金损失的核心技术原因（来源：正文，Section 2.3）。

### 2.4 EIP-7702

EIP-7702 是 Pectra upgrade 引入的机制，允许 EOA 授权特殊交易，将其执行权委托给指定 smart contract，使 EOA 的 code field 设置为 `0xef0100 || address`。该机制增强了 EOA 灵活性，但也给 EOA Misuse 带来新风险：若 private key 已公开，攻击者可用 EIP-7702 将该 EOA 委托给预部署的 malicious contract，使其自动扫走所有进入资金（来源：正文，Section 2.4）。

## 3. Address Misuses

### 3.1 Preliminaries

作者建立系统模型：blockchain 由 users、addresses 和 transactions 组成；地址类型包括 EOAs、CAs 和 NCAs；用户通过交易转账或调用合约函数。Address Misuse 被定义为用户与错误或不安全地址交互的场景，其威胁不依赖恶意代码执行，而来自用户对地址类型、网络上下文或控制权状态的错误假设。论文聚焦两类主要威胁：CA Misuse 和 EOA Misuse（来源：正文，Section 3.1）。

### 3.2 CA Misuse

正常 CA 交互中，用户向 CA 发送函数调用，期望按合约代码执行或失败回滚。CA Misuse 中，用户把 NCA 当作目标合约地址发送带 value 的函数调用；由于地址无代码，交易成功但变成普通转账，资金进入 NCA 并永久困住。论文强调该风险的危险性在于 silent success：用户往往以为合约调用成功，直到发现预期行为没有发生才意识到损失。

示例中，0xC532...4008 在 Sepolia 被部署为 UniswapV2Router02 并在 Stack Exchange 多次出现，相关帖子浏览量超过 102k；到 2025 年 8 月底，该地址在 Sepolia 上约有 158,775 笔交易。但在 Ethereum mainnet 上，同一地址在 2024 年 10 月前是 PCA，仍有 88 笔用户调用尝试，例如 `swapETHForExactTokens` 并附带 ETH，最终被当成普通转账处理（来源：Figure 1，Section 3.2）。

### 3.3 EOA Misuse

正常 EOA 转账中，用户假设收款方是可信对手并独占 private key。EOA Misuse 中，用户向 private key 已公开的 `EOAexposed` 转账；攻击者或 MEV bots 监控该地址，一旦发现入账便立即签名并广播转出交易抢走资金。

论文指出 exposed private keys 主要来自 public code repositories 和 online Q&A platforms。例如 Truffle 默认测试账户 0x6273...Ef57 的 private key 公开在 Truffle codebase 中，用户若误将其用于 mainnet，任何人都可控制该地址。Etherscan 对该地址标记为 “Compromised”，并提示其 seed phrase 已广泛知晓，资金会被立即盗走（来源：Figure 2，Section 3.3）。

## 4. New Attacks Exploiting Address Misuse

### 4.1 CA Misuse Attack via CA Calculation

作者发现一种主动利用 CA Misuse 的新攻击：攻击者在 testnet 部署热门合约的“测试版”并传播其地址，诱导用户在 mainnet 误用同一地址；当主网该 PCA 累积足够资金后，攻击者利用 deterministic contract address calculation，在主网同地址部署恶意合约并取走资金。

以 0xC532...4008 为例，攻击者在 2024 年 10 月 6 日，即 Ethereum mainnet block 20,902,977，在主网同地址部署 malicious contract，并调用 `withdraw` 函数取走此前 trapped funds，共 3.78 ETH（来源：Figure 3，Section 4.1）。作者还指出，Uniswap 官方 Sepolia V2 Router 地址是 0xeE56...CfE3，说明 0xC532...4008 很可能是非官方传播地址，凸显从非官方来源复制合约地址的风险（来源：正文，Section 4.1）。

### 4.2 EOA Misuse Attack via EIP-7702

第二种新攻击利用 EIP-7702。传统 EOA Misuse 中，攻击者要在用户入账后与其他 bots 竞争 gas war 抢先转出资金；EIP-7702 允许攻击者提前把 exposed EOA 委托给 malicious contract，使后续入账在同一交易路径中触发自动转出，降低竞争成本并提高利润。

论文继续以 Truffle 默认账户 0x6273...Ef57 为例：攻击者使用公开 private key 提交 EIP-7702 transaction，将该 EOA 委托给预部署 malicious contract。反编译结果显示，合约的 `receive()` 会把收到的 `msg.value` 转给 attacker-controlled destination（来源：Figure 4，Section 4.2）。

## 5. Detecting Real-World Address Misuses

### 5.1 Overview

检测流程包含四个阶段：从 GitHub 和 Stack Exchange 收集地址与 private keys；通过 Etherscan API 获取候选地址完整 transaction history 和 bytecode；用 misuse analysis component 对交易模式进行匹配，并用 lightweight symbolic execution 判断合约是否包含 malicious transfer logic；最后输出 detected misuse addresses 和 financial losses（来源：Figure 5，Section 5.1）。

### 5.2 Data Collection

数据源包括 GitHub 和 Stack Exchange。GitHub 部分使用 “ethereum”“solidity”等 blockchain-related keywords/tags，通过 GitHub API 搜索 2015 年 1 月至 2025 年 5 月创建的 repositories，并使用 snowball sampling 扩展 tags。Stack Exchange 部分使用 2025 年 4 月 Internet Archive 提供的 public data dump，选择 Ethereum Stack Exchange 和 Stack Overflow。作者用 regular expressions 提取 candidate addresses 和 private keys，并在 Appendix A 给出规则与验证逻辑（来源：正文，Section 5.2；Appendix A）。

### 5.3 Data Analysis

作者先人工审计一批真实误用地址以总结 on-chain behavioral patterns。CA Misuse 的模式包括：对无代码地址的 function call，以及对后来部署了代码但在部署前收到 function call 的地址。EOA Misuse 的模式包括：入账后快速扫款的 transaction pair，以及地址近期通过 EIP-7702 委托给 malicious contract（来源：正文，Section 5.3）。

#### 5.3.1 Identifying CA Misuse

CA Misuse 检测算法先把候选地址分为两个 subtype：No-Code at Detection (NCD)，即检测时没有 contract code；Present Code at Detection (PCD)，即检测时有代码但 misuse 发生在合约部署前。NCD 使用 Rule 1，检测发往无代码地址的 function call；PCD 使用 Rule 2，检测发生在 contract creation timestamp 之前的 premature function call（来源：Algorithm 1，Section 5.3.1）。

为降低误报，算法要求交易 `input` 含有效 function selector，且不是 human-readable Input Data Messages (IDM)，并使用 gas threshold 等条件。对于 PCD 地址，作者进一步用 lightweight symbolic execution 分析已部署合约是否用于 sweeping trapped funds：构建 CFG，重点求解外部调用相关路径，识别 `CALL` 转走 `address(this).balance`、输入金额、`DELEGATECALL` 代理逻辑或 `SELFDESTRUCT` 等 fund-sweeping pattern（来源：正文，Section 5.3.1）。

#### 5.3.2 Identifying EOA Misuse

EOA Misuse 分为两个 subtype：KEY，即作者直接提取到可推导该地址的 exposed private key；ADDR，即通过 on-chain pattern 高置信识别出的地址。KEY subtype 通过 private key 派生地址，并统计该地址所有 incoming transaction value 作为 confirmed loss。ADDR subtype 则寻找 incoming transaction 与随后 outgoing sweep transaction 的配对模式，并结合 EIP-7702 malicious delegation 判断（来源：Algorithm 2，Section 5.3.2）。

`findSweepTxPair` 的具体条件在 Appendix D：outgoing transaction 必须从入账地址转出，发生在入账后 0 到 2 个 block 内，`gasPrice` 大于入账交易的 1.61 倍，转出 value 加 gas fee 超过入账 value 的 95%，且地址余额低于 0.0001（来源：Algorithm 3，Appendix D）。`isEIP7702Malicious` 检查 bytecode 是否以 `0xef0100` 开头，并对 delegated contract 的 `fallback` 或 `receive` 做 symbolic execution，判断是否自动转走全部 balance 或 incoming `msg.value`（来源：正文，Section 5.3.2）。

## 6. Evaluation

### 6.1 Dataset Construction

作者从 63,004 个 GitHub repositories 中提取 10,312,572 个 unique addresses 和 16,305,399 个 private keys；从 Stack Exchange posts 中收集 15,342 个 addresses 和 75,057 个 private keys。GitHub 数据中，在 Ethereum 上有交易记录的地址为 5,018,957 个，private-key-matched active addresses 为 4,189 个；在 BSC 上分别为 2,552,183 和 12,660。Stack Exchange 数据中，Ethereum 上 active addresses/private keys 为 6,044/454，BSC 上为 2,946/668。整体分析规模达到 53,416,740 个 address instances 和 5.76×10^9 笔 transactions（来源：正文，Section 6.1）。

系统平均每个地址处理耗时 0.09 秒，94.56% 的地址少于 10,000 笔交易。损失估算使用 2025 年 5 月价格：$4,408/ETH 和 $847/BNB（来源：正文，Section 6.1）。

### 6.2 RQ1: Precision of our Approach

作者用 95% confidence level 和 5% confidence interval 做 stratified random sampling，两个作者独立人工审计样本，并用 Kappa coefficient 衡量一致性。人工分析包括追踪 GitHub/Stack Exchange 原始上下文、检查 Etherscan/BscScan 标签、审查完整交易历史、对合约 bytecode 反编译分析。KEY subtype 因为直接匹配 private key，被视为 100% accurate（来源：正文，Section 6.2）。

结果显示，总体 precision 为 99.11%，Kappa score 为 0.868。CA Misuse 在 Ethereum 和 BSC 上 precision 分别为 97.62% 和 98.94%；EOA Misuse-ADDR 在 Ethereum 和 BSC 上均为 100%（来源：Table 1）。误报主要来自用户向 NCA 发送带非空 input data 的普通转账，例如 `0xdeadbeaf` 被误识别为函数选择器（来源：正文，Section 6.2）。

与 Zhou et al. [66] 对比，本文在 GitHub 上提取的 private keys 更多，Ethereum active keys 为 3,765、损失 103,402.5 ETH，BSC active keys 为 3,452、损失 8,521.1 BNB；相比之下，[66] 的 Ethereum/BSC active keys 为 1,370/1,484，损失约 $7M/$590k（来源：Table 2）。

### 6.3 RQ2: Prevalence and Impact

总体上，作者识别出 65,340 个 high-risk address instances，涉及约 2.5×10^6 笔 misused transactions，总损失 126,982.94 ETH 和 17,726.7 BNB，折合超过 $574.8M。作者认为这说明 Address Misuse 不是孤立事件，而是系统性安全风险（来源：Table 3，Section 6.3）。

#### 6.3.1 Impact Analysis of CA Misuse

CA Misuse 共有约 49,344 个 risky address instances 和约 1.6×10^6 笔相关交易；Ethereum 上 deduplicated loss 为 22,738.41 ETH，BSC 上为 8,681.41 BNB（来源：Table 3）。GitHub 来源的 NCD subtype 在数量和损失上占主导：Ethereum 有 26,908 个实例、694,886 笔交易、19,229.40 ETH 损失；BSC 有 21,160 个实例、809,773 笔交易、7,513.66 BNB 损失（来源：Table 3）。

PCD subtype 数量较少但单例平均损失更高，例如 GitHub 来源 Ethereum PCD 有 582 个实例却造成 3,499.85 ETH 损失。这支持作者的解释：PCD 更可能涉及攻击者在资金累积后部署合约集中取走（来源：Table 3，Section 6.3.1）。

#### 6.3.2 Impact Analysis of EOA Misuse

EOA Misuse 涉及约 15,996 个地址和约 9.1×10^5 笔交易，deduplicated loss 为 104,244.53 ETH 和 9,045.29 BNB（来源：Table 3）。GitHub KEY subtype 是最严重来源：Ethereum 上 3,765 个 KEY 实例、432,902 笔交易、103,402.53 ETH 损失；BSC 上 3,452 个 KEY 实例、310,445 笔交易、8,521.07 BNB 损失，占 EOA Misuse 损失的绝大部分（来源：Table 3）。

作者还指出，从 GitHub 收集的 10.3M addresses 和 16.3M private keys 中，只有约 5M Ethereum 地址和 2.6M BSC 地址有交易活动，说明仍有大量 dormant addresses 可能在未来因误用被触发为风险点（来源：正文，Section 6.3.2）。

### 6.4 RQ3: Real-world Attack Analysis

作者首先分析 CA Misuse 中 PCD subtype 的 malicious contracts。为控制 symbolic execution 成本，设置 path exploration depth limit 为 100、timeout 为 500 秒、loop unrolling bound 为 10，平均每个合约分析 153.7 秒（来源：正文，Section 6.4）。在恶意合约检测验证中，Ethereum 上 accuracy/precision/recall/F1 为 90.37%/83.78%/93.94%/88.57%，BSC 上为 90.36%/88.89%/82.76%/85.72%（来源：Table 4）。

恶意 CA Misuse 合约主要有三类。Direct Sweeper 最常见，在 Ethereum/BSC 上分别占 86.45%/94.39%；Proxy 模式分别占 8.79%/4.08%；Self-Destruct 模式分别占 4.76%/1.53%（来源：Table 5）。作者还发现 malicious contract code cloning：以 top 5 malicious templates 为种子，Ethereum 上发现 18,772 个 exact matched CAs，BSC 上发现 12,770 个，共 31,542 个 deployed instances（来源：Table 6，Appendix B）。

论文还区分 official recovery contracts 和 malicious extraction contracts。有些项目方部署 benign recovery contracts 帮用户取回误转资金；但也有合约取走资金后未返还用户，说明“部署在误用地址上的合约”本身需要进一步审查（来源：正文，Section 6.4；Appendix C）。

#### 6.4.1 Contract Features of EOA Misuse Attacks based on EIP-7702

对于 EIP-7702-based EOA Misuse attacks，作者聚类分析了 7,824 个 Ethereum maliciously delegated EOAs 和 9,422 个 BSC maliciously delegated EOAs。Ethereum 上这些地址只委托给 49 个 unique malicious contracts，BSC 上只委托给 50 个；top 3 malicious contracts 分别控制 74.66% 和 82.07% 的 malicious delegations（来源：Table 7，Appendix E）。

总体 RQ3 结论是：作者识别出 469 个利用 CA Misuse 的 unique malicious contracts，并发现 99 个 malicious contracts 通过 EIP-7702 控制超过 17,246 个 EOAs，说明攻击者正在用 reusable and standardized malicious contracts 系统性利用 Address Misuse（来源：正文，Section 6.4）。

## 7. Discussion

### 7.1 Limitations

论文承认数据完整性有限：候选地址和 private keys 主要来自 GitHub 与 Stack Exchange，而 Telegram、Discord 等平台也可能传播此类信息，但因内容私密、短暂且不可复现，未纳入大规模测量。GitHub 搜索也可能漏掉部分 repositories，作者用 snowballing strategy 扩展 tags 缓解（来源：正文，Section 7.1）。

启发式规则可能存在 false positives，尤其是 EOA Misuse ADDR subtype 中，一些项目钱包的自动化管理行为可能类似 MEV bots。作者通过要求几乎清空资金、地址余额持续极低等约束降低误报，并用人工 sampling 验证低 FP rate（来源：正文，Section 7.1）。

研究范围也有限：论文只量化 Ethereum mainnet 和 BSC 上 native tokens ETH/BNB 的损失。作者指出 Address Misuse 不限于 EVM，也可能影响其他 account-based blockchain；此外 ERC20、ERC721 等标准 token 损失未完全计入，因此本文损失估计是 conservative lower bound（来源：正文，Section 7.1）。

### 7.2 Mitigations

对用户，作者建议验证地址所属网络、避免使用非官方来源地址、不要在 production 中使用测试或示例账户。对开发者，建议妥善管理 deployer address 和 nonce，在多链统一部署合约地址；为既有项目在其他主流链上部署 remedy contracts；在文档和 UI 中明确 address-network mapping；优先考虑 CREATE2 以便快速补救；移除 hardcoded private keys 和 mnemonic phrases（来源：正文，Section 7.2）。

对 wallet providers，作者建议在签名前查询 known misuse database：若用户向当前链无代码但其他链上是合约的地址发送交易，或与 private key exposed address 交互，应触发 high-severity alert。对 protocol，作者建议未来 EIP 考虑将 chain ID 纳入 CREATE address derivation，以避免跨链 contract address collision，从协议层缓解 cross-chain CA Misuse（来源：正文，Section 7.2）。

## 8. Related work

### 8.1 Private Key Leakage Detection

相关研究曾分析 Bitcoin keys 泄露、弱 key 猜测、wallet password 风险，以及 Ethereum private key leakage。本文区别在于，不仅研究 private key leakage 对应的 EOA Misuse，还提出并测量 CA Misuse；同时对 exposed addresses 的 transaction patterns 和 EIP-7702 weaponization 做了进一步分析（来源：正文，Section 8.1）。

### 8.2 Maximal extractable value (MEV)

既有 MEV 研究关注 front-running、AMM arbitrage、flash loans、sandwich attacks、liquidations 和 Flashbots bundles。本文关注的是 EOA Misuse 场景下的 fund-sweeping MEV pattern，即攻击者围绕 exposed private keys 争抢扫款机会，这一具体场景此前未被系统研究（来源：正文，Section 8.2）。

### 8.3 Address Poisoning Attacks and Scams

Address poisoning 通过相似地址污染交易历史，诱骗用户在正确链上转给错误地址；Address Misuse 则是用户在错误网络上下文中使用“看似正确”的地址。Honeypot 和 phishing 等骗局依赖欺骗性 UI、社会工程或恶意合约逻辑，而 Address Misuse 不必依赖复杂恶意合约，常由用户自身对地址语义的误解触发（来源：正文，Section 8.3）。

## 9. Conclusions

论文总结认为，Address Misuse 是 Web3 生态中广泛但被低估的 attack surface。作者系统定义 CA Misuse 和 EOA Misuse，解释其形成机制、交易层表现和主动攻击方式，并通过 heuristic rules、transaction pattern analysis 与 lightweight symbolic execution 在 Ethereum 与 BSC 上量化损失。核心结论是：Address Misuse 已造成大规模实际损失，并且正在被攻击者通过 CA calculation 和 EIP-7702 等机制系统化利用（来源：正文，Section 9）。

## Ethical Considerations

作者说明已尝试联系受影响项目开发者，并向 wallet developers 和 exchanges 做 responsible disclosure，分享检测方法与缓解建议。为避免帮助潜在攻击者，公开版本省略 private keys 和 exploit scripts 等敏感细节，并计划请求 publication embargo 以便相关方部署缓解措施。数据收集仅限公开可访问来源，包括 Stack Exchange、GitHub 和 public RPC/on-chain transactions，不涉及私有或受密码保护数据，也未包含 human subjects（来源：Ethical Considerations）。

## Open Science

作者表示 dataset、analysis source code 和结果已公开在 Zenodo：`https://zenodo.org/records/17984167`（来源：Open Science）。