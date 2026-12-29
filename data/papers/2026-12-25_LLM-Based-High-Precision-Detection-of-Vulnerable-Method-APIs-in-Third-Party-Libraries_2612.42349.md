# LLM-Based High-Precision Detection of Vulnerable Method APIs in Third-Party Libraries

- arXiv ID: `2612.42349v1`
- Authors: Geng Li, Wang Lingxiang, Raymond Lin, Na Meng, Ying Zhang
- Published: 2026-12-25
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.42349v1) | [pdf](https://arxiv.org/pdf/2612.42349v1)

## Abstract

As modern Java applications increasingly depend on open-source libraries, vulnerable method APIs (VMs) in third-party components have become critical attack vectors in the software supply chain, enabling adversaries to compromise downstream applications. Many software composition analysis tools rely on pre-specified VM specifications derived from vulnerability-fixing commits (VFCs) or CVE descriptions. However, existing VM specifications are often inaccurate: they either over-approximate by treating all methods modified or removed as vulnerable, or under-approximate by relying on sparse CVE descriptions and thus miss truly vulnerable methods. To address that limitation, we conduct an empirical study of 627 VMs across 184 libraries by systematically analyzing CVE descriptions and their corresponding VFCs. Our findings show that (1) CVE descriptions rarely localize VMs: only 10% name both the vulnerable class and method, and 73% give no location at all; and (2) VFCs are noisy: only 15% of the methods they edit are vulnerable, so treating every edited method as a VM yields false positives. Building on these observations, we created VMSpot, a novel framework powered by the large language model (LLM) GPT-OSS-120B, to localize VMs given a CVE description and its VFC: it reconstructs method-level entities from the VFC and ranks them conditioned on the CVE description. On the 184-entry dataset, VMSpot achieves 0.86 MAP and 0.89 MRR, outperforming all prompt-based baselines and the Codex coding agent, and it reaches 0.91 MAP and 0.93 MRR on a temporal holdout of 30 CVE entries disclosed after the evaluated LLMs' training cutoffs. Across four LLM backbones, the open-source GPT-OSS-120B performs comparably to closed-source models. VMSpot bridges the information gap in vulnerability databases, and helps improve the accuracy of VM identification.
