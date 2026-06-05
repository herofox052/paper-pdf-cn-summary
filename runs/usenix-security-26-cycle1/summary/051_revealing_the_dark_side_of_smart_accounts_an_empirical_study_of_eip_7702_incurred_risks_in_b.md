## 总体概括

这篇文章的大致领域是 blockchain security，具体关注 Ethereum Pectra upgrade 引入的 EIP-7702 Smart Accounts (SAs) 带来的新攻击面。它要解决的问题是：EOA 通过 EIP-7702 绑定外部 contract code 后，原有 EOA 与 Contract Account (CA) 的信任边界被改变，可能导致 EOA 被恶意逻辑接管、legacy smart contracts 被绕过访问控制，以及两者组合形成更复杂的 composite attacks。

研究动机是 EIP-7702 在 2025 年被主流链快速采用，七条支持 EIP-7702 的链上 SA 数量已超过 300 万，同时真实攻击已经造成损失，但此前缺少系统性实证研究（来源：Figure 1；正文，Section 1）。作者的核心方法是先按受害账户类型定义三类风险：EOA-targeted attack、CA-targeted attack 和 composite attack；再构建由 Transaction analyzer、Decompiler 和 Contract analyzer 组成的检测框架，对七条链进行 transaction-level filtering 与 cross-contract static analysis。

重要成果包括：在 Ethereum、Binance、Polygon、Optimism、Arbitrum、Base、Gnosis 七条链上，作者分析 22,841M 笔历史交易和 3,664,166 笔 EIP-7702 authorization transactions，检测出 924 个 malicious contracts，其中 EOA-targeted 793 个、CA-targeted 124 个、composite 7 个，造成总计 2,362,848.76 USD 损失（来源：Table 3；Table 4；正文，Section 5.1）。作者还发现超过 63% 的 EIP-7702 authorization transactions 与 malicious EOA-targeted attacks 相关，top 30 authorized contracts 中平均每条链超过 12 个是 malicious contracts，并识别出 8,254 个使用失效 `msg.sender == tx.origin` 防御模式的潜在 vulnerable contracts，涉及超过 10,140,000 USD 风险资产（来源：Figure 10；正文，Section 5.2）。

## 1. Introduction

本文指出 blockchain 账户主要分为 Externally Owned Accounts (EOAs) 和 Contract Accounts (CAs)。EOA 易用但功能有限，CA 可编程但要求用户把资产转移到 contract address，并继续依赖 EOA 支付 gas。EIP-7702 通过 authorization transactions 允许 EOA 升级为 Smart Account，使其保留原地址，同时 delegate calls 到目标 smart contract，从而获得批量交易等高级功能（来源：正文，Section 1）。

作者强调，EIP-7702 同时改变了安全假设。一方面，如果用户签署恶意 authorization request，攻击者可以把用户 EOA 绑定到 malicious contract，使其在用户账户上下文中执行资产转移；另一方面，legacy contracts 过去常用 `msg.sender == tx.origin` 判断调用方是否是 EOA，但 SA 可以保留 EOA 身份并执行 contract logic，从而绕过这类限制。作者据此提出三类攻击：EOA-targeted、CA-targeted 和 composite attack（来源：正文，Section 1）。

实证规模上，作者收集七条支持 EIP-7702 的主流链数据，覆盖 22.841B 真实交易和 3,664,166 笔 EIP-7702 authorization transactions；检测结果包括 793 个 EOA-targeted malicious contracts、124 个 CA-targeted malicious contracts、7 个 composite malicious contracts，总损失 2,362,848 USD 以上，并首次报告若干 previously unknown zero-day attackers（来源：Table 3；Table 4；正文，Section 1）。

## 2. Preliminaries

### 2.1 External Owned Account (EOA)

EOA 是由用户私钥控制的账户，链上状态包括 balance 和 nonce。EOA 可通过签名发起交易、转账和调用合约，但自身不包含 code，因此原生功能有限。作者也指出，EOA 可匿名批量创建，这一属性也便利了攻击者创建恶意账户（来源：正文，Section 2.1）。

### 2.2 Contract Account (CA)

