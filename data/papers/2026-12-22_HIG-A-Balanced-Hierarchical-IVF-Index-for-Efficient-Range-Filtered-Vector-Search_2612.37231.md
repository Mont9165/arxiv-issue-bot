# HIG: A Balanced Hierarchical IVF Index for Efficient Range-Filtered Vector Search

- arXiv ID: `2612.37231v1`
- Authors: Sangqi Zhang, Liwei Wang, Shuhao Zhang, Yujie Shu, Qing Xie, Zhiyong Peng
- Published: 2026-12-22
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.37231v1) | [pdf](https://arxiv.org/pdf/2612.37231v1)

## Abstract

Filtered vector search has become a fundamental capability in modern retrieval systems, as many applications need to combine semantic nearest-neighbor search with structured constraints. Applications such as online product search and RAG systems require vector indexes to serve metadata-filtered queries while incorporating incremental data. Existing hybrid indexes, however, cannot balance query performance and update throughput on such evolving workloads. To address this challenge, we propose HIG, a dynamically updatable index that augments a two-level IVF hierarchy with portal centroid graph refinement, enabling cross-partition routing repair under a fixed probing budget without vector-level graph maintenance. To quantify the query-update trade-off, we introduce the matched-recall Query-Update Geometric Mean (QUGM) as a unified metric for evaluating query-update efficiency. Experiments show that HIG achieves the highest trade-off across all three evaluated datasets, demonstrating the best overall balance between query and update performance.
