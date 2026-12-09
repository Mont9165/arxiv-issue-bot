# A Typestate-Guided Agent with Multi-Dimensional Kernel Knowledge for Cost-Effective Bug Detection

- arXiv ID: `2612.12419v1`
- Authors: Tuo Li, Shi-Min Hu
- Published: 2026-12-08
- Primary category: `cs.OS`
- Categories: `cs.OS`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.12419v1) | [pdf](https://arxiv.org/pdf/2612.12419v1)

## Abstract

Detecting bugs in the Linux kernel remains challenging. Traditional static analysis scales to the entire kernel but often produces false positives because it cannot capture kernel-specific semantic information. LLM-based agents can reason about such information, but applying them to the Linux kernel is expensive and may require processing substantial irrelevant context.
  We present KernelSleuth, a typestate-guided agent with multi-dimensional kernel knowledge for cost-effective Linux bug detection. It collects information from source code, comments, documentation, and build information to construct multi-dimensional kernel knowledge. It then performs alias-aware typestate analysis to identify potential bugs and narrow the verification space. Finally, an agent uses the constructed knowledge to verify reports and eliminate false positives. By focusing verification on potential bug reports and providing precise evidence, KernelSleuth reduces the amount of information that must be analyzed.
  We evaluate KernelSleuth, powered by DeepSeek-V4.1-Flash, on Linux 6.16 for null-pointer dereferences, use-before-initialization, and use-after-free bugs. It identifies 109 potential issues, 80 of which are confirmed as real bugs, yielding a 26.6% false-positive rate. Of the 80 bugs, 54 were fixed in subsequent Linux versions, while 26 were previously unknown. We reported all previously unknown bugs to developers, and 22 have been confirmed. Notably, 8 bugs have received CVE identifiers. Analyzing the entire Linux kernel incurs approximately $32 in API costs. These results demonstrate that KernelSleuth enables practical, cost-effective LLM-assisted bug detection at the scale of a production operating system kernel.
