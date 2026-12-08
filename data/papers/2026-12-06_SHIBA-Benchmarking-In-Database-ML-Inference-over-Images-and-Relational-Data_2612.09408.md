# SHIBA: Benchmarking In-Database ML Inference over Images and Relational Data

- arXiv ID: `2612.09408v1`
- Authors: Douglass Oscarson, Jaykumar Tandel, Lulu Xie, Jia Zou, Arun Iyengar
- Published: 2026-12-06
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`, `cs.LG`
- Links: [abs](http://arxiv.org/abs/2612.09408v1) | [pdf](https://arxiv.org/pdf/2612.09408v1)

## Abstract

Emerging applications such as identity-document fraud detection require SQL queries that invoke machine learning inference over image data and tabular metadata together, nesting predictions in SELECT, WHERE, HAVING, and ORDER BY clauses. Modern database systems support such workloads through Python user-defined functions (UDFs), but their UDF execution models differ substantially in how inference is batched, parallelized, cached, and moved between the query engine and the Python runtime. No existing benchmark evaluates these design choices on realistic multi-modal AI/ML inference queries.
  We present SHIBA, a benchmark for in-database inference over images and relational data. SHIBA builds on the IDNet identity-document dataset and a synthetic toll-audit table, scaled to 1k, 10k, and 100k unique documents, and defines ten query templates instantiated as 20 queries with models spanning an XGBoost classifier, a customized CNN, ResNet50, and ViT. We evaluate five systems (Spark, PostgreSQL, EvaDB, DuckDB, and ClickHouse) with both naive and optimized Python UDF implementations, on CPU and GPU.
  Our results show that inference dominates end-to-end latency in nearly all queries, so performance is decided by the UDF execution mechanism rather than the relational engine: vectorized invocation matters most for lightweight models, model caching, parallelism, and GPU acceleration for heavy ones. We also identify concrete pitfalls, including duplicate UDF evaluation in Spark's ORDER BY plans and the inability to eliminate redundant UDFs across operators in all systems except ClickHouse, and show that no system dominates: Spark and PostgreSQL are the only systems to run every query at 1k and 10k scales on CPU/GPU, while EvaDB, DuckDB, and ClickHouse win on specific query shapes but lack generality or scalability. All datasets, models, queries, and scripts are publicly available.
