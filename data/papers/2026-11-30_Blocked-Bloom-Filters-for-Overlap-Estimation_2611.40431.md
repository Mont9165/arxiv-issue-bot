# Blocked Bloom Filters for Overlap Estimation

- arXiv ID: `2611.40431v1`
- Authors: Alexandre Evfimievski, Anup Rao, Yeshwanth Vijayakumar, Tung Mai
- Published: 2026-11-30
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2611.40431v1) | [pdf](https://arxiv.org/pdf/2611.40431v1)

## Abstract

Estimating the cardinality of set overlaps and set-algebra expressions over sketched sets is a common operation in marketing research and audience analytics. We develop efficient methods for these estimates over large-capacity single and blocked Bloom filters (BFs). We study cardinality and overlap estimation from truncated BFs and derive first-order variance approximations to guide partial-read budgeting. We extend these estimators to multi-block Bloom filters (MBFs) that partition a sketch into hash-routed blocks for efficient parallelization in relational databases. Truncation in MBFs becomes a choice of how many blocks we must read. Building on this, we give a three-phase method for accuracy-limited cardinality estimation of set-algebra expressions and implement it for pairwise overlaps, where reading only enough blocks to meet a user-specified precision yields a 10-100x speedup. We scale the method to the cross-overlap problem: estimating all pairwise overlaps between two collections of MBFs to the same target accuracy. Our SQL cross-overlap implementation controls I/O and storage costs through careful shared-block management, adaptive batching, and compressed block representation. We adapt a known rANS codec to compress run-length encoded sparse bit-vectors to within a few percent of the Shannon bound. We evaluate the framework on Snowflake and analyze how MBF parameters shape the accuracy vs. efficiency vs. storage trade-off.
