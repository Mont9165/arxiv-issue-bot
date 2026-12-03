# MergePipe: A Budget-Aware Data Management System for Scalable LLM Merging

- arXiv ID: `2612.04074v1`
- Authors: Yuanyi Wang, Guanghao Zhu, Yanggan Gu, Su Lu, Yifan Yang, Xijun Xiang, Xuhuan Li, Kunxi Li, Zihao Wang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang
- Published: 2026-12-02
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.04074v1) | [pdf](https://arxiv.org/pdf/2612.04074v1)

## Abstract

Large language model (LLM) merging has become a key technique in modern LLM development pipelines, enabling the integration of multiple task- or domain-specific expert models without retraining. However, as the number of experts grows, existing merging implementations treat model parameters as unstructured files and execute merges in a stateless, one-shot manner, leading to excessive I/O, redundant parameter scans, and poor scalability. In this paper, we present MergePipe, a data management system for scalable LLM merging. MergePipe is the first system that treats LLM merging as a data management and execution problem, and introduces a catalog-driven abstraction over model parameters, merge plans, and execution lineage. At its core, MergePipe employs a cost-aware planner that explicitly models expert parameter I/O and enforces user-specified I/O budgets, followed by an execution engine that materializes complete merged checkpoints with replayable manifests. Our key insight is that while base model reads and output writes are unavoidable, expert parameter reads dominate merge cost and constitute the primary controllable optimization target. By making expert access budget-aware throughout planning and execution, MergePipe reduces repeated full-expert scans. On real-world foundation-model checkpoints with growing pools of specialized experts, MergePipe reduces expert reads by up to 78.7% under a 25% I/O budget and achieves a 6.86x end-to-end speedup when repeated merges reuse operator preparation. Across eight benchmarks, dense and sparse merges remain competitive at about one-quarter expert access and can outperform full-read merging. Our system is available at https://github.com/wyy-code/mergepipe.
