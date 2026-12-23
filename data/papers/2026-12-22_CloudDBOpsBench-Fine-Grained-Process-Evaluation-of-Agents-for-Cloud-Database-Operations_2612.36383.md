# CloudDBOpsBench: Fine-Grained Process Evaluation of Agents for Cloud Database Operations

- arXiv ID: `2612.36383v1`
- Authors: Zhaoyan Hong, Zhenghao Ding, Junhao Lan, Xinwei Yu, Xinyi Zhang, Shuang Liu, Shuangqiao Wu, Wei Lu, Yun Luo, Xiaoyong Du
- Published: 2026-12-22
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.36383v1) | [pdf](https://arxiv.org/pdf/2612.36383v1)

## Abstract

Evaluating agents for cloud database operations requires both realistic cloud-service tasks and fine-grained assessment of their execution processes. However, existing interactive benchmarks primarily focus on DBMS-level operations and end-to-end outcomes, leaving cloud-specific operations and step-level capabilities insufficiently evaluated. To address these limitations, we present CloudDBOpsBench, an interactive benchmark comprising 975 tasks across six cloud database products, covering 23 anomaly categories and six operational assistance domains. CloudDBOpsBench transforms real-world operational scenarios into executable tasks while preserving essential operational mechanisms and diagnostic evidence. For fine-grained evaluation, it constructs multi-path step-level references from expert annotations and diverse agent traces, and attributes execution events to task-critical steps, enabling step-level assessment through programmatic verification and LLM-based judgment. Experiments show that (1) agents often understand tasks but fail to complete them, (2) this gap varies across cloud database products, and (3) even successful agents may violate safety constraints or make unsupported claims.
