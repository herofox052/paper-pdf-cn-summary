## 总体概括

这篇文章属于 secure two-party computation (2PC) / privacy-preserving machine learning (PPML) 中的高效协议设计。核心问题是：在 additive secret sharing 中，协议输入通常是 unsigned fixed-point `uint(x)`，但实际函数需要 signed real number `Real(x)`；已有 Guo et al. USENIX'25 的 geometric method 可通过 `MW(x)` 从 shares 计算 signed value，但要求 `|x| < L/3`，限制过强。

作者的主要贡献是把 `MW(x)` 的可用约束从 `|x| < L/3` 放宽到任意 `|x| < B, B <= L/2`，其中 `B = L/2` 对应 `x in Z_L` 的自然可表示范围，等价于无需额外输入约束。基于此，文章提出一套针对满足 `func(a+b+c)=sum_i f_i(a)g_i(b)h_i(c)` 的 real-number functions 的安全计算框架，并实例化到 division、truncation、`sin(x)`、`e^{-x}` 和 Softmax。

实验显示，该方法在效率和精度上都优于已有方案：`e^{-x}` 协议通信约为 SirNN 和 Bolt 的 31%，运行时间相对 SirNN 最高快 `5.53x`、相对 Bolt 最高快 `3.09x`；最大 ULP error 为 `1.435`，优于 SirNN 的 `2.64` 和 Bolt 的 `8.681`（来源：Abstract；Table 6）。Softmax 在 `128 x 768` 输入上相对 Iron 有 `4.59x-6.2x` 加速，相对 Bolt 运行时间约 `2x`，通信降至 Bolt 的约 `42%`（来源：Table 7；正文，Section 6.2.4）。

## 1. Introduction

文章首先说明 2PC 的应用背景：在 secure data analysis 和 PPML 中，双方希望在不泄露私有输入的情况下共同计算公开函数。传统 Garbled Circuits 通用但通信和计算开销高，因此近年来大量工作转向针对 PPML 的定制协议、non-uniform bitwidths、polynomial/Fourier fitting 等优化。

本文指出一个基础但关键的瓶颈：secret sharing 中共享的是 `x = uint(x)`，而实际函数通常作用于 signed real number `Real(x)`。Guo et al. 提出的 `MW(x)` 可用于恢复 `int(x)=x0+x1-MW(x)L`，进而得到 `Real(x)=int(x)/2^f`，但其高效计算只支持 `|x| < L/3`。本文把该限制放宽到 `|x| < B, B <= L/2`，并进一步从 signed integer 扩展到 signed real number。作者还指出，在没有先验上界时可以设 `B=L/2`，即只要求 `x in Z_L`。

### 1.1 Our results

作者的第一个结果是 constrained comparison protocol：若 `x,y in Z_L` 满足 `x-y in [A,L) union [-L,0)`，则可把比较 `y < x` 约化为比较 `floor(y/A)` 与 `floor(x/A)`，从而把比较输入长度从 `l` 降到 `ceil(log floor(L/A))`，通信从 `O(l)` 降到 `O(ceil(log floor(L/A)))`（来源：正文，Section 1.1；Section 4.1）。

第二个结果是新的 `MW(x)` 协议。对于 `l=37`，当 `B=0.9999 * L/2` 时只需 14-bit comparison；当 `B=0.999999 * L/2` 时只需 20-bit comparison，相对自然约束 `B=L/2` 下的 37-bit comparison 有约 `37/20=1.85x` 输入长度改进（来源：Table 1）。理论通信方面，当 `B=0.5*L/2` 时通信为 `165` bits；当 `B=1*L/2` 时通信 `<5254` bits（来源：Table 1）。

第三个结果是 real-world functions 协议。理论通信包括：division 协议通信为 `lambda(ld+3)+5l+18ld+CMW`；`sin(x)` 为 `69lambda+1888+CMW`；`e^{-x}` 的两个版本分别为 `28lambda+2l+4f+897` 和 `lambda(l+29)+18l+4f+897`（来源：Table 2）。

