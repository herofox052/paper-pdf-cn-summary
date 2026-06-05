## PDF 暂不可用

- Title: DMGuard: Safeguarding Kernels from Physical-Page Use-After-Free Vulnerabilities
- Authors: Juhee Kim, Jaeyoung Chung, Dae R. Jeong, and Byoungyoung Lee, Seoul National University
- Official presentation URL: https://www.usenix.org/conference/usenixsecurity26/presentation/kim-juhee-dmguard

这篇 USENIX Security '26 Cycle 1 paper 在官方页面暂无可下载 PDF，因此没有使用 `paper-pdf-cn-summary` 生成全文 summary。

官方页面摘要：

This paper is currently under embargo, but the paper abstract is available now. The final paper PDF will be available on the first day of the conference. Modern kernels depend on the integrity of page tables to enforce advanced security measures. Although these defenses have effectively mitigated various attacks including memory corruption, adversaries have shifted their focus to compromise the page table itself to bypass existing protections. Such threats are exacerbated by the rise of heterogeneous address translation domains including separate CPU, GPU, and IOMMU page tables, which impose heavy demands on synchronization and coherence management. When a virtual address remains mapped to a physical page that has already been freed or reallocated, attackers can exploit this to access arbitrary physical memory. We call this physical-page use-after-free, distinct from traditional heap use-after-free that operates on virtual addresses. In this paper, we present DMGuard, the first runtime mitigation that comprehensively addresses physical-page use-after-free vulnerabilities across diverse translation domains. DMGuard leverages a lightweight, lockless mechanism to manage a state machine of physical pages to ensure no dangling mappings exist in the page tables. Evaluation of DMGuard on Android devices demonstrates that it effectively blocks all known physical-page use-after-free vulnerabilities with negligible performance overheads, demonstrating the practicality and effectiveness against emerging attacks.
