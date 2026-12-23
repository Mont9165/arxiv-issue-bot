# BridgeSQL: Bridging the Synthesis-Execution Gap in Text-to-SQL with Execution-Grounded Data Curation

- arXiv ID: `2612.36467v1`
- Authors: Yin Zhu, Yifu Liu, Teng Cao, Bin Yang
- Published: 2026-12-22
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.36467v1) | [pdf](https://arxiv.org/pdf/2612.36467v1)

## Abstract

From-scratch data synthesis has emerged as a promising approach for training Text-to-SQL models, yet a critical Synthesis-Execution Gap persists: existing pipelines produce structurally rich schemas and candidate queries but often lack sufficiently informative populated databases, limiting execution-grounded data curation and training. We propose BridgeSQL, a pipeline-agnostic, execution-grounded framework for data curation designed as a downstream stage of from-scratch synthesis pipelines. BridgeSQL introduces two core mechanisms: (1) Code-Driven Database Population, which transforms empty schemas into realistic, large-scale databases via LLM-generated code, and (2) Execution-Grounded Peer Review, which uses multi-model agreement over execution results to screen candidates and construct training targets. The resulting curated datasets naturally support both Supervised Fine-Tuning and Reinforcement Learning from Verifiable Rewards. Using the same SFT recipe on a 7B model, BridgeSQL-48k achieves 60.1% average execution accuracy across seven cross-domain benchmarks, surpassing the 58.2% achieved by SynSQL-2.5M; GRPO-based RLVR further raises its performance to 61.7%.