## 2. Overview

### 2.1 Computing Real(x) from Shares

本文沿用 `MW(x)` 来从 shares 恢复 signed real number。定义中，`MW(x)` 根据 `x0+x1` 落入 `[0,B)`、`[L-B,L+B)`、`[2L-B,2L)` 分别取 `0,1,2`，随后有 `Real(x)=(x0+x1-MW(x)L)/2^f`（来源：正文，Section 2.1）。

核心思路是把 `MW(x)=0` 的判断化为 constrained comparison：令 `alpha=x0`、`beta=B-x1`，则 `MW(x)=0` 等价于 `alpha < beta`。由于 `alpha-beta` 具有特殊区间约束，作者可用短输入 comparison 来计算。对于 `B=L/2`，则退化为一次 `l`-bit comparison（来源：正文，Section 2.1）。

作者还处理了 `l`-bit 值共享在更大 ring `Z_{2^{lr}}` 上的情况：先在大 ring 上低成本计算 `MW(x,2^{lr})`，再转换为小 ring 上的 `MW(x mod 2^l,2^l)`，从而兼顾 `MW` 计算低成本和后续协议短 bitwidth 的优势（来源：正文，Section 2.1；Section 4.3）。

### 2.2 Applications on Real-world Functions

作者考虑一类满足分解性质的函数：`func(a+b+c)=sum_i f_i(a)g_i(b)h_i(c)`。将 `Real(x)` 写成 `x0/2^f + x1/2^f - MW(x)L/2^f` 后，`f_i(x0/2^f)` 和 `g_i(x1/2^f)` 可由两方本地计算，而 `h_i(-MW(x)L/2^f)` 只依赖 `MW(x) in {0,1,2}`，可通过 small LUT 处理（来源：正文，Section 2.2）。

这种框架适用于 truncation、division、trigonometric functions 和 exponential functions。作者强调，由于各分量 bitwidth 和 precision 可独立设置，因此可以通过高精度局部近似提高整体精度（来源：正文，Section 2.2）。

## 3. Preliminaries

本节定义基础符号和安全模型。论文在 `Z_L, L=2^l` 上工作，`[[x]]_l` 表示 arithmetic sharing，`[[x]]_B` 表示 Boolean sharing。fixed-point 编码为 `Fix(x_real,l,f)=floor(x_real*2^f) mod 2^l`。ULP error 用于衡量近似误差；本文设真实值最小单位 `u=10^{-6}`、近似值单位 `ue=2^{-f}`，因此 ULP error 可以是小数（来源：正文，Section 3）。

### 3.1 Two-party Secure Computation

#### 3.1.1 Two-party additive secret sharing

秘密 `x` 被表示为 `x=x0+x1 mod L`，`P0` 持有 `x0`，`P1` 持有 `x1`。单个 share 在信息论意义上不泄露 secret（来源：正文，Section 3.1.1）。

#### 3.1.2 Oblivious transfer

本文使用 IKNP-style OT extension，`1-out-of-k OT` 的通信为 `2lambda+kl` bits、2 rounds；`1-out-of-2 OT_l` 可降到 `lambda+2l`；`1-out-of-2 COT_l` 通信为 `lambda+l`、2 rounds（来源：正文，Section 3.1.2）。

#### 3.1.3 2PC functionalities

论文列出后续协议依赖的理想功能，包括 `F_AND`、`F_BitMul`、`F_Comp`、`F_DReLU`、`F_LUT`、`F_B2A`、`F_MUX`、`F_SExt` 和 `F_CrossTerm`。例如 CrypTFlow2 的 `l`-bit comparison 通信小于 `lambda*l+14l`，`DReLU` 可由 `l-1` bit comparison 实现（来源：正文，Section 3.1.3）。

#### 3.1.4 Signed multiplication with non-uniform bitwidths

