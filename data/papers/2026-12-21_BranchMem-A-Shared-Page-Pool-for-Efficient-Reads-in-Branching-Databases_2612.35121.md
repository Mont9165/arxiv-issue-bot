# BranchMem: A Shared Page Pool for Efficient Reads in Branching Databases

- arXiv ID: `2612.35121v1`
- Authors: Arsalan Khan, Hamid Alian, Denghong Liao, Yifei Qi, Xi Chen
- Published: 2026-12-21
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.35121v1) | [pdf](https://arxiv.org/pdf/2612.35121v1)

## Abstract

LLM agents increasingly explore alternative actions by forking database state, and disaggregated databases make such forks cheap by sharing unchanged pages across branches in storage. Reading a branch, however, remains expensive. Each branch runs on its own compute node with a cold buffer pool, so the storage layer reconstructs every inherited page version separately for each branch that reads it, even when sibling branches read the same versions. We present UBPool, a shared page pool built on UnifiedBus (UB), Huawei's high-speed hardware interconnect that provides memory-semantic access to remote resources through load/store, asynchronous read/write, and atomic operations. The pool holds reconstructed page versions once and serves them to all compute nodes. The PageServer fills the pool, and compute nodes read from it directly over UB. UBPool identifies each page version by the write that created it rather than by the branch that requests it. Branches that inherit the same version therefore find the same entry without coordination, and only the first request pays for reconstruction. We implement UBPool in openGauss with a Neon-style disaggregated storage layer and evaluate it on BranchMem, a branching workload derived from agent-memory evolution. Without the pool, the PageServer reconstructs each page version 26 times on average across a 155-branch tree. UBPool removes 93.8% of PageServer fetches and reduces page transfer from 1.77GB to 112MB. It serves a hit in about 4$μ$s instead of about 237$μ$s for a fetch, and it shortens execution of the full tree by 24% with 20000 memories in the store.
