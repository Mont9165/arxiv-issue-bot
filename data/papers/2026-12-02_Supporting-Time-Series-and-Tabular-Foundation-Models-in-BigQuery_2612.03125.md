# Supporting Time Series and Tabular Foundation Models in BigQuery

- arXiv ID: `2612.03125v1`
- Authors: Haoming Chen, Qiang Hao, Xi Cheng, Haiyang Qi, Jenny Ortiz, Jiashang Liu, Chaoyi Shen, Zehao Xu, Omid Fatemieh, Jing Jing Long, Yichen Zhou, Rajat Sen, Weihao Kong, Ayush Jain, Erez Louidor Ilan, Petros Mol, Abhimanyu Das, Steve Thomas, Weijie Shen
- Published: 2026-12-02
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.03125v1) | [pdf](https://arxiv.org/pdf/2612.03125v1)

## Abstract

Traditional database machine learning (DBMS-ML) systems rely on task-specific model training, which introduces operational complexity, resource-intensive training phases, and artifact-management overhead. Foundation Models (FMs) for time series (e.g., TimesFM) and tabular data (e.g., TabFM) enable training-free SQL inference -- via zero-shot forecasting and in-context learning -- directly on database tables. However, integrating multi-hundred-million-parameter models into a distributed query engine like BigQuery presents severe challenges in worker memory consumption, quadratic O(n^2 + nm^2) attention complexity, and distributed execution alignment.
  In this paper, we present the design and production deployment of native TimesFM (AI.FORECAST) and TabFM (AI.PREDICT) in BigQuery. To address their distinct computational bottlenecks, we develop tailored execution architectures and systems optimizations: for TabFM, a decoupled two-stage prefill-decode architecture with 1 MB chunked Key-Value cache broadcast, stage-scoped shared-memory reuse, and deterministic class-balanced subsampling eliminates redundant in-context learning across workers and bounds per-worker decode memory; for TimesFM, a one-stage hash-partitioned C++ TFLite runtime delivers a 2.29x speedup over Python PyTorch, while 8-bit integer quantization provides an additional 2.53x resident memory reduction (4.15x combined) and 3.58x faster cold initialization with a -0.29% mean MASE shift. We evaluate our system across 56 GIFT-Eval time series benchmarks, enterprise forecasting workloads scaling to 10 million time series, and 51 TabArena tabular tasks. Our results prove the effectiveness of the integration, demonstrating that zero-shot foundation models scale to billions of rows and match or outperform fully trained models like XGBoost without manual training pipelines.