本节介绍不同 bitwidth 的 signed multiplication。对于 `m`-bit `x` 和 `n`-bit `y`，乘积可分解为 cross term、MSB correction 和 MUX 项；若 `MSB(x)=MSB(y)=0`，只需一个 `F_CrossTerm`。该机制是后续 `sin(x)` 和 `e^{-x}` 协议减少通信的重要基础（来源：正文，Section 3.1.4）。

### 3.2 Two-party Geometric Method

Guo et al. 的 geometric method 把 shares `(x0,x1)` 看成平面点 `P(x0,x1)`，通过判断其落入的区域计算 `MSB(x)`、`Wrap(x0,x1,L)` 和 `MW(x)`。已有方法在 `|x|<L/3` 时只需两个 AND/BitMul，在 `|x|<L/4` 时只需一个 BitMul，但无法覆盖更宽输入范围（来源：Figure 1；正文，Section 3.2）。

### 3.3 Threat Model and Security

论文采用 CrypTFlow2 的 semi-honest 2PC threat model：静态、半诚实、PPT adversary，最多腐化一方。安全性通过 simulation paradigm 定义；复合协议在 hybrid model 中用理想功能替换子协议，整体安全性依赖所调用子协议的安全性（来源：正文，Section 3.3）。

## 4. Compute MW(x) with Arbitrary Constraint

本节是论文的核心方法部分：先设计 constrained comparison，再用它计算任意 `B <= L/2` 下的 `MW(x)`，最后给出 ring conversion 技术来降低在大 ring 共享时的开销。

### 4.1 Comparison Protocol with Constraint

作者证明若 `x-y in [A,L) union [-L,0)`，则 `Comp(y,x)=Comp(floor(y/A),floor(x/A))`。这把 comparison 输入长度从 `l` 降到 `ceil(log floor(L/A))`。进一步地，对 Wrap 计算，如果 `x0+x1 in [0,L) union [L+A,2L)`，则可把 `Wrap(x0,x1,L)` 写成对 `floor((L-x0)/A)` 和 `floor(x1/A)` 的 comparison（来源：正文，Section 4.1）。

#### 4.1.1 Comparison protocol with very small input length

对于很小输入长度，作者比较两种实现：一种是单次 OT-based comparison，另一种是 AND/BitMul-based comparison。若输入域大小 `n <= 3`，AND/BitMul-based 方法更高效，并可直接输出 arithmetic sharing（来源：正文，Section 4.1.1）。

### 4.2 Computing MW(x) with Constraint

作者通过把点向左平移 `B`，定义 `x0*=x0-B mod L` 和 `M*=1{x0*+x1 >= 2L-2B}`，证明 `MW(x)=M*+Delta`，其中 `Delta=1{x0>=B}` 可由 `P0` 本地计算（来源：Figure 2；正文，Theorem 1）。

Algorithm 1 给出完整 `MW` 协议：当 `B < 3L/8` 时使用 AND/BitMul-based comparison；当 `B >= 3L/8` 时调用 CrypTFlow2-style comparison，并用 `B2A` 转换输出。理论通信为：`B < 3L/8` 时 `K*(lambda+l')`，其中 `K=floor(L/(L-2B))`；`B >= 3L/8` 时约为 `(l*+1)lambda+14l*+l'`（来源：Algorithm 1；Table 1；正文，Section 4.2）。

### 4.3 Computing MW via Ring Conversion

作者讨论 `l`-bit 值共享在更大 ring `Z_{2^{lr}}` 上时的效率权衡：直接在大 ring 上做后续计算会使其他操作随 `lr` 线性增长；先降到小 ring 则 `MW` 计算可能变贵。为此，论文提出从大 ring 的 `MW` 转换到小 ring 的 `MW`，使总通信接近 `lambda+O(l)`（来源：正文，Section 4.3）。

#### 4.3.1 Computing MW(z, 2^l) from MW(y, 2^{l+1})

