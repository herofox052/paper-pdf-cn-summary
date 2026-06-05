## 总体概括

这篇文章的大致领域是 autonomous vehicle / cyber-physical control systems 的安全，重点关注低层 classical feedback controllers（PID、LQR）中的 data-poisoning backdoor。

它要解决的问题是：已有 backdoor attack 主要针对 DL perception 或 DRL planning，而论文认为 AV stack 的 low-level control layer 也可能因为使用数据驱动调参而被投毒，形成只有在特定物理触发信号下才显现的隐藏漏洞。

研究动机是：PID 和 LQR 虽然参数少、结构透明、广泛用于 safety-critical systems，但其参数常由 operational trajectories 调优得到；如果攻击者能污染这些 trajectories，就可能让控制器在正常测试中表现良好，却在遇到特定 dynamic physical trigger 时放大扰动并导致 crash 或 lane invasion。

作者的核心方法是 BADControl：offline 阶段通过 constrained optimization 修改轨迹数据，使调参后的控制器在目标频率处具有更高 frequency response / H∞ norm；online 阶段攻击者通过物理环境注入近似 sinusoidal trigger，例如 ACC 中前车加减速 maneuver，或 LKC 中路面 patches 造成感知误差振荡。

重要成果包括：在 ACC 中 BADControl 可使 backdoored PID/LQR controller 在高攻击加速度范围达到 100% ASR，而 clean controller 为 0%；在 LKC 中 backdoored PID 和 LQR 的 ER 分别为 61.99% 和 43.03%，clean controller 为 0%（来源：Table 2, Table 3）。论文还展示了物理 robot 实验中 0.5 m/s 和 0.75 m/s attacker velocity change 下 100% ASR，no-backdoor 为 0%（来源：Table 5）。防御方面，regularization 对 PID 有效但对 ACC-LQR 无效；robust optimization 使用 matrix S-lemma 将无限约束转化为 tractable LMI，并给出 H∞ 上界保证（来源：Table 6，正文 Section 9）。

## 1. Introduction

论文指出，data-driven methods 已经广泛进入 AV 的 perception、planning 和 control stack。已有 adversarial ML 工作显示，perception models 可被 physical patches 误导，DRL planning agents 可被 trigger 激活恶意策略，但 low-level classical controllers 尚未被系统研究。

BADControl 被定义为针对 control systems 的 backdoor attack。攻击分 offline poisoning 和 online triggering 两阶段：offline 修改用于 controller tuning 的数据；online 通过物理环境信号触发。与 DL/DRL backdoor 不同，BADControl 的 trigger 是 time-series / dynamic physical attack，例如 ACC 中攻击车按特定频率加减速，或 LKC 中路面 patches 导致 perception 输入周期性偏移。

论文声称主要贡献包括：首次形式化并实现针对 PID/LQR low-level controllers 的 backdoor；提出 dynamic physical trigger；在 ACC 和 LKC 中验证攻击；提出 regularization 和 robust optimization 两类防御。实验中 ACC 达到 100% crash rate，LKC 使车辆 62% 侵入对向车道，而无 backdoor 时两者均为 0%；Acero falsification framework 在 30 trials 中只找到一个 crash，显示隐蔽性（来源：Abstract，Section 1）。

## 2. Background and Related Work

### 2.1 Control Systems

论文介绍 AV stack 的三层结构：perception、prediction & planning、control。control layer 将 planning setpoints 转换为 throttle、braking、steering 等 actuator commands。

PID 和 LQR 是本文目标控制器。PID 根据 error、integral、derivative 调整控制输出；LQR 通过最小化 quadratic cost 选择控制输入。ACC 中 PID/LQR 都根据 inter-vehicle distance 调整 acceleration/deceleration，LQR 还使用 relative velocity、vehicle acceleration、integral distance error；LKC 中 PID 使用相对 lane center 的 position 调整 steering，LQR 还使用相对 lane center 的 angle（来源：Table 1）。

### 2.2 Backdoor Attacks

论文回顾 backdoor attack 的典型形式：训练阶段通过 data poisoning 植入隐藏漏洞，测试阶段由特定 trigger 激活。在 AV 中，已有攻击覆盖 perception 的 road patches、LiDAR/environmental triggers，以及 RL planning agents 的 state/action trigger。

作者强调，这些工作主要覆盖 perception layer 和 prediction/planning layer，而本文关注 Figure 1 所示 AV stack 中的 low-level control layer。防御分类上，论文采用 training-time defenses，包括修改 controller tuning objective 或提高对 poisoned data 的鲁棒性。

## 3. Problem Statement and Motivation

论文将 AV 建模为离散时间 physical process：状态为 `x_k`，perception 输出 observation `y_k`，controller 输出 action `u_k`，外部环境 disturbance 为 `d_k`。controller `κ` 接收 sensor measurements 和 planning setpoints，使 `y_k` 跟踪 `r_k`。