CA 是包含 code 和 persistent storage 的链上账户，通常由 Solidity 等高级语言编写并编译为 bytecode。CA 可实现 DeFi lending、swaps、tokens 等逻辑。Ethereum 通过 EIP 标准化 token interface，例如 EIP-20/ERC-20 定义 fungible token 的 balance query、transfer 和 approval 等接口（来源：正文，Section 2.2）。

### 2.3 EIP-7702 Smart Account (SA)

EIP-7702 引入新的 transaction type `SET_CODE_TX_TYPE(0x04)`，其中 `authorization_list` 包含 `(chain_id, address, nonce, y_parity, r, s)`。授权后，EOA 的 code 被设置为特殊 byte sequence `(0xef, 0100, address)`，表示把执行 delegate 到指定 contract address，同时保留原 EOA 的地址和余额上下文。SA 也可通过把 address 设为 zero address 恢复为无 code 的普通 EOA（来源：正文，Section 2.3）。

### 2.4 Threat Model

威胁模型中，攻击者可以创建任意 EOA、SA 和 smart contracts，发起 transfer、create、invoke、EIP-7702 authorization 等交易，也可以部署 flashloan 相关合约。攻击者不能直接窃取 benign EOA 私钥，但可以构造恶意 EIP-7702 authorization requests，并假设部分用户会因 phishing、misleading UI 或 social engineering 签署这些请求。攻击目标包括 account hijacking 和 asset extraction（来源：正文，Section 2.4）。

## 3. Security Risks of Smart Accounts

### 3.1 Overview

作者将 SA 风险按受害对象划分为三类。EOA-targeted attack 通过诱导用户把 EOA 绑定到 malicious CA，使恶意代码在 victim account 内部执行；CA-targeted attack 利用 SA 保留 EOA 身份，绕过 legacy CA 的 EOA-only 检查；composite attack 同时利用二者，先劫持具有 admin privileges 的 EOA，再借此控制其拥有权限的 contracts（来源：Figure 2；正文，Section 3.1）。

### 3.2 EOA-Targeted Attack

EIP-7702 在 authorization 阶段只验证签名字段 `r, s, y_parity` 的密码学正确性，不限制 `address` 字段指向的 contract 是否可信。因此，用户一旦签署指向 malicious contract 的 authorization，攻击者代码即可在 SA 上下文中执行，可能直接转走账户资产（来源：正文，Section 3.2）。

作者用 benign wallet contract 与 malicious wallet contract 对比说明风险。benign contract 提供 `executeBatch()`，用于帮助 SA 批量执行调用；malicious contract 保留类似接口，但新增 `set_destination()` 并在 `receive()` 中把收到的 ETH 自动转发到 attacker-controlled destination（来源：Figure 3；Figure 4）。作者称这种 malicious `receive()` 已在真实攻击合约中出现，并影响超过 100,000 个 victim SAs（来源：正文，Section 3.2）。

该攻击的关键变化是从传统“外部恶意合约攻击受害者”变为“恶意逻辑嵌入受害账户上下文”。攻击代码继承 victim account 的 balance、storage 和执行权限，减少可观察的中间调用链，因此更隐蔽（来源：正文，Section 3.2）。

### 3.3 CA-Targeted Attack

CA-targeted attack 利用 legacy contracts 中的 `require(msg.sender == tx.origin)`。该模式过去用于阻止 contract-to-contract calls，例如防止 flashloan-based 复杂调用链；但 EIP-7702 后，攻击者可把自己的 EOA 升级为 SA，在保留 `tx.origin` 的同时运行 contract logic，从而绕过 onlyEOA 检查（来源：Figure 5；正文，Section 3.3）。

作者给出的真实例子发生在 Polygon：攻击者部署合约发起 flashloan，将资金路由到自己的 SA，再调用 victim contract 的 `convert(token0, token1)`，绕过 `onlyEOA()` 限制，造成 13,789 WMATIC 损失（来源：Figure 5；正文，Section 3.3）。

### 3.4 Composite Attack

Composite attack 将 EOA-targeted 与 CA-targeted 组合起来。当 victim EOA 被恶意 EIP-7702 authorization 升级为 SA 后，恶意代码不仅能转走账户资产，还能以 victim EOA 的 `msg.sender` 身份调用其拥有 admin privileges 的 contracts，从而绕过 role-based access control（来源：正文，Section 3.4）。