令 `y_i=x_i mod 2^{l+1}`、`z_i=x_i mod 2^l`。作者通过几何区域关系说明，除 `B0` 和 `C0` 例外区域外，`MW(y,2^{l+1})` 与 `MW(z,2^l)` 一致；例外项可用两个 AND 判断，并得到 `MW(z,2^l)=MW(y,2^{l+1})-a+b`（来源：Figure 3；Lemma 3）。

#### 4.3.2 Reducing the number of AND operations to one

进一步地，作者把 `a-b` 的计算减少到一个 AND/BitMul：通过映射 `yhat_i=y_i+2^l mod 2^{l+1}`，证明 `a-b=1-Delta-Mhat*`。Algorithm 2 因此只需调用一次 `F_MW` 和一次 `F_BitMul`，总通信为 `2(lambda+l')`（来源：Algorithm 2；Theorem 2；正文，Section 4.3.2）。

### 4.4 Discussion of the Constraint

作者强调若 `|x|<B` 不满足，`MW(x)` 的错误虽然只是 two-bit value，但在后续常以 `MW(x)*L` 出现，会导致大误差。因此必须谨慎保证 bound。论文提出两种做法：一是基于公开计算结构提前分析明文范围；二是把值共享到更大 ring 上以满足约束，再通过 Section 4.3 的 ring conversion 降低额外成本。`e^{-x}` 协议中对 `x in [0,8)` 的处理即利用了该思路（来源：正文，Section 4.4）。

## 5. Application on Real-World Functions

本节把 `MW(x)` 框架实例化到 division、truncation、trigonometric 和 exponential functions。基本流程是：本地计算 `f_i(x0/2^f)` 和 `g_i(x1/2^f)`，用 multiplication 得到中间项；对 `MW(x) in {0,1,2}` 构造 LUT；最后用 LUT 选择对应项并求和（来源：正文，Section 5）。

### 5.1 Division and Truncation Functions

对于 public divisor `d`，signed integer division 写为 `floor(int(x)/d)`。作者将其重写为 `floor(x0/d)+floor((x1-MW(x)L)/d)+epsilon`，其中 `epsilon in {0,1}`。`floor((x1-MW(x)L)/d)` 和余数项通过两个 LUT 根据 `MW(x)` 取值获得，`epsilon` 通过 DReLU/comparison 计算（来源：Algorithm 3；正文，Section 5.1）。

协议安全性依赖 `F_MW`、`F_LUT`、`F_DReLU` 和 `F_B2A`。两个 LUT 可合并为一个 4-entry LUT，每项 `l+ld+1` bits；总通信为 `lambda(ld+3)+5l+18ld+CMW`（来源：Table 2；正文，Section 5.1）。

#### 5.1.1 Truncation protocol

Truncation 是 division 的特例，`d=2^k`。误差项为 `1{x0 mod 2^k + x1 mod 2^k >= 2^k}`，协议由 `MW`、DReLU/comparison 和 B2A 构成；总通信为 `lambda(k+1)+l+13k+CMW`（来源：正文，Section 5.1.1）。

### 5.2 Trigonometric Function

对于 `sin(x)`，作者利用 sine sum formula 分解 `sin(a+b+c)`，其中 `a=x0/2^f`、`b=x1/2^f`、`c=-MW(x)L/2^f`。`sin` 和 `cos` 的局部项由两方分别本地计算，关于 `MW` 的三种可能值通过 LUT 选择（来源：正文，Section 5.2；Algorithm 6）。

Algorithm 6 设置 `ft=14`、`lt=ft+2`、`fT=30`、`lT=fT+2`，使用 4 次 multiplication 计算 `s0*c1`、`c0*s1`、`c0*c1`、`s0*s1`，再构造 3-entry table 并用 `MW` 查询。理论通信约为 `lambda(4lt+5)+6lt^2+10lt+6lT+CMW`（来源：Algorithm 6；Appendix B）。

### 5.3 Exponential Function

