# Lower Bounds and Linear-Time Dichotomies for Conjunctive Queries with Functional Dependencies and Partition Constraints

- arXiv ID: `2612.07381v1`
- Authors: Kyle Deeds, Timo Camillo Merkl, Daniel Paul-Pena, C. Seshadhri, Vaishali Surianarayanan
- Published: 2026-12-04
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.07381v1) | [pdf](https://arxiv.org/pdf/2612.07381v1)

## Abstract

Consider the classic problem of answering conjunctive queries with output variables over databases with functional dependencies (FDs). We study the problem of answering such queries with constant delay after linear-time preprocessing. We prove a complete dichotomy theorem for such queries, resolving an open problem from Carmeli and Kröll (2020). Assuming standard fine-grained complexity conjectures, a query with FDs can be answered with constant delay after linear-time preprocessing by a combinatorial algorithm if and only if it is FD-free-connex. (For full queries the dichotomy holds for arbitrary algorithms.) Our methods also apply to queries over relations with partition constraints (PCs), yielding a complete linear-time dichotomy for this setting as well. All of our results extend to sum-product queries over arbitrary commutative semirings, thereby capturing counting and optimization variants of query answering. Our main technical contribution is an extension of the clique embedding technique to FD-respecting hyperclique embeddings. This technique handles databases with FDs, and yields insight into queries that previous techniques could not manage, thereby leading to our precise dichotomy theorems.
