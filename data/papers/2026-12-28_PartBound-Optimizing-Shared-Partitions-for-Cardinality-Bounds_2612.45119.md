# PartBound: Optimizing Shared Partitions for Cardinality Bounds

- arXiv ID: `2612.45119v1`
- Authors: Chaowei He, Fanxiang Meng, Yuanjun Liu, Weijie Shi, Qingzhi Ma, An Liu
- Published: 2026-12-28
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.45119v1) | [pdf](https://arxiv.org/pdf/2612.45119v1)

## Abstract

Degree sequences are widely used in pessimistic cardinality estimation. Sorted degree sequences capture skew but discard key identities. When frequent keys differ across relations, bounds based on these sequences can be loose. We introduce PartBound, a pessimistic cardinality estimator for multiway equijoins with selection predicates. PartBound partitions each join-key domain across relations and stores per-group summaries of filtered and unfiltered frequencies. It chooses partitions by minimizing two sources of slack in local join bounds: the misalignment of degree profiles and the use of group maxima for additional join columns. We characterize when these losses vanish, prove that optimal shared partitioning is NP-hard, and develop a greedy algorithm with a computable bound on its optimality gap. At query time, PartBound combines group summaries without accessing base relations.
  Experiments show that reassigning keys substantially changes bound tightness even when singleton keys and group sizes remain fixed. Across 16,296 join subplans, PartBound never underestimated, and its median estimate-to-truth ratio ranged from 1.08 to 1.37 across four workloads.
