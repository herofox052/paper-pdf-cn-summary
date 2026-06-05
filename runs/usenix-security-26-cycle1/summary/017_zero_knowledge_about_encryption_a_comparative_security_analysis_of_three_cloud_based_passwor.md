## 总体概括

这篇文章的大致领域是 cloud-based password managers 的端到端加密安全分析，特别是厂商常称的 Zero Knowledge Encryption。它要解决的问题是：在 server fully malicious 的威胁模型下，Bitwarden、LastPass 和 Dashlane 的加密 vault 是否仍能保持 confidentiality、integrity、secure sharing 和 account recovery 安全性。

研究动机是这些 password managers 存储极高敏感度的密码数据，且三家厂商合计声称超过 60 million users、约 23% market share；Bitwarden 声称 10 million users，Dashlane 声称 19 million users 和 24,000 business customers，LastPass 声称 33 million users 和 100,000 business customers（来源：正文，Section 1）。作者认为厂商的 Zero Knowledge Encryption/E2EE 表述会让用户合理期待即使 server compromised 或 malicious，vault 内容也不会泄露。

作者的核心方法是按照 “Cryptography in the Wild” attack-oriented methodology，阅读 white papers、client/server code，建立 cryptographic pseudo-code models，结合 malicious server 模型寻找攻击，并为所有攻击实现 Proof of Concept。论文对 Bitwarden、LastPass、Dashlane 分别提出 12、7、6 个攻击；多数攻击可恢复密码或导致 vault confidentiality/integrity 破坏（来源：Abstract；Table 1）。

重要成果包括：攻击被归为 key escrow、item-level vault encryption、sharing、backwards compatibility 四类；根因包括 lack of public key authentication、lack of authenticated encryption、lack of key separation、unauthenticated metadata/settings、legacy CBC support、错误假设 public-key ciphertext 具有 origin authentication 等（来源：Table 1；正文，Section 4）。作者已向三家厂商披露，部分修复正在进行或已完成（来源：Appendix A）。

## 1. Introduction

本文指出，password managers 把用户的许多密码收敛为一个由 master password 保护的 encrypted vault；cloud-based password managers 进一步把 encrypted vault 存储在 provider server 上。厂商常用 Zero Knowledge Encryption 描述这种设计，但该术语在这里并非 interactive zero-knowledge proofs 的严格含义，而是暗示 server 无法了解 vault plaintext。

作者提出应采用 malicious server threat model：server 可以任意偏离协议。理由包括厂商宣传暗示 compromised servers 仍无法窃取数据、password manager servers 是高价值攻击目标、以及 messaging/cloud storage 等相邻 E2EE 领域已把 malicious-server security 视为标准。作者把合理安全期待定义为：vault data confidentiality、vault data and metadata integrity、secure sharing and account recovery；更高级目标如 vault indistinguishability、oblivious client operations、device privacy 被明确列为本文范围之外。

论文结果概览显示，Bitwarden、LastPass、Dashlane 分别有 12、7、6 个攻击；攻击严重性从 targeted vault integrity violation 到 compromise all vaults associated with an organisation 不等，多数攻击允许 password recovery（来源：Abstract；Table 1）。Table 1 还列出每个攻击的交互条件，例如 join、login、sync、open、rotation、dialog，并给出对应缓解方向。

## 2. Threat Model

作者首先排除“给用户下发恶意客户端并直接回传 master password”这一 trivial attack，因为这类攻击更容易通过 signed software、code audits 或 vendor misconduct evidence 被发现。本文关注的是 honest client 与 fully malicious server 交互时，server 通过返回恶意 key material、metadata、settings、vault entries 或 legacy payload 来破坏安全。

攻击需要的 client interaction 被作为资源衡量。许多攻击只需要用户或客户端的常规行为，例如 login、open vault、periodic synchronization；另一些需要 key rotation、joining an organisation、sharing credentials 或点击 misleading dialog。每个攻击所需交互在 Table 1 中列出（来源：Table 1；正文，Section 2）。

## 3. The Password Managers

### 3.1 Bitwarden

