# PDG: A Power-Decoupled Graph Index for High-Dimensional Reverse k-Nearest Neighbor Search

- arXiv ID: `2612.12994v1`
- Authors: Siyuan Liang, Rong-Hua Li, Qiangqiang Dai, Hongchao Qin, Guoren Wang
- Published: 2026-12-08
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.12994v1) | [pdf](https://arxiv.org/pdf/2612.12994v1)

## Abstract

Reverse $k$-nearest neighbor (R$k$NN) search retrieves all database objects for which a query $q$ lies among their $k$ nearest neighbors. Existing high-dimensional hybrid indexes rely on indirect original-space navigation and materialized reverse-neighbor lists, incurring substantial persistent memory and maintenance costs. In this paper, we investigate metric-topology decoupling for varying-$k$ R$k$NN search. We establish a shared order-statistic structure of power-distance fields induced by exact $k$-NN radii and derive a conditional $k$-invariant navigation residual bound, motivating the reuse of a single original-space proximity graph across different neighborhood sizes. Guided by this analysis, we present PDG, a compact single-graph index that combines direct full-dimensional L2 power-distance traversal with zero-fallback Bounded Monotonic Radius Compression (BMRC). PDG further supports sequential approximate interleaved insertions and logical deletions without maintaining reverse-neighbor lists. Experiments on million-scale benchmarks show that default PDG (BMRC-8bit) requires 4.2-5.2x less persistent auxiliary index space than tuned HRNN, achieves up to 2.09x its throughput on SIFT1M across varying-$k$ workloads (1.93x at $k=10$), and offers competitive space-throughput trade-offs across the remaining evaluated datasets. After 20,000 sequential interleaved updates, sampled affected-set audits yield over 99.6% mean recall, while Macro Recall remains within 0.03 percentage points of a fresh rebuild on the same post-update active set.
