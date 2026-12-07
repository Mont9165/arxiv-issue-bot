# Vector Joins in a GPU SQL Engine

- arXiv ID: `2612.06699v1`
- Authors: Dinh Huu Duc Nguyen, Yayen Lin, Corey Nolet, Xiangyao Yu
- Published: 2026-12-04
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.DC`
- Links: [abs](http://arxiv.org/abs/2612.06699v1) | [pdf](https://arxiv.org/pdf/2612.06699v1)

## Abstract

Vectors are becoming a standard data type in databases. While database engines typically serve vector search as a lookup of one query vector or a small batch, a growing class of workloads require joining two columns of vectors within a query, such as semantic deduplication, entity resolution, and offline recommendation. We call this operation a vector join. It resembles a relational join but is far more compute-intensive due to performing hundreds to thousands of multiply-adds per vector pair. Therefore, this computation pattern suits a GPU better than a CPU. We present a GPU-optimized vector join operator, its exact and approximate variants, and integrate it into Sirius, a GPU-native analytics engine. Vector join can be expressed in SQL and integrated into a query plan mixed with conventional SQL operators. We build vector joins using a new abstraction, the in-GPU vector join kernel, which joins two batches of vectors that fit in GPU memory. Our kernel is implemented using NVIDIA cuVS brute-force search, with two additional optimizations: (1) a fused per-row threshold filter and (2) vector quantization without sacrificing exactness; together they speed up the join kernel by 7.2-9.7x. Built on top of the join kernel, the Sirius exact join is 10-91x and 400-7,400x faster than Faiss and DuckDB on the CPU, respectively; the Sirius partition-based approximate join is 3.0-18x faster than an index join over a GPU vector index (IVF-SQ) and 102-178x faster than DuckDB's HNSW index join on the CPU (index build time included). On complex SQL queries with integrated vector joins, Sirius is 48-2,600x faster than DuckDB and 4.2-87x faster than MaxVec.
