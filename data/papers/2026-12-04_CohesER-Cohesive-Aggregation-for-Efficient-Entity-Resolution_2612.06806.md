# CohesER: Cohesive Aggregation for Efficient Entity Resolution

- arXiv ID: `2612.06806v1`
- Authors: Haitong Tang, Haoyu Wang, Jiajie Fu, Xiangyu Ke
- Published: 2026-12-04
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.06806v1) | [pdf](https://arxiv.org/pdf/2612.06806v1)

## Abstract

Entity resolution (ER) partitions noisy records into clusters of distinct real-world objects. Standard pipelines first group candidates into blocks and then run a matcher inside each block. Because candidate pairs grow quadratically with block size, calling pretrained or large language models (PLMs or LLMs) during matching dominates runtime and API cost, while existing batching methods still pass every blocked record to the model. Vector blockers already map each record to a cached embedding whose cosine similarities build a weighted block-graph where duplicates form dense subgraphs weakly linked to other entities. CohesER adds a general Pre-Matching layer that contracts clear duplicate subgraphs into single medoid super-records of fixed token length before any model call. Because contraction is irreversible, we prove exact cohesive decomposition NP-complete and propose the $α$-Core-Clique (ACC) with a Top-Down Decomposition over an adaptive Median Absolute Deviation (MAD) floor per block. CohesER then resolves the quotient graph via a Question Selection Strategy (QSS) that greedily batches connected undecided pairs. Across nine benchmarks, Pre-Matching accelerates four PLM and LLM matchers by $4.9\times$ to $6.6\times$, and CohesER achieves top mean clustering accuracy at $1.6\times$ to $16.1\times$ lower API cost and $2.8\times$ to $24.4\times$ faster runtime than leading in-context clustering methods.
