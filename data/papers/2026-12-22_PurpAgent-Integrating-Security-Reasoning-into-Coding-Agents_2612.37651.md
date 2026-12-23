# PurpAgent: Integrating Security Reasoning into Coding Agents

- arXiv ID: `2612.37651v1`
- Authors: Yifeng Ding, Zhe Wang, Haoyu Zhai, Xinzhuo Li, Xiaona Zhou, Ismini Lourentzou, Lingming Zhang, Gang Wang
- Published: 2026-12-22
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.CL`, `cs.LG`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.37651v1) | [pdf](https://arxiv.org/pdf/2612.37651v1)

## Abstract

Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security obligations that guide verification and repair in the original coding trajectory. We further develop PurpAgent 27B by applying mutual supervised fine-tuning on synthesized coding and security-review trajectories, equipping a single model to perform both agent roles natively. On SusVibes, PurpAgent Harness improves the joint functional and security pass rate (SecPass) by 2.15-14.52 percentage points over mini-SWE-agent across seven LLM backends, while maintaining or improving the functional pass rate (FuncPass) in general. Within the same harness, PurpAgent 27B achieves 36.56% FuncPass and 17.74% SecPass, improving over its base model by 11.29 and 6.99 percentage points, respectively, and leading open-source models of comparable size on both metrics. Third-party red-teaming further shows that PurpAgent Harness increases the proportion of Secure Apps from 35.0% to 55.0% with PurpAgent 27B, demonstrating improved robustness against adaptive exploitation attempts.