作者给出的 Binance Smart Chain 实例中，victim owner 授权 malicious contract 后，SA 仍满足 `msg.sender == owner`，恶意逻辑调用 `botsSellCSM()` 大量卖出 CSM tokens，利用 AMM slippage 造成低价抛售，攻击者再低价买回获利。该事件中 11 个类似 victim contracts 被操纵（来源：Figure 6；正文，Section 3.4）。

## 4. Real-world Threat Detection

本节定义 transaction model，包括 `Transfer`、`Create`、`Invoke` 和 `Attach`。其中 `Attach` 对应 EIP-7702 authorization，把 EOA 升级为 SA。作者的检测框架针对三类攻击分别设计 transaction filtering 与 contract static analysis（来源：正文，Section 4）。

### 4.1 Detection of EOA-Targeted Attacks

EOA-targeted attack 的交易流程是：attacker EOA 先 `Create` malicious contract，victim EOA 再通过 `Attach` 授权该 contract，升级后的 SA 在收到资产时触发 malicious hooks 并执行 external calls 转移资产（来源：Figure 7）。

检测工具包含 Transaction analyzer、Decompiler 和 Contract analyzer。Transaction analyzer 从 EIP-7702 transactions 的 `authorization_list` 中提取可疑 contract address；Decompiler 使用 Gigahorse 将 bytecode 转为 IR 并恢复函数、调用关系和 external call statements；Contract analyzer 使用 Datalog-like rules 检查 hook functions 是否可达 value-moving external calls（来源：正文，Section 4.1）。

规则关注两类必要条件：接收资产时自动触发的 standardized inbound hooks，以及能把资产转走的 external calls。预定义 hook functions 包括 `receive()`、`fallback()`、`onERC721Received()`、`onERC1155Received()`、`onERC1155BatchReceived()`、`tokensReceived()`；external call patterns 包括 `send()`、`transfer()`、`transferFrom()`、`safeTransferFrom()`、`safeTransfer()`、`call()`（来源：Table 1）。

### 4.2 Detection of CA-Targeted Attacks

CA-targeted attack 的交易流程是：attacker EOA 创建 SA controller contract `ca_1` 和 attack orchestrator contract `ca_2`，再通过 `Attach(eoa, ca_1)` 将自身升级为 SA，并调用 `ca_2`；`ca_2` 发起 flashloan，将控制流回调到 SA，再由 SA 调用 victim contract 绕过 `msg.sender == tx.origin`（来源：Figure 8）。

Transaction analyzer 搜索同一 EOA 创建 `ca_1`、`ca_2`，随后 attach `ca_1` 并 invoke `ca_2` 的模式。Contract analyzer 检查 `ca_2` 是否包含 standard flashloan hook 且执行 external call，并检查 `ca_1` 是否存在与 `ca_2` callback target 匹配的 public function 且继续 external call 到 victim contract（来源：Rules 2；Rules 3；正文，Section 4.2）。

预定义 flashloan hooks 包括 `onFlashLoan()` for ERC-3156、`callFunction()` for DyDx、`executeOperation()` for Aave、`uniswapV2Call()`、`uniswapV3FlashCallback()` 和 `receiveFlashLoan()` for Balancer（来源：Table 2）。

### 4.3 Detection of Composite Attacks

Composite attack 的流程是：victim EOA 创建或拥有 privileged victim contract `ca_v`；attacker 创建 `ca_1` 和 `ca_2`；victim 被诱导 attach 到 `ca_1`；attacker 调用 `ca_2` 发起 flashloan，回调到 victim SA，再以 victim 身份调用 `ca_v` 的敏感函数（来源：Figure 9）。

检测规则要求同时满足：`ca_v` 由 suspected victim EOA 创建；`ca_1` 和 `ca_2` 由 suspected attacker EOA 创建；victim EOA attach 到 `ca_1`；`ca_2` 包含 flashloan hook；并存在从 `ca_2` 到 `ca_1` 再到 `ca_v` 的 function signature matching call chain（来源：Rules 4；Rules 5；正文，Section 4.3）。

### 4.4 Hypothetical Limitations

作者指出两类潜在漏检来源。第一，pre-execution contracts：如果恶意代码尚未产生可观察的准备交易，transaction-based method 可能无法提前发现。第二，novel mechanisms：当前规则覆盖主流 EIP-721、EIP-1155、EIP-777 等接口，若攻击者使用非标准函数名或新接口，可能逃过匹配（来源：正文，Section 4.4）。