对于 public base `a>0`，作者使用 `a^{Real(x)}=a^{x0/2^f} * a^{x1/2^f} * a^{-MW(x)L/2^f}`。为控制 bitwidth，协议限制 `l=f+alpha`，实际设置 `alpha=3`，使输入范围为 `[-4,4)`；局部指数项用 `fA=10` 精度，`MW` 相关项用 `fM=32` 精度（来源：正文，Section 5.3；Algorithm 4）。

Algorithm 4 中，双方本地计算并编码 `A_i=a^{x_i/2^f}`，先乘得 `B=A0*A1`，再针对 `MW=0,1,2` 预计算 `M_j=a^{-jL/2^f}` 并构造 LUT。若输入共享在更大 ring 上，可调用 `Π_MWconv`，通信降为 `lambda(lA+5)+lA^2/32+8mu+4f'`（来源：Algorithm 4；正文，Section 5.3）。

#### 5.3.1 Evaluating e^{-x}

对 `e^{-x}`，作者把 `x>=0` 分成 `[0,8)` 与 `[8,+infty)`。当 `x>=8` 时，`e^{-x} <= e^{-8} <= 3.35e-4`，近似为 0，ULP error 小于 `1.37`；当 `x in [0,8)` 时，设 `y=-x+4` 并计算 `e^y * e^{-4}`。为适配 `[-4,4)` 输入范围，实际用 `y'=y-2^{-f}`（来源：正文，Section 5.3.1；Algorithm 5）。

Algorithm 5 使用 `F_Exp` 计算指数项，再用 DReLU 判断 `x` 是否在 `[0,8)`，最后通过 MUX 输出。若 `l=f+4` 且输入范围本身为 `[-8,8)`，可省略 DReLU；此时通信约为 `28lambda+4f+2l+897`。一般情形通信约为 `lambda(l+29)+18l+4f+897`（来源：Table 2；正文，Section 5.3.1）。

#### 5.3.2 Evaluating Softmax

Softmax 先做常规 normalization：`z_i*=z_i-zmax`，使指数输入非正且不改变结果。然后用 `Π_rExp` 计算 `e^{z_i*}`，用 SirNN 的 reciprocal/division 方法计算 `D=1/sum_i e^{z_i*}`，再通过 matrix multiplication 批量计算 `e^{z_i*}*D`（来源：正文，Section 5.3.2）。

## 6. Experiments

实验服务器为 Intel Xeon Platinum 2.5 GHz、8 logical CPUs、16 GB memory。网络用 Linux Traffic Control 模拟：LAN 为 `1 Gbps` 带宽、`0.8 ms` RTT；WAN 为 `100 Mbps` 带宽、`80 ms` RTT。除 Section 6.2.5 外，实验基于 SCI library 和 IKNP-style OT；Section 6.2.5 使用 silent-OT（来源：正文，Section 6）。

### 6.1 Computing MW(x)

实验设置 `l=37,l'=2`，对 `B in {0.5*L/2,0.8*L/2,0.9999*L/2,0.999999*L/2,L/2}` 测试 `2^20` 次协议累计开销。结果显示，当 `B=0.9999*L/2` 时，LAN/WAN 时间为 `4.94s/28.19s`、通信 `262.25 MB`；baseline `B=L/2` 为 `12.13s/71.08s`、通信 `671.75 MB`，约有 `2.5x` 改进。当 `B=0.999999*L/2` 时，LAN/WAN 时间为 `6.35s/35.65s`、通信 `336.25 MB`，仍接近 `2x` 改进（来源：Table 3；正文，Section 6.1）。

### 6.2 Experiments on Real-world Functions

#### 6.2.1 Division protocol

作者将 `Π_Div` 与 CrypTFlow2 division 比较，累计 `2^18` 次运行。CrypTFlow2 的 LAN/WAN 时间为 `7.75s/48.24s`、通信 `354.72 MB`。本文方法在 `B=0.5*L/2` 时为 `1.60s/11.36s`、通信 `82.53 MB`，提升 `4.84x/4.24x/4.29x`；在无额外约束 `B=L/2` 时为 `5.46s/32.99s`、通信 `252.72 MB`，仍有 `1.41x/1.46x/1.40x` 改进。该协议输出精确 `floor(x/d)`，无误差（来源：Table 4；正文，Section 6.2.1）。

