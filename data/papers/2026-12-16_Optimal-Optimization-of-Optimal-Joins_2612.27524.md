# Optimal Optimization of Optimal Joins

- arXiv ID: `2612.27524v1`
- Authors: Zheng Luo, Wim Van den Broeck, Sean Hoffmeister, Yisu Remy Wang
- Published: 2026-12-16
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.27524v1) | [pdf](https://arxiv.org/pdf/2612.27524v1)

## Abstract

There has been renewed interest in instance-optimal join algorithms for acyclic queries, as well as efforts to make them more practical. Execution of these algorithms is typically guided by a join tree. A query may have many different join trees, and any of them guarantees the optimal asymptotic complexity, yet choosing a good tree remains crucial for practical performance. In this paper, we present $O_3$, a linear-time algorithm that constructs an optimal join tree for any $α$-acyclic query. We implement $O_3$, its helper algorithms and the techniques to handle outer joins as the Efficient Semi-join Planner (ESP) in DuckDB while keeping the downstream executors as-is. Our experiments compare ESP and standalone $O_3$ with prior algorithms on standard benchmarks containing small queries, as well as synthetic ones spanning millions of relations. ESP speeds up query optimization by orders of magnitude on the large queries, and standalone $O_3$ plans million-relation queries within one second. On the small queries, ESP shows no regression against the baselines in the end-to-end time comprising optimization and execution.