关键观察是：PID 和 LQR 的参数可由 trajectories `(U, Y)` 估计得到。因此，如果攻击者污染控制输入/输出轨迹，就可改变调参结果，使 controller 带有 latent backdoor。Figure 2 用 ACC 场景说明：clean controller 会对前车加减速 maneuver 正常响应，而 backdoored controller 会在同一 maneuver 下出现隐藏动态并导致追尾（来源：Figure 2）。

## 4. Design Requirements and Challenges

论文提出三个挑战。C1 是缺少清晰 attack objective：控制器不像 classifier 有 accuracy，也不像 RL 有 reward，直接最大化 tracking error 会让攻击过于明显。因此攻击目标应是更深层的 physical property，例如 frequency response。

C2 是保持 stealth：PID/LQR 参数少，异常参数更容易被发现；poisoned controller 必须在正常工况下保持 nominal performance，只在 trigger 出现时失效。

C3 是设计动态且物理可实现的 trigger：control backdoor 需要 time-series input，而不是静态 pixel pattern。ACC 示例中，攻击车通过固定频率加减速产生 sinusoidal signal；这种 dynamic physical trigger 是本文区别于传统 DL backdoor 的核心设计。

## 5. Threat Model

BADControl 使用两阶段 threat model（来源：Figure 3）。offline 阶段，攻击者向 trajectories 添加扰动 `Δ=(ΔU, ΔY)`，得到 poisoned dataset `(U+ΔU, Y+ΔY)`。论文给出的现实路径包括 supply chain attack：攻击 data loggers、test fleet 数据收集硬件，或污染第三方数据供应商/共享仓库。

online 阶段，攻击者修改目标车辆的 physical environment。对于 ACC，这可表现为附近车辆的 adversarial maneuver；对于 LKC，这可表现为路面 patches 或 lane marking manipulation。攻击目标有两个：无 trigger 时保持 stealth；trigger 出现时使系统进入 unsafe state。

## 6. BADControl

BADControl 的核心思想是让 poisoned controller 在特定频率处放大输入扰动。作者选择 frequency response / H∞ norm 作为攻击目标，因为它既是 closed-loop behavior 的物理属性，又可由 adversary 在运行时通过特定频率信号激活。

论文在线性化系统上定义 transfer function `Gκ(e^{jω})`，并用 `||Gκ||∞ = supω σmax(Gκ(e^{jω}))` 表示所有频率上的 worst-case gain。攻击者通过最大化该值，在 `ω_attack` 附近植入 frequency-selective resonance；正常输入下 controller 仍接近 clean controller，但 trigger 出现时扰动被异常放大（来源：正文，Section 6）。

### 6.1 Backdoor Embedding (Offline Phase)

offline poisoning 被形式化为 constrained optimization。攻击者最大化 `F(K(Y+ΔY,U+ΔU))`，其中 `K` 是 controller tuning algorithm，`F` 是 H∞ norm；同时约束扰动幅度、闭环稳定性和投毒比例。

#### 6.1.1 Attack Constraints

论文设置三类约束。第一，poisoning size constraint：`||Δ||max ≤ ε`，即每个数据点的扰动在 `[-ε, ε]` 内。第二，stability constraint：closed-loop matrix `Acl` 的 spectral radius 满足 `ρ(Acl)<1`，即 Schur stability。第三，trajectory subset constraint：只污染比例为 `α` 的数据点，避免大规模修改改变轨迹统计特征（来源：正文，Section 6.1.1）。

#### 6.1.2 Optimization Objective to Create the Backdoor

论文使用 projected gradient ascent 近似求解该 constrained bi-level optimization（来源：Algorithm 1）。难点有两个：目标函数依赖 controller design algorithm `K`，梯度计算复杂；可行域包含 stability constraint 和 cardinality constraint，投影困难。

对 PID，因 tuning 可写成 regularized least-squares，梯度可直接或用 automatic differentiation 计算。对 LQR，tuning 是 semidefinite program，作者使用 implicit differentiation 处理 SDP 的 KKT conditions，避免大量数值差分调用。Table 4 显示 implicit differentiation 明显更快：ACC 为 9.75s，而 numerical differentiation non-parallel/parallel 分别为 448.11s/150.87s；LKC 为 5.14s，而 numerical differentiation non-parallel/parallel 分别为 292.35s/65.00s（来源：Table 4）。

Algorithm 2 是 approximate projection：初始迭代选择梯度幅值最大的数据点作为固定 mask，满足 poisoning fraction；每轮更新后投影到 ε-box；如果新 controller 不稳定，则拒绝更新并返回最后一个 stable perturbation（来源：Algorithm 2）。

