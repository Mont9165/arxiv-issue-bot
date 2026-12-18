# Reducing Communication and Comparisons in Block Nested-Loop Join

- arXiv ID: `2612.27673v1`
- Authors: Arian Dehnavizadeh Zardoshti, Shiva Jahangiri
- Published: 2026-12-17
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.27673v1) | [pdf](https://arxiv.org/pdf/2612.27673v1)

## Abstract

Database management systems (DBMSs) use block nested-loop join (BNLJ) as a general fallback for arbitrary predicates when a specialized join algorithm or suitable index is unavailable. Although BNLJ is commonly modeled by its I/O cost, its runtime can be dominated by the product of the input cardinalities. This paper studies two complementary optimizations. At the cluster level, matrix distribution partially replicates both inputs and is compared with broadcasting the outer relation. At the worker level, Sorted-BNLJ sorts each resident outer block and independently sorts each inner frame during its first scan. For predicates that define monotone key ranges, it uses the ordered inner tuples to search for candidate ranges in the outer block, avoiding an exhaustive Cartesian sweep. Frame-local sorting requires no external merge pass, and the conventional sweep remains available for unsupported predicates. At the base input ratio, the best matrix reduces logical input delivery over broadcast by 24% on 16 workers and 56% on 64. In our synthetic equality workload on 16 workers, conventional BNLJ performs 670 to 911 times as many comparison-oriented operations as the Sorted-BNLJ estimate, while counted points are 9% to 12% below that estimate. We validate the models with counted simulation and separate reference implementations.
