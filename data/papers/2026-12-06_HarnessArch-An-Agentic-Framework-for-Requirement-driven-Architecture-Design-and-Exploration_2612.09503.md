# HarnessArch: An Agentic Framework for Requirement-driven Architecture Design and Exploration

- arXiv ID: `2612.09503v1`
- Authors: Libo Shen, Rongliang Fu, Shuo Ren, Zhiyuan He, Wei Xuan, Zhenhua Zhu, Junying Huang, Xiaoming Chen, Yu Wang, Tsung-Yi Ho
- Published: 2026-12-06
- Primary category: `cs.AR`
- Categories: `cs.AR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.09503v1) | [pdf](https://arxiv.org/pdf/2612.09503v1)

## Abstract

Architecture design space exploration (DSE) typically assumes that experts have already selected an architecture through its simulator and defined the search problem. Automating these expert decisions remains challenging: direct generation with large language models (LLMs) struggles with routing among competing architecture families and constructing simulator-specific DSE workflows. We present HarnessArch, a framework that translates natural-language design requirements into concrete hardware configurations. It combines retrieved architectural knowledge with adversarial review to identify suitable architecture families and their simulator backends, then constructs their DSE workflows using execution feedback to refine code and revise unsuitable selections. The resulting workflows integrate Bayesian optimization with LLM proposals informed by the requirements and search history to guide costly evaluations. Experiments across three LLMs show that retrieval and adversarial review improve requirement interpretation and candidate selection, while retrieval and iterative feedback strengthen executable DSE construction. Search results demonstrate earlier progress toward high-quality designs with LLM-assisted BO and complementary architectural advantages across workloads. These findings support the feasibility of translating user intent into executable architecture exploration to identify hardware configurations that meet design requirements.
