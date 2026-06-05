## 总体概括

这篇文章的大致领域是操作系统内核安全、文件系统隔离和 in-kernel sandboxing。它要解决的问题是：Linux 文件系统代码复杂、漏洞多，但传统 Linux 内核文件系统运行在同一 monolithic kernel trusted computing base 中，一个文件系统漏洞可能影响整个内核；而 FUSE 这类 user-space file system 虽有隔离但性能较差。

研究动机是作者观察到 Linux 已经存在少数 “microkernel-like interfaces”，其中 FUSE protocol 本来就被设计成让不可信 user-space file system 与 kernel 交互，并对交互进行验证。因此，与其重新设计一个安全边界，kSFS 复用 FUSE protocol 作为 sandboxed in-kernel file system 与内核之间的安全接口。

作者的核心方法是 kSFS：用 WebAssembly/WAMR 改造成 Linux kernel 中的 sandboxing runtime，把文件系统实现编译为 WebAssembly AOT native code 后在内核中运行；同时用改造后的 FUSE kernel driver 作为 VFS 与 sandboxed file system 的接口，并提供 WASI、modified libfuse、synchronous/asynchronous zero-copy API 来降低移植成本和性能开销。

重要成果包括：NTFS 和 exFAT 的 FUSE 实现移植到 kSFS 均少于 300 LoC 修改；在 RocksDB random read 中，kSFS NTFS 达到 FUSE 的 60× throughput，且只比 Linux NTFS 低 2.4%；在 fio 64-thread random read 中，kSFS exFAT 达到 430 kIOPS，比 FUSE 的 13.6 kIOPS 高 31×，比 Linux 的 555 kIOPS 低 23%；在顺序写入中，kSFS NTFS 比 FUSE 高 21%，比 Linux 低 19%（来源：正文，Section 7；Figure 3；Figure 6；Table 4）。

## 1. Introduction

文章指出 file systems 是 OS 中漏洞密集且复杂的组件。以 ext4 为例，自 2008 年进入 Linux mainline 后已有 70 多个 CVEs，并且在已有研究中被发现是 Linux 子系统中 memory/concurrency bugs 密度最高的组件之一（来源：正文，Section 1；Table 1）。在 Linux 这种 monolithic kernel 中，单个文件系统漏洞可能破坏整个系统。

已有 in-kernel sandboxing 与 compartmentalization 工作常关注隔离机制本身，例如 eBPF、virtualization extensions、pointer authentication，但作者认为同样关键的是一个清晰且安全的交互边界。Linux 文件系统与 VFS、page cache、block devices 等子系统交互复杂，原生 kernel file system interface 默认信任文件系统实现，因此很难直接作为强 threat model 下的安全接口。

kSFS 的关键洞察是：FUSE protocol 已经是 Linux 中一个 microkernel-like interface，它允许不可信 user-space file system 与内核通信，并由内核验证交互。kSFS 将这个接口重新用于 in-kernel sandboxed file systems，以获得接近 microkernel 的安全边界，同时避免 user-space FUSE 的高 mode/context switch 和 data copy 开销。

文章的主要贡献包括：提出复用 FUSE protocol 并结合 WebAssembly sandboxing 构建 fast and secure in-kernel file systems；实现 kSFS 并支持真实 NTFS/exFAT 文件系统低成本移植；通过真实文件系统和应用评估性能与安全性（来源：正文，Section 1）。

## 2. Motivation

### 2.1 File System Bugs

作者强调 Linux 中所有 kernel drivers 和 file systems 都在 supervisor mode 中运行，属于 TCB 的一部分。Linux 代码规模超过 3000 万行，文件系统实现复杂、功能多，因此容易产生严重漏洞。

Table 1 汇总了多个 Linux 文件系统的 CVE 数量：Btrfs 152 kLoC、94 个 CVEs；ext4 65 kLoC、72 个 CVEs；XFS 200 kLoC、32 个 CVEs；NTFS 33 kLoC、20 个 CVEs；Bcachefs 104 kLoC、5 个 CVEs；exFAT 8 kLoC、3 个 CVEs（来源：Table 1）。这些数据说明即使代码规模较小，文件系统也可能有较高漏洞密度。

### 2.2 Existing Approaches to Securing File Systems

