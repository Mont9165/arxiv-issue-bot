# InfraMaint: Can Coding Agents Maintain Low-Resource AI Infrastructure?

- arXiv ID: `2612.20437v1`
- Authors: Jiawei Liu, Can Chen, Zhuo Li, Yujie Zheng, Shenglin Wang, Jiaqian Wang, Yucong Huang, Keyu Chen, Wentian Qin, Bo Tang, Muning Wen, Ying Wen
- Published: 2026-12-13
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.20437v1) | [pdf](https://arxiv.org/pdf/2612.20437v1)

## Abstract

Coding agents have progressed rapidly on GPU-based AI infrastructure, yet their effectiveness on low-resource accelerators such as NPUs remains unclear. Existing benchmarks mostly evaluate isolated kernels or mature GPU repositories, leaving real-world maintenance on these platforms largely unevaluated. Therefore, we introduce InfraMaint, a repository-level benchmark in the Ascend NPU ecosystem comprising 157 verified tasks across nine repositories and four stack layers. Across eight configurations, agents resolve only 29.0\% of instances on average, with the strongest reaching 34.4\%. Diagnostic analysis reveals sharp cross-layer localization deficits, where supplying oracle edit locations raises resolution by 8.8 percentage points yet still leaves 62.2\% of runs unresolved. Further failure analysis traces these persistent errors to on-device NPU semantics, dispersed multi-file edits, platform build and runtime constraints, and search-heavy exploration. Our evaluation framework and agent runner are publicly available at https://github.com/AesliteC/INFRAMAINT.