Bitwarden 的 key hierarchy 以 master password 和 email 为根，通过 PBKDF2 或 Argon2id 得到 32-byte master key，随后经 HKDF-Expand 生成 extended master key；随机 64-byte user key 保护 vault data，并可进一步保护 per-item keys。Bitwarden 还生成 2048-bit RSA keypair，用于 organisation/account recovery 场景（来源：Figure 1；正文，Section 3.1）。

Bitwarden 使用 AES-CBC-HMAC 做 authenticated encryption，但为 backwards compatibility，如果缺少 “mac” key part，client 会退回 AES-CBC。2024.2.0 起新 items 使用 per-item keys；旧 items 不自动迁移，仍直接由 user key 加密（来源：正文，Section 3.1）。

Organisation sharing 中，organisation symmetric key `korg` 被加密给成员 public key；organisation RSA keypair 还服务 account recovery。organisation metadata 和 policies 等存于 server，部分未加密或未认证，这为后续 key escrow 和 organisation attacks 提供入口（来源：Figure 1；正文，Section 3.1）。

### 3.2 LastPass

LastPass 用 master password 和 email 通过 PBKDF2 派生 32-byte user key，默认 KDF iteration count 为 600,000；认证还会再执行一次 PBKDF2。vault items 直接用 user key 和 AES-CBC 加密，缺少 integrity protection。用户 RSA secret key 也用 AES-CBC 加密后存于 server（来源：Figure 1；正文，Section 3.2）。

LastPass 的 sharing 通过 shared folders 实现：shared folder key 加密 shared folder 内 items，并用 recipient public keys 包装该 key。由于 public keys 从 server 获取且未认证，后续 sharing attack 可替换 recipient key（来源：正文，Section 3.2）。

### 3.3 Dashlane

Dashlane 把 vault 维护为 transactional database。每个 transaction 可 create、modify 或 delete item；transaction type 和 timestamp 是 unencrypted metadata，transaction content 是 compressed XML 后再加密。payload string 指定 KDF、KDF parameters、cipher、cipher mode；默认使用 AES-256-CBC with HMAC，并支持 PBKDF2、Argon2d、noderivation 等配置（来源：Figure 1；正文，Section 3.3）。

Dashlane 也使用 2048-bit RSA keypair 做 sharing。作者说明 Dashlane 可用源码有限，部分描述基于 reverse engineering，但 PoCs 验证了与攻击相关的功能（来源：正文，Section 3.3）。

## 4. Attacks

作者把攻击分为四类：Key Escrow Attacks、Item-Level Vault Encryption、Sharing、Backwards Compatibility。所有攻击均假设 adversary controls the server；PoCs 主要测试 Bitwarden web client、LastPass browser extension、Dashlane browser extension，但多数问题是 design-level issues（来源：正文，Section 4）。

### 4.1 Key Escrow Attacks

这一类攻击针对 account recovery、admin password reset、SSO/key escrow 等功能。由于这些机制本质上允许某些 party 恢复或包装 user key，一旦 public keys 或 escrow metadata 未认证，malicious server 可以把 escrow target 替换成自己控制的 key，从而恢复 vault key。

#### 4.1.1 Bitwarden

BW01 Malicious Auto-Enrolment：用户加入任意 organisation 时，server 可把 account recovery policy 改为 auto-enrolment，并把 organisation public key 替换为 adversary key；client 随后把 user key 加密给 adversary public key。结果是 adversary 获得 user key，可读写目标用户全部 vault data；只需用户 join 任意 organisation（来源：Table 1；正文，Section 4.1.1）。如果被攻陷用户所在 organisation 启用 recovery，攻击还可能通过 organisation private key 影响其他成员，呈 worm-like propagation（来源：正文，Section 4.1.1）。

BW02 Malicious Key Rotation：用户 rotate encryption keys 时，client 从 server sync organisation public key 并重建 recovery ciphertext；server 可替换 public key 并让新 user key 被加密给 adversary。结果同样是 full vault compromise；交互条件是用户执行 key rotation（来源：Table 1；正文，Section 4.1.1）。