## 5. Evaluation and Data Analysis

### 5.1 Evaluation of Detection Tools

作者构建三类数据集。第一是 transaction dataset，覆盖 Ethereum、Binance、Polygon、Optimism、Arbitrum、Base、Gnosis 七条链在 2025 年 7 月 15 日前的历史数据，共 22,841M 笔交易和 3,664,166 笔 EIP-7702 transactions（来源：Table 3）。第二是 suspected bytecode dataset，即 transaction analyzer 过滤出的可疑 contracts bytecode。第三是 Ethereum source code dataset，用 Etherscan API 获取 verified source code，用于分析 legacy vulnerable contracts（来源：正文，Section 5.1）。

实验环境为 Ubuntu 22.04 ARM64、8 CPU cores、16 GB RAM。Transaction analyzers 将搜索空间从全量历史交易缩小为 2,685 个 EOA-targeted suspected contracts、27,633 个 CA-targeted suspected contracts 和 5,641 个 composite suspected contracts（来源：Table 3；正文，Section 5.1）。

最终检测结果为 793 个 EOA-targeted malicious contracts、124 个 CA-targeted malicious contracts 和 7 个 composite malicious contracts，总损失 2,362,848.76 USD。EOA-targeted attacks 出现在全部七条链上；CA-targeted attacks 仅在 Polygon、Binance Smart Chain 和 Base 上被观察到；composite attacks 当前只在 Binance 上识别出 7 个 malicious contracts（来源：Table 4；正文，Section 5.1）。

有效性方面，作者人工验证全部 924 个 detected malicious contracts，由两名作者独立审查，分歧由第三人裁决；并从每类 transaction analyzer 的 suspected sets 中随机抽样 500 个候选进行人工 decompilation 与分析，确认的 malicious cases 已包含在最终 924 个中（来源：正文，Section 5.1）。性能方面，contract analyzers 分析三类 suspected contracts 总耗时 8,023.35 秒，平均每个 contract 0.22 秒；若不使用 transaction analyzers，直接对原始数据中潜在 1,383M candidates 做 code-level analysis，估计需要 304,421,834 秒，即约 3,523 天（来源：正文，Section 5.1）。

作者还报告了 top 10 most widely used malicious SAs，其中若干 previously unknown cases 在作者预警 15 天后被其他安全公司复核，说明该方法早于公开响应发现了 zero-day attackers（来源：正文，Section 5.1）。

### 5.2 Data Analysis of Real-world Risks

在 Smart Accounts abuse 方面，作者发现 793 个 EOA-targeted malicious authorized contracts 来自 2,685 个 unique SAs，约 30% authorized contracts 受 adversaries 控制。这些 malicious contracts 关联 2,322,548 笔 EIP-7702 authorization transactions，占全部 3,664,166 笔 authorization transactions 的 63%（来源：正文，Section 5.2）。在每条链 top 30 most authorized contracts 中，平均超过 12 个被识别为 malicious；Binance、Polygon 和 Base 的 top-ranked EIP-7702 upgrade contracts 均为 malicious contracts（来源：Figure 10）。

在攻击者行为方面，作者观察到若干 adversary-controlled EOAs 自行 authorize malicious contracts 的交易，推测可能是 proof-of-concept 或早期测试行为，说明 EIP-7702 exploitation 仍处于探索阶段（来源：正文，Section 5.2）。

在 evasion 方面，作者对 suspected bytecode dataset 中 35,959 个 contracts 全部成功恢复 IR，并从 92.7% contracts 中恢复 public function selector information；剩余 7.3% 多为 short bytecodes 或 proxy contracts。作者未发现攻击者系统性使用 code obfuscation。进一步检查 `CREATE` 与 `DELEGATECALL` 后，发现 30 个 SA 涉及 `CREATE`、148 个涉及 `DELEGATECALL`，但人工检查显示多为创建 sub-wallets 等 benign operations（来源：正文，Section 5.2）。作者还从 decompiled contracts 中识别到 69 个 malicious SAs 的 function names 含有 `attack`、`steal`、`hack`、`sweep`、`drain`、`exploit`、`pwn` 等显式恶意关键词（来源：正文，Section 5.2）。