User-space file systems 如 FUSE 可以将文件系统实现放在用户态运行，从而避免大多数文件系统 bug 直接破坏内核。但 FUSE 的频繁 mode switches、context switches 和数据复制导致性能较差。作者后续实验显示，在 RocksDB random read 中，NTFS 的 FUSE 实现比 Linux 实现低 98% throughput（来源：正文，Section 2.2 / Section 7.4）。

Memory-safe languages 如 Rust 能减少 memory-safety bugs，Linux 6.1 起也引入 Rust。但作者指出 Rust 不能解决所有内核可靠性问题，例如 infinite loop、recursive stack overflow 或 unwrap() 导致的 kernel panic；同时从 C 重写现有文件系统成本很高。

In-kernel isolation 如 eBPF 可安全执行部分内核扩展，XRP 和 ExtFUSE 都是相关例子。但 eBPF 表达能力有限，且 Linux 暴露给 kernel modules 的接口过大、共享结构复杂，不适合作为强 threat model 下的通用文件系统隔离边界。

### 2.3 Repurposing Microkernel-like Interfaces

作者提出复用 Linux 已有的 microkernel-like interfaces，例如 FUSE、UIO、VFIO。这些接口原本就面向不可信组件，包含输入验证和明确交互语义。kSFS 选择 FUSE protocol 作为文件系统安全边界，并把文件系统放回内核中执行，以结合 microkernel-like isolation 和 monolithic-kernel efficiency。

实现这一思路需要解决三类挑战：安全 in-kernel execution、兼容现有 file system implementations、以及避免 FUSE protocol 的性能问题。作者选择 WebAssembly 作为通用 sandboxing 机制，使用 WASI 与 modified libfuse 降低移植成本，并通过 zero-copy 与异步 I/O 优化性能（来源：正文，Section 2.3）。

## 3. Design

kSFS 包含两个主要组件：基于 WAMR 的 in-kernel WebAssembly runtime，以及基于 FUSE kernel driver 的 kSFS kernel driver。Figure 1 展示了整体设计：文件系统源码通过 WebAssembly compiler 编译成 WASM module，再经 AOT compiler 编译成 native code；内核中的 kSFS runtime 执行该代码，kSFS driver 通过 VFS API 与 VFS subsystem 交互，并通过 WASI API / zero-copy API 访问 block device（来源：Figure 1）。

### 3.1 System Model

部署流程是：开发者用 C/C++ 等语言和 libfuse API 写文件系统实现，链接 kSFS 修改过的 libfuse 后编译为 WebAssembly module，再用 trusted AOT compiler 编译为 native machine code。用户将 AOT module 加载进内核并实例化为 sandboxed file system instance，之后该实例通过 kSFS kernel driver 处理 VFS 请求（来源：正文，Section 3.1）。

### 3.2 Threat Model

kSFS 提供三类安全与可靠性保证：sandboxed file systems 只能访问自己的 WebAssembly memory 且遵守 control-flow integrity；不能通过 crash 或 stall 内核造成 denial-of-service；只能访问自己磁盘上的文件（来源：正文，Section 3.2）。

kSFS 信任 kernel 中的 WebAssembly runtime、kSFS driver，以及 user-space AOT compiler；不信任文件系统实现本身。文件系统代码可能存在 arbitrary memory access、stack overflow、control-flow hijacking 等问题。kSFS 不保证文件系统自身语义正确性，也不防止其损坏自己分区上的数据；side-channel 和硬件攻击如 Spectre、Rowhammer 不在范围内。

### 3.3 WebAssembly Kernel Code Sandboxing

#### 3.3.1 API for WebAssembly Runtime

kSFS 为 Linux 增加一个 system call，用于 load、unload、instantiate WebAssembly module。加载 module 后用户得到 module ID；实例化后得到 instance file descriptor，可用于 mount 或 kill sandbox。实例创建时可传入 command-line arguments、environment variables、opened file descriptors 和允许访问的目录；实例不能打开其他文件。由于 kSFS 当前不在内核中验证 WebAssembly code，加载 syscall 需要 root privilege（来源：正文，Section 3.3.1）。

kSFS 还向 kernel drivers 提供 API，用于调用 WebAssembly functions、分配/释放 WebAssembly 内存、验证 WebAssembly addresses、将其转换为 kernel addresses、向实例抛出 exception。当前实现假设每个 WebAssembly instance 同时只被一个线程访问，并用 per-instance mutex 序列化调用。

