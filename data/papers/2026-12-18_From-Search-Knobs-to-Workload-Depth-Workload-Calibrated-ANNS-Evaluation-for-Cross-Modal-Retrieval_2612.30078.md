# From Search Knobs to Workload Depth: Workload-Calibrated ANNS Evaluation for Cross-Modal Retrieval

- arXiv ID: `2612.30078v1`
- Authors: Hyojeong Yun, Hyunjoon Kim, Wook-Shin Han
- Published: 2026-12-18
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.30078v1) | [pdf](https://arxiv.org/pdf/2612.30078v1)

## Abstract

Approximate Nearest Neighbor Search (ANNS) benchmarks commonly compare indexes at fixed small retrieval depths such as K=10 or K=100. This convention can misrepresent cross-modal candidate generation, where the first-stage index must retrieve a candidate pool large enough to include task positives for a downstream reranker. We show that this depth is a workload property rather than a benchmark constant: on image-text workloads, the exact embedding depth needed for semantic coverage can range from hundreds to hundreds of thousands of candidates. We present a workload-calibrated experimental analysis of ANNS indexes in this large-K regime. We distinguish semantic coverage depth, which measures how deep exact embedding search must retrieve to include task positives at a target coverage level, from reranker-effective depths, which identify representative measured depths with near-optimal downstream utility. Using these depths, we re-evaluate representative raw-distance graph, out-of-distribution (OOD)-specialized graph, graph-quantization hybrid, partition-based, and scan-like methods under both KNN-Recall@K and task-level Target-Hit@K. Our results show that ANNS leaderboards are depth-dependent. Graph-quantization hybrids such as SymphonyQG are strong at shallow and moderate depths, but workload-calibrated depths expose different winners depending on the dataset, depth, and accuracy objective. Representative latency breakdowns explain this shift: raw graph search increasingly exposes frontier and visited-state costs, compressed graph search reduces scoring cost while retaining traversal overhead, and partition-based methods can benefit from contiguous scoring over selected partitions. These findings support depth-aware ANNS evaluation: measure semantic coverage and reranker utility, specify the accuracy objective, and compare routing and scoring implementations at the resulting depths.