BW03 Malicious KC Conversion 在 conference paper 中只简述为 Bitwarden Key Connector feature 相关攻击，细节放在 full version；Table 1 标明其影响为 full vault compromise，条件为一次 misleading dialog（来源：Table 1；正文，Section 4.1.1）。

#### 4.1.2 LastPass

LP01 Malicious Password Reset：LastPass enterprise/team 的 master password reset 会让 client 获取 admin public keys 并把 user key 加密给 admins。由于 admin public keys 未认证，malicious server 可注入自己的 public key，获得 `ku`，进而读写目标用户全部 vault data。虽然理论上应限于启用 password reset 的 teams，但作者发现 browser extension 每次 login 都会查询 admin keys 并发送 recovery ciphertexts；攻击条件是用户登录 LastPass browser extension（来源：Table 1；正文，Section 4.1.2）。

### 4.2 Item-Level Vault Encryption

作者指出这些系统没有把 vault 当作单一 monolithic cryptographic object，而是独立加密 items、fields、settings，并混合未加密或未认证 metadata。这提高同步效率，但如果缺少 vault-level integrity、key separation 或 authenticated data，会允许 swap、delete、replay、metadata modification，甚至进一步泄露密码。

#### 4.2.1 Bitwarden

BW05 Item Field Swapping：Bitwarden item 的字段分别加密，但 ciphertext 未绑定到具体 field 或 item。server 可在同一 item 内交换 name/password/username/URL 等字段；对未使用 per-item keys 的旧 items，还可跨 items 交换或合成新 item。该攻击无额外交互，直接破坏 vault integrity（来源：Table 1；正文，Section 4.2.1）。

BW06 Icon URL Item Decryption：client 会解密 URL field 并向 icon server 请求 domain/top-level domain。server 可先用 BW05 把 password 或 username ciphertext 放到 URL field，使 client 把敏感 plaintext 当作 URL 处理并泄露部分内容。该攻击可恢复 selected target ciphertexts，要求用户打开包含未使用 per-item keys 的 items；2024 年 7 月加入的 URL checksum 只保护新 items，且要求 item 有 per-item key（来源：Table 1；正文，Section 4.2.1）。

BW07 Remove KDF Iterations：Bitwarden 的 KDF settings 未加密且未认证，server 可在用户 login 时把 PBKDF2 iteration count 降到 1。示例中默认 600,000+1 次 PBKDF2 被降到 2 次，offline brute-force speed-up 约 300,000x；攻击条件是用户登录（来源：Table 1；正文，Section 4.2.1）。

BW04 Unprotected Item Metadata 在 conference paper 中细节 deferred to full version；Table 1 标明其可读取和修改 metadata，根因为 lack of authenticated encryption（来源：Table 1；正文，Section 4.2）。

#### 4.2.2 LastPass

LP02 Item Field Swapping：LastPass item fields 同样未通过 associated data 绑定到字段，server 可在 item 内或 items 间交换 ciphertexts，或合并字段创建新 items，破坏 integrity（来源：Table 1；正文，Section 4.2.2）。

LP03 Icon URL Item Decryption：server 可把 username/password ciphertext 放入 URL field，client 打开 modified vault 时会向 LastPass icon server 请求该 URL，从而泄露 plaintext。与 Bitwarden 不同，LastPass 没有额外 plaintext 格式限制；攻击可恢复 selected target fields，条件是 client opens modified vault（来源：Table 1；正文，Section 4.2.2）。

LP04 Remove KDF Iterations：LastPass KDF parameters 未加密且未认证，默认 PBKDF2 600,000+1 iterations 可被降为 3 次，带来约 200,000x brute-force speed-up；攻击条件是用户登录（来源：Table 1；正文，Section 4.2.2）。

LP05 Malleable Vault 和 LP06 Unprotected Item Metadata 细节 deferred to full version；Table 1 标明 LastPass 缺少 authenticated encryption 导致 vault integrity loss、metadata 可读写（来源：Table 1；正文，Section 4.2）。

#### 4.2.3 Dashlane

DL01 Transaction Replay：Dashlane transaction key 不唯一依赖于具体 transaction；对于共享相同 parameters 的 transactions，server 可 duplicate、reorder 或 drop transactions，而 client 无法检测。这直接破坏 vault integrity，并作为后续 backwards compatibility attacks 的 building block（来源：Table 1；正文，Section 4.2.3）。