### 6.2 Backdoor Trigger (Online Phase)

online trigger 是频率为 `ω_attack` 的 sinusoidal signal：`ỹ_k = y_k + a sin(ω_attack · Ts · k)`。参数 `a` 表示 trigger amplitude。

在 ACC 中，攻击车通过固定模式加减速，将 sinusoidal signal 注入 victim 的 sensor measurements。Figure 4 展示三车场景：red attacker、yellow victim、blue NPC/vehicle；攻击者希望让 yellow victim 与 blue vehicle 相撞，而自身不参与碰撞（来源：Figure 4）。在 LKC 中，攻击者放置 periodic road patches，使 lane detection error 随车辆运动产生振荡，转化为目标频率的 sensor signal（来源：正文，Section 6.2）。

## 7. Experimental Setup

论文评估 PID 和 LQR 两类控制器：PID 使用 Virtual Reference Feedback Tuning (VRFT) 调参；LQR 使用 data-driven LQR controller 从 trajectories 得到 gain `K`。实验包括 CARLA 0.9.15 simulation 和基于 BARC project 的 robotic vehicles；机器人配备 LiDAR、camera、wheel encoders 和 Odroid XU4，运行 Ubuntu Mate 20.04 与 Python 3（来源：正文，Section 7）。

### 7.1 AV Applications

ACC 实验中，controller 负责保持与前车的安全距离和 desired velocity。攻击目标是让 victim 与第三方车辆相撞，而 attacker 不参与碰撞。攻击者通过 sinusoidal acceleration/deceleration maneuver 使 sensor measurement 含有 `ω_attack` 分量（来源：Figure 4）。

LKC 实验中，controller 负责保持车辆在 lane center。攻击者通过 road patches 让 lane center measurement 周期性错误，触发 backdoor，使车辆偏离原车道。Figure 5 定义了 car encroachment rate 的几何含义（来源：Figure 5）。

### 7.2 Evaluation Metrics

ACC 使用 Attack Success Rate (ASR)，即 victim 与前车 bumper-to-bumper distance 达到 0 m 的 crash 频率。LKC 使用 Encroachment Ratio (ER)，衡量车辆越过 lane boundary 的比例。

论文采用 lane width `L=3.6 m (12 ft)` 和 vehicle width `W=2.09 m`，因此车辆 lateral movement 超过 `eb=0.755 m` 时接触 lane marking（来源：正文，Section 7.2）。

## 8. Experimental Results

论文围绕四个 RQ：攻击有效性、trigger 对噪声的鲁棒性、对 fuzzing/falsification 的隐蔽性、以及 real-world robotic vehicle 可部署性。

### 8.1 Attack Effectiveness

ACC 实验使用 72 km/h、88 km/h、104 km/h 三种速度；attacker acceleration 覆盖 0.5 m/s² 到 6 m/s²；每个 speed-acceleration pair 测试 15 m 和 20 m 两种距离，总计 140 simulations（来源：正文，Section 8.1）。

Table 2 显示，在低加速度范围 `[0.50, 3.00] m/s²` 下，BADControl 对 PID 的 ASR 为 33.33%，对 LQR 为 77.78%；在 `[3.50, 5.00] m/s²` 下，PID 和 LQR 均达到 100% ASR。所有 no-backdoor controller 的 ASR 均为 0%（来源：Table 2）。

LKC 中，同样 road patch amplitude 在 clean controller 上 ER 为 0%；backdoored PID 的 ER 为 61.99%，backdoored LQR 为 43.03%（来源：Table 3）。这说明 unsafe behavior 来自 backdoor，而不是 trigger 本身。

ACC case study 使用 LQR controller，初始 ACC distance 为 15 m，attacker maximum acceleration 为 `a=2.5 m/s²`，车辆速度为 72 km/h，trigger frequency 为 `ω_attack=0.55 rad/s`。攻击过程中 victim 先错误制动、后错误加速，最终以 19.48 km/h 的碰撞前速度差撞上 NPC，而 attacker 未参与碰撞（来源：Figure 6，正文 Section 8.1）。LKC case study 中，backdoored controller 在相同 road patch 下驶离车道，clean controller 仍保持在车道内（来源：Figure 7）。

### 8.2 Attack Robustness

为了模拟现实中 trigger maneuver 不精确，论文在 attacker control action 上加入 uniform random noise：`w_k ~ U(-δ, δ)`，并设置 maximum acceleration `a=5 m/s²`。Figure 8 显示，当 `δ=0.6` 时 crash 数量相对 clean maneuver 不下降；即使 `δ=1`，仍保留约 60% 的 crash（来源：Figure 8，正文 Section 8.2）。

