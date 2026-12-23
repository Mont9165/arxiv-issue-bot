# SREORG: Refinement-Aware Program Specification Reorganization

- arXiv ID: `2612.36505v1`
- Authors: Yuxi Ling, Yufan Cai, Yuwei Liu, Xinyi Wan, Lin Huang, Minghua Wang, Naipeng Dong, Jin Song Dong
- Published: 2026-12-22
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.36505v1) | [pdf](https://arxiv.org/pdf/2612.36505v1)

## Abstract

Formal verification serves as a correctness oracle in many LLM-assisted code generation pipelines. However, its guarantees are only as reliable as the formal specifications they check against. While LLMs can generate specifications at large scale, the resulting specifications are often redundant, inconsistent, incomplete, and structurally disorganized, shifting the bottleneck from specification generation to specification validation and organization. In this paper, we present SREORG, a refinement-aware framework for reorganizing Hoare-style specifications, grounded in lattice theory. SREORG treats specifications as logical objects ordered by refinement, constructs specification orders, removes semantically redundant specifications, and identifies reuse opportunities where one implementation or proof can discharge multiple related specifications. When an expected domain structure is available, discrepancies between expected and recovered refinement relations can flag potential specification defects. We evaluate SREORG on 32,407 Verus and Dafny specifications from three public benchmarks. SREORG identifies about 15% redundant specifications and 961 specification orders. In the code-generation task, refinement-guided reuse achieves an average 20.94% task-reuse rate.