### 4.3 Sharing

Sharing attacks 的共同根因是 public key authentication 缺失。LastPass 和 Dashlane 的影响主要限于 shared items；Bitwarden organisation 机制影响更广，还能支撑 key escrow attacks（来源：正文，Section 4.3）。

#### 4.3.1 Bitwarden

BW08 Organisation Injection：server 知道用户 public key，可创建 organisation 并把 chosen organisation symmetric key 加密给目标用户；client 下一次 sync 会静默接受新 organisation。影响是把 arbitrary organisation items 注入用户 vault，可用于 framing，也可支撑 BW03/BW09；条件是一次 sync（来源：Table 1；正文，Section 4.3.1）。

BW09 Organisation Overwrite：用户创建 organisation 后，client 会 sync 最新 organisation data；server 可替换 encrypted symmetric key 和 organisation data，使 creator 接受 adversary-controlled organisation key。影响是 adversary 可读写新建 organisation 的全部 items；条件是用户创建 organisation（来源：Table 1；正文，Section 4.3.1）。

#### 4.3.2 LastPass

LP07 Sharing Key Overwrite：用户共享 item 时，server 返回 adversary-controlled recipient RSA public key。由于 UI 不支持 fingerprint verification，也没有 key transparency，client 无法区分恶意 key 与真实 recipient key。结果是 adversary 可读写 shared folder 中所有 items；条件是用户向任意 recipient 共享 item（来源：Table 1；正文，Section 4.3.2）。

#### 4.3.3 Dashlane

DL02 Sharing Key Overwrite：Dashlane sharing 也从 server 获取 recipient public keys 且不认证。server 可替换为 adversary public key，使 sharing key `kshr` 被加密给 adversary，从而读写所有 shared items；条件是用户向任意 recipient 共享 item（来源：Table 1；正文，Section 4.3.3）。

### 4.4 Backwards Compatibility

这一类攻击利用 Bitwarden 和 Dashlane 为支持旧 vault/client 而保留的 legacy cryptography。虽然新客户端默认使用现代加密，但 malicious server 可触发 legacy code paths，把安全性降级到最弱 supported algorithm，例如 AES-CBC without integrity（来源：正文，Section 4.4）。

#### 4.4.1 Bitwarden

Bitwarden 当前默认用 AES-CBC-HMAC，但 ciphertext 带未受保护的 encryption type；旧格式支持 AES-CBC without HMAC。旧 key hierarchy 兼容逻辑还允许 client 在缺少 user key/private key ciphertext 时生成新 RSA keypair 并用 master key 加密 secret key（来源：正文，Section 4.4.1）。

BWb1 Known Plaintext Oracle Gadget：server 可让 login response 中 `cu` 和 private RSA key ciphertext 为空，迫使 client 生成 RSA keypair 并用 `km` 对 secret key 做 AES-CBC 加密；由于 secret key encoding 包含 public key，adversary 获得 5-block known plaintext-ciphertext pair（来源：正文，Section 4.4.1）。

BW11 User Key Overwriting：利用 BWb1 和 CBC bit-flipping，server 伪造 user key ciphertext，让 client 解出 adversary 已知 encryption-key part 的 `ku`。影响是后续加密 items 的 confidentiality 丧失，但 integrity 仍保留；攻击需要两次 login，第一次会失败并进入 migration page，后续 login 完成攻击（来源：Table 1；正文，Section 4.4.1）。

BW12 Downgrade to Legacy：server 进一步伪造短 ciphertext，使 client 解析出缺少 MAC part 的 user key，后续加密退回 CBC-only。影响是新加密 items 的 integrity 被破坏，并可进一步通过 padding oracle 完整破坏 vault confidentiality；Bitwarden developers acknowledged feasibility，但作者未为最后一步开发 PoC（来源：Table 1；正文，Section 4.4.1）。

BW10 Disable Per-Item Keys 细节 deferred to full version；Table 1 标明其可 downgrade key hierarchy，根因为 lack of authenticated encryption/authenticated data（来源：Table 1）。

