# MAP-Bench: Benchmarking Cross-Model Analytical Pipelines in Multi-Model Database Systems

- arXiv ID: `2611.38913v1`
- Authors: Yuhan He, Tiezheng Nie, Zihao Wen, Zhenyu Gou, Derong Shen, Yue Kou, Sheng Wang, Jiaheng Lu
- Published: 2026-11-28
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2611.38913v1) | [pdf](https://arxiv.org/pdf/2611.38913v1)

## Abstract

Multi-model database systems are evolving to natively support relational, document, graph, and increasingly vector data. This trend is driven by applications like Retrieval-Augmented Generation (RAG), which require cross-model analytical pipelines. However, existing multi-model benchmarks lack vector integration, rely on synthetic data struggling to preserve cross-model semantic consistency, and organize workloads by application domains rather than execution characteristics. To bridge this gap, we present MAP-Bench, a benchmark for cross-model analytical pipelines over these data models. Derived from OpenAlex, an open scholarly dataset, MAP-Bench offers a semantically consistent dataset where entities are coherently represented across models and linked via global identifiers. Its workload suite organizes queries into four execution patterns, including hybrid-lookup, attribute-aggregation, vector-similarity, and graph-traversal to reflect realistic analytical workflows. Beyond latency, MAP-Bench also evaluates resource usage and query complexity. Results show that pattern-oriented workloads reveal distinct performance bottlenecks related to join strategies, parallelism, vector search placement, and graph traversal mechanisms. No single system dominates across all patterns, while polyglot orchestration requires an estimated 2-4 times the query-writing effort of unified multi-model query languages.