不过，部分 CA-targeted attackers 会在攻击完成后把 SA rebind 到 benign contracts，使当前链上授权状态看起来正常。作者因此强调检测必须分析完整 authorization history，而不能只看当前 delegated address（来源：Figure 11；正文，Section 5.2）。

在 potential victim smart contracts 方面，作者分析 Ethereum source code dataset，发现 16,993 个 insecure `tx.origin` checks，分布在 15,020 个 unique contracts 中。进一步看 flashloan-defense style 的 `msg.sender == tx.origin`，有 8,254 个 contracts 使用这种失效防御模式；其中 967 个 active contracts 当前涉及 10,140,000 USD 风险资产（来源：正文，Section 5.2）。

在 delegated addresses 风险方面，作者发现 500 个 non-zero delegated addresses 没有 deployed code。这些地址可能是其他 EOAs，也可能是预计算的 CREATE2 contract addresses；后一种情况下，攻击者可先诱导 victim authorize 一个尚未部署 code 的地址，再之后部署任意 code，使 SA 行为在 delegated address 不变的情况下发生根本变化（来源：正文，Section 5.2）。

作者还发现一些 EIP-7702-upgraded EOAs delegate 到不适合 SA upgrade 的 legacy wallet contracts。例如 `InsecureWallet` 在 constructor 中设置 `owner = msg.sender`，但 SA attach 时 constructor 不会重新执行，导致 owner 保持 `address(0)`，任何人都可能调用 public `setOwner()` 抢占 ownership（来源：Figure 12；正文，Section 5.2）。

## 6. Related Works

作者将相关工作分为 blockchain ecosystem empirical studies 与 smart contract vulnerability detection tools。前者包括 TXSPECTOR、DApp attack 大规模研究、gas-based DoS 分析和漏洞检测工具评估等，这些研究关注 Ethereum 交易攻击、DApp exploit 和工具准确性，但没有系统研究 EIP-7702 SAs 的安全风险（来源：正文，Section 6）。

在检测工具方面，作者讨论 Oyente、Securify、VeriSmart、ContractFuzzer、Slither、DefectChecker、Gigahorse、MadMax、Clockwork Finance、SODA 等。本文与这些工作的区别在于，它不是通用 smart contract vulnerability detector，而是围绕 EIP-7702 引入的 SA trust-boundary changes，结合 transaction history、bytecode decompilation 与 cross-contract static rules 来检测真实 SA-based attacks（来源：正文，Section 6）。

## 7. Conclusion and Future Work

本文完成了 EIP-7702-enabled Smart Accounts 风险的首个综合实证分析，系统定义 EOA-targeted、CA-targeted 和 composite attacks，并通过跨链检测发现 924 个 malicious smart contracts，其中包括 previously unknown zero-day attacks。作者总结认为，EIP-7702 的 programmability 已经成为新攻击面，造成超过 2 million USD 损失，并使超过 10 million USD 资产处于风险中（来源：正文，Section 7）。

未来方向包括研究新的 SA-based attack strategies，将 static analysis 与 machine learning 结合以提升检测能力，以及把检测能力转化为 practical tools，例如 blockchain explorer integrated plugins，从而提高 SA ecosystem 的安全性（来源：正文，Section 7）。

## Ethical Considerations

作者说明研究只使用公开 transaction data 与 smart contract bytecode，并在发布数据时移除 victim information、清理 code snippets 中的 addresses 和 identifiers，只公开有助于公共安全的 hacker contracts。对于 vulnerable contracts，作者不公开原始 source code dataset，并对 victim addresses 做 hashing，以避免攻击者利用论文定位真实受害者（来源：正文，Ethical Considerations）。

作者还指出，虽然 vulnerable contracts 理论上可从公开来源重建，但由于 explorers 不支持批量下载与大规模代码搜索，实际重建难度很高；其 source code dataset 是通过一年多持续脚本监测 verified contracts 构建的。因此，论文在透明性与责任披露之间采取了保守策略（来源：正文，Ethical Considerations）。

## Open Science

作者公开了 dataset 和 detection code，并提供 README 用于复现实验，链接为 Zenodo record `17895541`（来源：正文，Open Science）。