#### 4.4.2 Dashlane

Dashlane transaction payload 支持 KWC3 legacy format 和 Flexible format。作者发现 Flexible payload 中仍接受 CBC-only encryption mode 且不触发 migration，从而支持 padding oracle 和 injection gadgets（来源：正文，Section 4.4.2）。

DLb1/DLb2 是 padding oracle/decryption 与 encryption gadget；未优化速度约为每个 block 14 days。DL03 Item Injection 使用 DLb2 伪造 arbitrary transactions；Table 1 标明 DL03 导致 vault integrity loss，交互为 104 syncs（来源：Table 1；正文，Section 4.4.2）。

DL04 Remove KDF Iterations：结合 DL01 删除 settings transaction，再用 DL03 伪造新的 Setting transaction，可把 PBKDF2 iterations 从默认 200,000 降到 1，获得约 200,000x brute-force speed-up；条件是执行 DL01 和 DL03（来源：Table 1；正文，Section 4.4.2）。

DL05 CBC-Only Downgrade：同样通过伪造 settings，让后续 transactions 使用 CBC-only mode；之后每个 transaction 可通过 DLb1 解密。作者 PoC 中伪造最小 9-block Setting transaction，正常速度估计超过 126 days，适合 targeted attack（来源：Table 1；正文，Section 4.4.2）。

DL06 Lucky 64 细节 deferred to full version；Table 1 标明其影响为 no brute-force protection，交互为 104 syncs（来源：Table 1）。

## 5. Mitigations

作者把缓解措施归纳为 authenticated encryption (AE)、key separation (KS)、plaintext/authenticated data authentication (AD)、public key authentication (PKA)、ciphertext authentication/signcryption (SC)。Table 1 为每个攻击映射了主要缓解措施（来源：Table 1；正文，Section 5）。

### 5.1 Immediate Remediations

AE：禁用 legacy non-integrity encryption 可缓解 Bitwarden BWb1/BW11/BW12 和 Dashlane DLb1/DLb2/DL03/DL05/DL06；LastPass 需要从零引入 AE，以修复 AES-CBC 缺少完整性保护造成的多类问题（来源：正文，Section 5.1）。

KS：每个 item、field 使用上下文绑定的独立 key，可防止 field swapping、icon URL decryption 等问题。Bitwarden per-item keys 是起点，但应 mandatory 并扩展到 field level；LastPass 需要在 vault 内引入 key separation；Dashlane 可让每个 transaction 由 unique transaction identifier 派生不同 key（来源：正文，Section 5.1）。

AD：不能加密的 metadata/settings 至少应作为 authenticated data 保护，特别是 KDF parameters、server version、metadata fields；这可缓解 KDF iteration removal、metadata malleability 和 per-item-key downgrade 等问题（来源：正文，Section 5.1）。

PKA 与 SC：public keys 应通过 out-of-band verification、TOFU、PKI 或类似机制认证；public-key ciphertext 还需要 sender authentication，例如 signcryption。这样可缓解 sharing key overwrite、organisation overwrite、malicious auto-enrolment、password reset 等 public-key substitution attacks（来源：正文，Section 5.1）。

### 5.2 Future Designs and Limitations

作者提出一个高层安全设计路线：从 master password 经 PBKDF 得到根 key，再用标准 KDF 派生独立 symmetric keys；vault data 用 modern AEAD 加密；必要 metadata 作为 authenticated-only additional data；public-key cryptography 仅用于 sharing 等必要场景，并配合 certificates/signatures/signcryption。

作者强调这些 mitigations 只覆盖已发现攻击，不能证明没有其他漏洞。要获得 provable security，需要先形式化 malicious server 下 password manager 的安全目标，再基于 formal models and proofs 设计系统；这超出本文范围（来源：正文，Section 5.2）。

## 6. Discussion

作者认为 password managers 有沉重的 legacy burden：LastPass 2008 年发布，Dashlane 2012 年、Bitwarden 2016 年发布；早期设计受较低 cryptographic standards 影响，缺少 integrity protection 和 principled design。为 backwards compatibility 保留旧格式导致攻击面长期存在（来源：正文，Section 6）。