#### 3.3.2 Enforcing Security and Reliability Guarantees

Memory protection 方面，kSFS 为每个 WebAssembly instance 分配 8 GiB kernel-space virtual memory，其中低地址部分映射物理页，其余作为 guard pages。越界访问会触发 page fault，被 kSFS 捕获并终止 WebAssembly instance，而不是 crash kernel（来源：正文，Section 3.3.2）。

Stalling prevention 方面，kSFS 使用 PREEMPT kernel preemption，保证即使 WebAssembly code 进入 infinite loop，其他线程仍能被调度。同时用户可以通过 syscall kill WebAssembly instance；kSFS 修改 interrupt handler，在 timer interrupt 抢占时检查 killed flag，并通过修改寄存器强制 WebAssembly function 退出（来源：正文，Section 3.3.2）。

Kernel resource access control 方面，kSFS 实现了针对文件系统的 partial WASI preview1 file-system functions。WASI 是 capability-based API，实例只能访问创建时传入的 pre-opened file descriptors 或指定目录。kSFS 还对 zero-copy API 做同样的能力检查，确保文件系统实例只能访问授权 block device（来源：正文，Section 3.3.2）。

### 3.4 Re-purposing the FUSE Protocol

kSFS 用 WebAssembly function calls 替代 FUSE 原本的 device-file communication。kSFS kernel driver 将 FUSE commands 直接传给 sandboxed WebAssembly file system。由于移植的文件系统实现来自 single-threaded user-space implementations，kSFS 当前用 per-instance mutex 序列化 WebAssembly function calls。

为降低 contention，kSFS 为每个实例维护 request queue 和 kernel thread。无 contention 时同步快速调用 WebAssembly function；有 contention 或 background commands 时将请求入队，由 per-instance kernel thread 处理。

数据交换方面，由于 WebAssembly instance 不能直接访问 kernel memory，kSFS driver 在 WebAssembly memory 中分配 buffer，将 FUSE command arguments 和 results 复制进出该 buffer。对于 FUSE_READ 和 FUSE_WRITE，kSFS 进一步提供 zero-copy API 避免大块数据复制（来源：正文，Section 3.4）。

### 3.5 Optimizing File Systems with Zero-Copy API

kSFS 提供 synchronous zero-copy API，包括 zc_pread、zc_pwrite、zc_memcpy、zc_memset，用于在 disk、zero-copy buffer 与 WebAssembly memory 之间传输数据（来源：Table 2）。在 FUSE_READ / FUSE_WRITE 中，kSFS driver 使用 page cache pages、user pages 或 temporary pages 作为 zero-copy buffer，WebAssembly function 通过这些 API 请求实际 I/O。

asynchronous zero-copy API 进一步把 metadata update 与 data transfer 分离。作者观察到 read/write 通常可拆成文件系统 metadata 操作和实际 disk data transfer；后者更耗时，可以移出 WebAssembly instance mutex 的 critical section。azc_pread 和 azc_pwrite 先验证参数、把操作入队并立即返回，实际 I/O 在 WebAssembly function 返回后由 kernel driver 异步执行。Figure 2 展示了多个 read/write/create 操作中 metadata update 被序列化、disk data transfer 并行执行的设计（来源：Figure 2）。

为保证正确性，kSFS 使用 hierarchical locking protocol：inode_lock 约束同一文件读写互斥；per-file-system-instance rw_semaphore 约束 read/write 与其他操作关系；WebAssembly instance mutex 序列化 WebAssembly function call（来源：正文，Section 3.5）。

## 4. Implementation

kSFS 实现在 Linux 6.1.38 上，加入 WAMR runtime 和 glibc softfp 两个依赖，分别为 24,611 LoC 和 8,267 LoC；kSFS kernel components 为 6,283 行 C code；此外对 libfuse 3.16.1 增加 538 行 C code（来源：正文，Section 4）。

AOT compiler 方面，作者修改 WAMR，使其生成可在 kernel space 运行的代码：将 GS segment 相关寻址改为 FS，因为 kernel 自身使用 GS；将 relocation mode 从 LLVMRelocStatic 改为 LLVMRelocPIC；禁用 floating-point instructions 并使用 software floating point；启用 function prologue 中的 stack space checking，防止 kernel stack overflow（来源：正文，Section 4）。

