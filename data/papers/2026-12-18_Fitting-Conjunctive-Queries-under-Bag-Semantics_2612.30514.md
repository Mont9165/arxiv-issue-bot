# Fitting Conjunctive Queries under Bag Semantics

- arXiv ID: `2612.30514v1`
- Authors: Pablo Barceló, Matthias Lanzinger, Miguel Romero
- Published: 2026-12-18
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.LO`
- Links: [abs](http://arxiv.org/abs/2612.30514v1) | [pdf](https://arxiv.org/pdf/2612.30514v1)

## Abstract

The fitting problem for database queries is a fundamental reverse engineering task: it asks whether given data examples can be explained by a query. This problem has been studied extensively for conjunctive queries (CQs) under set semantics, whereas the case of bag semantics remains much less understood. In this paper, we systematically study CQ-fitting under bag semantics, where examples specify the desired output multiplicities. We show that CQ-fitting is coNEXPTIME-complete when output multiplicities are encoded in unary and coN2EXPTIME-complete when they are encoded in binary. Thus, unary encoding preserves the complexity of the problem under set semantics, whereas binary encoding incurs an additional exponential. These results hold regardless of whether the input relations are sets (bag-set semantics) or bags (bag-bag semantics). We also study the size of fitting CQs when one exists. Finally, we consider the fitting problem for unions of CQs (UCQs) and show that its complexity remains the same as in the CQ case.
  Central to our approach is the homomorphism-count realizability problem: given relational structures $B_1,\dots,B_n$ and counts $k_1,\dots,k_n$, decide whether there exists a relational structure $A$ such that the number of homomorphisms from $A$ to $B_i$ is exactly $k_i$ for every $i$. We characterize realizability in terms of induced substructures of suitable direct products and establish tight complexity bounds for both unary and binary encodings of the counts.