论文还指出 password managers 表面上像“password-derived key + encryption”的简单系统，但实际上已包含 key synchronization、recovery、rotation、sharing、migration 等复杂协议，复杂度接近 E2EE cloud storage。由于缺少类似 TLS/Signal 的 gold standard 或精确定义的 security notions，这类系统长期缺少深入 cryptographic review（来源：正文，Section 6）。

关于 integrity in motion，作者认为 monolithic AE vault 不利于增量同步；更可行路线是 clean key separation，同时用 Merkle tree 等技术认证 vault structure。但 complete rollback prevention 仍困难，因为 password managers 通常要求用户只凭 master password 就能在 stateless client 上访问 vault（来源：正文，Section 6）。

关于 sharing 和 key escrow，作者强调 public key substitution 是基础性老问题，PKI/TOFU/Verified Key Directories 等机制不可回避；同时 public-key encryption 本身不提供 origin authentication，因此需要 signcryption 或 signatures。对 account recovery，可考虑 HSM-backed key recovery，类似 Signal、WhatsApp、Apple Advanced Data Protection 中的部分设计方向（来源：正文，Section 6）。

## 7. Conclusions

论文结论是：malicious server 是 cloud-based password managers 的正确威胁模型，因为厂商宣传和现代 E2EE 标准都会让用户形成这种安全期待。在该模型下，三家合计超过 60 million users 的 popular password managers 被证明存在大量严重漏洞（来源：正文，Section 7）。

作者强调这些漏洞多数技术上并不深奥，却在多年 password manager 研究和多次产品 audit 后仍未被发现，说明该领域需要理论化安全定义、formal analysis、以及与实际产品功能相容的 modern cryptographic design。论文也通过 coordinated disclosure 推动厂商修复，从而提升受影响用户的实际安全性（来源：正文，Section 7；Appendix A）。

## A. Ethical Considerations

作者采用 coordinated vulnerability disclosure。披露时间为：Bitwarden 2025-01-27，LastPass 2025-06-04，Dashlane 2025-08-29；共同公开披露日期约定为 2026-02-14（来源：Appendix A）。

截至写作时，Bitwarden 已处理 BW01、BW03、BW11、BW12，把 BW07 的 minimum KDF iteration count 提高到 5000，并规划移除 CBC-only encryption、强制 per-item keys、修改 vault format 以提供 integrity；LastPass 已处理 LP03；Dashlane 已通过禁止 Flexible payload 中 CBC-only mode 缓解 DL03、DL04、DL05、DL06，但不计划修复 DL01 和 DL02（来源：Appendix A）。

作者权衡了 vendor reputation、用户风险、其他 password manager vendors 的潜在影响和社会收益，认为公开研究有助于提高行业安全基线，同时通过 90-day disclosure、厂商协作和延迟公开 PoCs 降低危害（来源：Appendix A）。

## B. Open Science

论文 artifact 包括所有攻击的 proof-of-concept code。由于部分攻击仍需较长期修复，作者没有在 embargo 结束前公开 PoCs，但向 program committee 按需提供。作者计划在 2026-02-14 共同公开披露日期后，公开已缓解攻击的 PoCs，位置为 Zenodo DOI `10.5281/zenodo.17977565`（来源：Appendix B）。

## C. Justification of the Threat Model

Appendix C 进一步论证 malicious server model 的合理性。第一，passwords 是高价值数据，password manager servers 集中存储大量密码，是 nation-state-level adversaries、supply-chain attacks、spear-phishing 等高级攻击的合理目标；LastPass 曾在 2015、2022 发生 breach，并在 2021 有 serious security incident（来源：Appendix C）。

第二，messaging systems 和 E2EE cloud storage 已默认把 malicious server 作为端到端加密语义的一部分，password managers 使用 Zero Knowledge Encryption/E2EE 术语时也应承载类似含义。第三，只有在强威胁模型下分析，才能明确 password managers 能抵御什么、不能抵御什么，并推动类似 E2EE cloud storage 的 formal models and security proofs（来源：Appendix C）。