Memory allocation/protection 方面，kSFS 为每个 WebAssembly instance 保留 8 GiB virtual memory，并只为部分区域分配 physical pages。越界访问导致 page fault，runtime 将 WebAssembly function 返回错误。当前实现主要面向 x86-64；对地址空间较小架构，可改用 explicit bounds checking，但会增加 instrumentation overhead（来源：正文，Section 4）。

WebAssembly function invocation 方面，kSFS 在调用前保存 per-thread context，设置 FS base 为 WebAssembly linear memory base；调用后恢复 FS base。发生 WebAssembly exception、page fault 或 kill 时，runtime/page fault handler/interrupt exit path 使用保存的 context 修改寄存器，使执行回到调用前并返回错误（来源：正文，Section 4）。

## 5. Security Analysis

kSFS 通过 WebAssembly instrumentation 提供 memory isolation 和 CFI。sandboxed file system 只能访问自身 linear memory；越界访问被 runtime 捕获并终止；间接函数调用只能进入预定义表中且签名匹配的函数，避免跳转到 sandbox 外的 kernel functions（来源：正文，Section 5）。

对 denial-of-service，kSFS 捕获 page faults 和 WebAssembly exceptions，并终止出错文件系统而不 crash kernel；同时通过 kernel preemption 和手动 kill 防止 buggy file system stall kernel（来源：正文，Section 5）。

对 device isolation，kSFS 使用 WASI capability-based access control，保证文件系统实例只能访问创建时授权的 kernel resources，通常是一个 block device；zero-copy APIs 也执行相同权限检查（来源：正文，Section 5）。

TCB 方面，kSFS 加入 kernel TCB 的组件约为 39 kLoC，包括 runtime 与 driver，可跨文件系统复用；相比之下 eBPF subsystem 超过 70 kLoC。user-space AOT compiler 约 87 kLoC，并依赖 LLVM（来源：正文，Section 5）。

## 6. Use Case

作者将两个真实 FUSE 文件系统移植到 kSFS：NTFS 和 exFAT。NTFS 的 Linux implementation 为 28,751 LoC，FUSE implementation 为 58,760 LoC，移植到 kSFS 修改 154 行新增、117 行删除；exFAT 的 Linux implementation 为 7,466 LoC，FUSE implementation 为 5,925 LoC，移植修改 104 行新增、46 行删除（来源：Table 3）。

NTFS 使用 NTFS-3G 项目中的 lowntfs-3g；exFAT 则基于 libexfat 编写 low-level libfuse API 实现后再移植。NTFS 的 WebAssembly linear memory 设置为 32 MiB，exFAT 设置为 256 MiB，因为 libexfat 在内存中保存更多信息（来源：正文，Section 6）。

作者还写了一个 198 LoC 的 user-space program，用于加载、实例化 WebAssembly modules 并 mount 文件系统。整体移植工作量少，支持作者关于 kSFS 可实用部署的论点（来源：正文，Section 6）。

## 7. Evaluation

### 7.1 Setup and Methodology

实验平台是 AMD EPYC 7443P server，24-core CPU 2.85 GHz，128 GiB RAM，Samsung 980 Pro 2TB SSD，运行 Debian 12 和 patched Linux 6.1.38（来源：正文，Section 7.1）。

评估文件系统包括 NTFS 和 exFAT 的 kSFS、FUSE、FUSE-zc、Linux implementations；另有基于 Bento/Rust 的 exFAT 实现，以及 ext4 Linux 作为参考。FUSE-zc 是作者修改的 FUSE kernel driver，支持 kSFS asynchronous zero-copy API 但不使用 in-kernel WebAssembly sandboxing。所有实验在 SSD 上创建 2 TB partition 并格式化为对应文件系统；每个 data point 运行 10 次并报告 median，标准差在 Table 4 和 figures 中给出（来源：正文，Section 7.1）。

### 7.2 Read/Write Performance

随机 read/write 使用 fio，block size 为 4 KiB，改变线程数，每次实验在 2 GiB files 上运行 10 秒，每个线程访问一个文件（来源：正文，Section 7.2）。Figure 3 显示 kSFS 在并发下比 FUSE 和 FUSE-zc 扩展性更好，但相对 Linux 仍有中等开销。

