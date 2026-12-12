# TFA: Adapting Tabular Foundation Models for Query Execution Time Prediction

- arXiv ID: `2612.17238v1`
- Authors: Dapeng Yin, Xinyi Zhang, Tao Li, Xiao Zhang, Wei Lu
- Published: 2026-12-10
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.17238v1) | [pdf](https://arxiv.org/pdf/2612.17238v1)

## Abstract

Accurate query execution time prediction is important for effective database management. However, we identify three limitations in existing methods: insufficient operator dependency modeling, overlooked configuration effects, and limited adaptability to changing database environments. To overcome these limitations, we propose TFA, which adapts a pretrained tabular foundation model (PTFM) for query execution time prediction by incorporating query-specific execution modeling. It employs lightweight tree-based models to predict operator execution behaviors and explicitly captures their dependencies through top-down propagation rules. It also encodes database configurations and their interactions with query plans to capture configuration-dependent costs. TFA integrates these database-specific features with a frozen PTFM, leveraging in-context learning (ICL) and residual correction for execution time prediction. To adapt to new environments, TFA incorporates labeled target queries into the PTFM's context without updating any model parameters. Extensive experiments show that TFA achieves the best prediction accuracy among representative baselines while maintaining competitive inference latency. Cross-environment evaluations further demonstrate its effective adaptation across data scales, hardware instances and database schemas without model fine-tuning.
