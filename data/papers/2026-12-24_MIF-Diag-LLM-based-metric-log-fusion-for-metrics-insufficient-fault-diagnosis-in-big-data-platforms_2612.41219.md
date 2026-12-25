# MIF-Diag: LLM-based metric-log fusion for metrics-insufficient fault diagnosis in big-data platforms

- arXiv ID: `2612.41219v1`
- Authors: Xuewei Chen, Gou Tan, Pengfei Chen
- Published: 2026-12-24
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.41219v1) | [pdf](https://arxiv.org/pdf/2612.41219v1)

## Abstract

Fault diagnosis is important for timely recovery in big-data platforms. Existing multimodal methods combine metrics and logs for fault diagnosis. However, metrics collected within a monitoring window can provide limited information for distinguishing fault types. Existing studies mainly examine the effect of removing metrics and provide limited evidence about fault diagnosis under this condition. We define such cases as metrics-insufficient faults (MIFs) and construct HadoopMIF to evaluate fault diagnosis under this condition. HadoopMIF pairs metrics and logs from the same monitoring window and records collection groups for evaluation. We propose MIF-Diag to combine diagnostic information from logs with complementary information from metrics. We extract features from both sources and use feature tokenization to convert them into a fixed-length sequence of embeddings for a pretrained large language model. We train DoRA adapters for fault detection and transfer the learned parameters to initialize fault classification. In group cross-validation on HadoopMIF, metrics alone yield a mean Cause Macro-F1 of 41.89%. Joint inputs achieve 89.72%, an improvement of 11.49 percentage points over logs alone. With fault detection decisions fixed, adapter transfer improves Cause Macro-F1 by 1.30 percentage points over direct fault classification training. After separate training on public Spark data, the fault detection model achieves 87.77% mean binary Macro-F1.