一个关键结果是：64 threads 下 kSFS exFAT random read peak throughput 为 430 kIOPS，比 FUSE 的 13.6 kIOPS 高 31×，比 FUSE-zc 的 137 kIOPS 高 2.14×，比 Linux 的 555 kIOPS 低 23%，比 Bento 的 623 kIOPS 低 31%（来源：Figure 3；正文，Section 7.2）。这说明 kSFS 的 in-kernel execution 对发挥 asynchronous zero-copy I/O 性能很关键。

顺序 read/write 使用 fio，block size 为 4 MiB，write 每 64 次操作 fsync 一次，单线程在 128 GiB file 上运行 10 秒。Table 4 显示 NTFS 中 kSFS read/write 为 2364 ± 58 MiB/s 和 1220 ± 13 MiB/s，FUSE 为 2151 ± 17 和 1005 ± 18，Linux 为 3325 ± 26 和 1501 ± 7；exFAT 中 kSFS read/write 为 2777 ± 18 和 1024 ± 139，FUSE 为 2414 ± 26 和 887 ± 86，Bento 为 1028 ± 73 和 725 ± 3，Linux 为 3036 ± 90 和 878 ± 89（来源：Table 4）。作者总结 kSFS NTFS sequential write 比 FUSE 高 21%，比 Linux 低 19%（来源：正文，Section 7.2）。

### 7.3 Benchmark Performance

作者使用 filebench 的 webserver、varmail 和 fileserver 三个默认 benchmark。Figure 4 显示多数场景中 kSFS 比 FUSE 和 FUSE-zc 性能更好；varmail 中差异较小且标准差较高（来源：Figure 4；正文，Section 7.3）。

fileserver benchmark 中，每个 benchmark 创建 50 threads，每个线程创建、写入、读取并删除文件。kSFS 相比 FUSE，在 NTFS 和 exFAT 上 throughput 分别高 14% 和 47%；相比 Linux，在 NTFS 和 exFAT 上分别低 89% 和 44%（来源：正文，Section 7.3；Figure 4）。作者解释 Linux NTFS/ext4 在临时文件场景中由于 close 后立即 delete 可避免实际写盘，而 FUSE/kSFS driver 会在 close 时写回 cache，因此差距较大；该优化与 kSFS 设计正交。

### 7.4 Application Performance

Small Files 实验使用 Linux kernel source tarball，大小 133 MiB，包含 81,048 个文件，解压后总大小 1489 MiB。流程包括 extracting tarball、copying extracted files、creating tarball，并报告每一步时间。Figure 5 显示 kSFS 相比 FUSE 平均时间更低：NTFS 低 25%，exFAT 低 21%；相比 Linux，kSFS 平均时间更高：NTFS 高 52%，exFAT 高 90%（来源：Figure 5；正文，Section 7.4）。

RocksDB 实验使用官方 benchmark script，包括 bulk load、random read、overwrite、read while writing。配置为 100,000,000 keys、512 MiB cache；read while writing 中 background write throughput 限制为 100 KiB/s；其他参数默认，例如 threads 为 64；后三个操作运行 60 秒（来源：正文，Section 7.4）。

Figure 6 显示 kSFS 显著优于 FUSE 和 Bento，并相对 Linux 只有中等开销。random read 中 kSFS NTFS throughput 为 1893 kOp/s，是 FUSE 的 60×，FUSE 为 31 kOp/s；同时比 FUSE-zc 的 1735 kOp/s 高 9.1%（来源：Figure 6；正文，Section 7.4）。文章总结该结果只比 Linux NTFS 低 2.4%（来源：正文，Section 7.6 / Section 11）。

### 7.5 Security and Completeness

CVE analysis 统计 NTFS-3G 过去五年的 28 个 CVEs：17 个 Buffer Overflow、7 个 Out-of-Bound Access、1 个 Null Pointer Dereference、1 个 Stack Overflow、1 个 Memory Exhaustion、1 个 Use After Free（来源：Table 5）。作者认为在 kSFS 中运行 NTFS-3G 时，这些漏洞不会导致 kernel crash、kernel exploit 或 denial-of-service，也不会影响 mounted disk 以外资源（来源：正文，Section 7.5）。

Fault isolation 实验构造了四类故障：Illegal Access、Denial-of-Service infinite loop、Stack Overflow unbounded recursive calls、CPU Exception division by zero（来源：Table 6）。kSFS 能捕获四类故障并及时终止 faulty sandbox，没有 kernel crash、stall 或其他异常（来源：正文，Section 7.5）。