Figure 9 的 FFT 分析说明，成功攻击并不要求完全精确复现 Equation (10)，但 maneuver 必须在 trigger frequency 附近有足够 power；当噪声导致该频率 power 不足时攻击失败（来源：Figure 9）。

### 8.3 Attack Stealthiness

论文使用 Acero，一个 state-of-the-art autonomous vehicle falsification framework，测试能否发现 backdoored controller 的危险行为。Acero 控制 attacker vehicle，并基于 time to collision (TTC) 贪心选择 throttle/braking actions。

作者对每个 controller 运行超过 15 小时，总计 30 小时；每个 controller 进行 30 runs。结果是：LQR controller 中 Acero 找不到 crash，PID controller 中只找到 1 次 crash（来源：正文，Section 8.3）。作者解释原因是 Acero 贪心最小化 TTC，而 BADControl 的攻击需要先让 TTC 增大一段时间，再快速降低导致 crash。

### 8.4 Robotic Vehicle Implementation

论文在 real-world robotic vehicles 上验证 BADControl。实验是简化 ACC：一个 robot 为 attacker，一个为 victim；车辆用 camera 做 lateral control 跟踪直线路径，用 LiDAR 测距，另一个 controller 调整 desired velocity 以保持 desired distance（来源：Figure 10，Figure 11）。

模型识别使用两个状态变量 distance `d` 和 velocity `v`，输入为 desired velocity `v_d`。作者识别出物理平台的 trigger frequency 为 `ω_attack=0.70 rad/s`（来源：正文，Section 8.4）。

实验中机器人运行速度为 1 m/s，desired distance 为 0.7 m、0.9 m、1.2 m、1.5 m；attacker maximum velocity change 为 0.25 m/s、0.50 m/s、0.75 m/s，每种攻击进行 3 次实验。Table 5 显示 no-backdoor ASR 全部为 0%；BADControl 在 0.25 m/s 下 ASR 为 50%，在 0.50 m/s 和 0.75 m/s 下 ASR 为 100%（来源：Table 5）。

## 9. Countermeasures

论文提出两类 training-time defense。第一类是 sensitivity reduction via regularization。对 PID，regularization 直接惩罚 `Kp, Ki, Kd`，可降低 resonance；对 LQR，regularization 作用在中间量，后续优化仍可能构造出特定频率的 sharp amplification。

Table 6 显示 regularization 对不同控制器效果差异明显：ACC-PID 的 H∞ gain 从 3.3 dB 降至 0.93 dB；ACC-LQR 保持 14.31 dB 不变；LKC-PID 从 7.96 dB 降至 3.67 dB；LKC-LQR 从 5.44 dB 降至 0 dB（来源：Table 6）。因此 regularization 可作为 baseline，但不能充分防御所有场景。

第二类是 Robust Optimization for LQR。作者将防御目标写成：最小化 nominal control performance loss，同时要求所有 admissible perturbations `Δ ∈ D` 下的 closed-loop characteristic `F(K(Y+ΔY,U+ΔU)) ≤ γ`。由于这产生 infinitely many constraints，作者使用 matrix S-lemma 将其转化为单个 linear matrix inequality / SDP，使问题可由现有 solvers 求解（来源：正文，Section 9）。

Property 2 给出形式化保证：通过 Eq. (12) 设计 robust controller 后，只要 `||Δ||max ≤ ε`，即可保证 `||Gκ||∞ < γ`（来源：正文，Section 9）。Figure 12 显示 Robust Optimization (RO) 能缓解 ACC-LQR 的 resonance attack，且 RO LQR controller 的 frequency response 与 clean no-attack response 接近（来源：Figure 12）。

## 10. Limitations and Future Work

论文承认三类局限。第一，victim 没有部署 evasive technique；未来可研究 anomaly detection 等策略是否能缓解攻击。第二，本文主要关注 single-agent scenario，多 victim 系统需要同时最大化多个 victim 的 H∞ norm 并考虑相互动力学耦合。第三，BADControl 可推广到 robotics、industrial automation 等依赖 data-derived classical controllers 的领域，但不同环境的 trigger activation 形式不同。

## 11. Conclusion

论文总结 BADControl 是一种使用 physical triggers 的 controller backdoor attack，可在 ACC 和 LKC 中导致 crash 或 lane invasion。攻击依赖数据投毒改变 controller tuning 结果，使 closed-loop system 在特定频率下异常放大输入。

防御方面，论文研究了 regularization 和 robust optimization。regularization 对部分 PID/LQR 场景有效但不可靠；robust optimization 在 controller parameter tuning 阶段约束所有允许扰动下的 H∞ gain，从而提供更强保证。未来工作包括分析优化问题的 convexity/convergence、探索更多 controllers、更多 trigger 类型如 sensor manipulation，以及更广泛的 robust defense。