#### 6.2.2 sin(x) protocol

`Π_sin` 实验设置 `l=21,f=12`，累计 `2^18` 次运行。通信随 `B` 增大略增，因为主要开销来自 multiplication。最大 ULP error 约 `1.3`：例如 `B=0.5*L/2` 时 average ULP `0.500`、max ULP `1.280`；`B=L/2` 时 average ULP `0.504`、max ULP `1.308`（来源：Table 5；正文，Section 6.2.2）。

#### 6.2.3 Exponential protocol

`e^{-x}` 实验 precision 均为 `f=12`。与 SirNN 比较时设置 `l=16`，本文方法 LAN/WAN 时间为 `1.86s/17.75s`、通信 `156.90 MB`，SirNN 为 `10.30s/50.49s`、通信 `501.12 MB`，提升 `5.53x/2.84x/3.19x`。本文 average/max ULP 为 `0.353/1.435`，SirNN 为 `1.183/2.640`（来源：Table 6）。

与 Bolt 比较时设置 `l=37`，本文方法 LAN/WAN 时间为 `4.88s/34.58s`、通信 `297.81 MB`，Bolt 为 `15.09s/98.22s`、通信 `944.28 MB`，提升 `3.09x/2.84x/3.17x`。本文 max ULP `1.435`，Bolt max ULP `8.681`（来源：Table 6）。

#### 6.2.4 Softmax protocol

Softmax 实验输入为 `128 x 768` matrix，对应 128 个长度为 768 的 Softmax，符合 BERT 中常见设置。本文方法 LAN/WAN 时间为 `4.78s/37.91s`、通信 `270.84 MB`；Iron 为 `29.67s/174.11s`、通信 `1660.68 MB`；Bolt 为 `9.80s/73.63s`、通信 `630.16 MB`。因此本文相对 Iron 有约 `6.2x/4.59x/6.13x` 改进，相对 Bolt 约 `2.05x/1.94x/2.33x`，通信约为 Bolt 的 `42%`（来源：Table 7；正文，Section 6.2.4）。

#### 6.2.5 Evaluation with Silent-OT

作者还在 silent-OT 设置下与 Bumblebee 比较 `e^{-x}`。实验设置 `l=32,f=12`，累计 `2^18` 次运行。Bumblebee LAN/WAN 时间为 `13.96s/51.10s`、通信 `156.41 MB`；本文方法为 `3.53s/10.48s`、通信 `60.03 MB`，提升 `3.95x/4.88x/2.61x`。由于双方都使用 silent-OT，改进来自上层协议设计而非 OT-extension 差异（来源：Table 8；正文，Section 6.2.5）。

## 7. Conclusion

论文提出了一种面向 real-number inputs 的高效 2PC 协议设计方法。其基础是把 `MW(x)` 的计算从固定强约束推广到任意 `B <= L/2`，并用 constrained comparison 与 ring conversion 降低通信。基于 `MW(x)`，作者设计了 division、trigonometric、exponential 和 Softmax 等函数的协议，并在多组实验中展示了低通信、高运行效率和较高数值精度（来源：正文，Section 7）。

## Ethical Considerations

作者认为本文主要优化 secure two-party computation 底层协议，本身不直接涉及特定应用伦理，但更高效的 MPC 可能被恶意组织用于规避监管；也可能削弱某些依赖 MPC 低效率构造的高层机制；此外，MPC 只保护中间计算隐私，不保护输出本身可能泄露的信息（来源：Ethical Considerations）。

## Open Science

作者声明遵循 Open Science Policy，并提供开源仓库 `https://github.com/geralt-tian/GEO_2025` 和 `https://github.com/geralt-tian/GEO_2025_VOLE` 以支持透明性和可复现性（来源：Open Science）。