Completeness 使用 pjdfstest POSIX test suite 测试 NTFS。Linux NTFS 通过 8777/8789，FUSE NTFS 通过 8780/8789，kSFS NTFS 通过 8780/8789；kSFS 通过了所有 FUSE 通过的测试，并比 Linux 多通过 3 个（来源：Table 7）。失败主要来自 NTFS hard links 与 POSIX 标准的细微语义差异。exFAT 未用于该测试，因为其实现并不试图完整遵守 POSIX（来源：正文，Section 7.5）。

### 7.6 Evaluation Summary

作者总结 kSFS 在 microbenchmarks、filebench 和真实应用中都显著优于 FUSE，并比 Linux 有中等性能开销，但提供 Linux 文件系统没有的强隔离。典型结果包括 kSFS NTFS sequential write 比 FUSE 高 21%、比 Linux 低 19%；RocksDB random read 中 kSFS NTFS 比 FUSE 高 60×，只比 Linux 低 2.4%（来源：正文，Section 7.6）。

## 8. Limitation

kSFS 当前只支持 WebAssembly sandbox 内 single-threaded execution，依赖 asynchronous zero-copy API 实现并发操作。作者认为设计上可兼容 WebAssembly multi-threading proposal，但需等相关 specification 完成（来源：正文，Section 8）。

kSFS 依赖 WebAssembly runtime 正确性，runtime bug 会引入新攻击面。作者指出可用 testing 和 verification 技术缓解，例如 WaVe verified WebAssembly runtime。WebAssembly code 也缺少传统 native binaries 的 ASLR、page protections、stack canaries 等 mitigation，但即使 sandbox 内被利用，kSFS 仍会隔离其对内核的影响（来源：正文，Section 8）。

## 9. Discussion

作者不声称 kSFS 方法可直接泛化到所有 kernel components，但指出许多 OS 已有 user-space driver interfaces，例如 VFIO、UMDF、DriverKit。未来可以探索将 repurposing microkernel-like interfaces 的思想用于这些接口。挑战之一是某些内核上下文如 interrupt handlers 必须快速返回，而 kSFS 当前依赖 kernel preemption 防 stall，不适用于 interrupt handlers（来源：正文，Section 9）。

隔离机制方面，kSFS 当前使用 WebAssembly，但复用 microkernel-like interface 的思想也可结合其他 SFI 或 hardware-based isolation，例如 PKS。若未来 eBPF 变得更 expressive 且约束更少，也可能作为通用 sandboxing mechanism（来源：正文，Section 9）。

## 10. Related Work

User-space OS extensions 包括 FUSE、UIO、VFIO 等，受 microkernel 思想启发，能提升安全性和可靠性，但存在明显性能开销。kSFS 与它们的区别是将执行放回 kernel 中，同时用 sandboxing 保留隔离（来源：正文，Section 10）。

Kernel security and isolation 相关工作包括 kernel testing、static analysis、driver isolation、eBPF-based extensions 等。作者指出 eBPF 已广泛用于 Linux 中的 sandboxed execution，但 verifier 要求 bounded execution，限制表达能力，不适合完整文件系统实现。已有一些工作将 WebAssembly 用于 kernel/unikernel/tracing 场景，kSFS 则用于实现 sandboxed file systems（来源：正文，Section 10）。

Memory-safe languages in kernel 方面，Redox、Biscuit、Rust-for-Linux、Bento 等展示了高层语言构建内核或文件系统的可能性。但作者强调 Rust 不能解决 kernel stalling、stack overflow 等可靠性问题，也难以复用大量 C 代码。kSFS 使用 WebAssembly 作为多语言 compilation target，能复用 C 文件系统代码，并提供比 Rust memory safety 更接近 fault isolation 的保证（来源：正文，Section 10）。

## 11. Conclusion

文章提出 kSFS：一个在 Linux kernel 中 sandbox 文件系统的框架，复用 FUSE protocol 作为安全接口，并使用 in-kernel WebAssembly execution。kSFS 在保持强隔离的同时只引入中等性能开销，且显著快于 user-space FUSE。最终评估显示，RocksDB random read 中 kSFS NTFS 达到 FUSE 的 60× throughput，并只比 Linux NTFS 低 2.4%（来源：正文，Section 11）。