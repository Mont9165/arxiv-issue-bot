# SWAN-AISQL: Relational Techniques for Efficient Semantic Query Execution

- arXiv ID: `2612.10198v1`
- Authors: Fuheng Zhao, Paweł Liskowski, Ganesh Gopalakrishnan, Chunwei Liu, Dimitris Tsirogiannis
- Published: 2026-12-07
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.10198v1) | [pdf](https://arxiv.org/pdf/2612.10198v1)

## Abstract

Semantic AISQL queries are increasingly used to analyze mltimodal data at scale by combining relational operators with semantic operators, in which semantic operators send requests to large language model (LLM) endpoints. As a result, in semantic queries, model inference dominate the execution cost, especially when a plan repeats requests or evaluates inputs that later operators discard. We present SWAN-AISQL, a query engine built as a DuckDB extension. At planning time, the optimizer uses semijoin reduction, limit pushdown, and semantic filter pull-up to restrict inference to rows that survive relational operations. At execution time, AIMaps evaluate each semantic operator once per distinct input and share its answer across rows. For semantic joins, a factorized representation lets the engine use these shared answers to prune candidate matches before materializing joined tuples and also limiting intermediate growth after semantic filter pull-up. The engine orders predicates at runtime based on evaluation cost, learned selectivity, and the number of rows that can reuse each answer. For the requests that remain, it schedules those with common prompt prefixes to take advantage of provider-side caching. In an evaluation of six AISQL systems across five workloads from three benchmarks, SWAN-AISQL ranks among the top two for answer quality on four and finishes fastest on four. On SemBench MOVIE, it achieves the highest answer quality and finishes second. On SWANBench 2.0, speedups in average query latency range from 1.95x over Sema to 6.10x over PLOP-DP. On HybridBench, SWAN-AISQL uses the same semantic prompt templates as PLOP-DP and matches its answer quality with 17.5% fewer requests, 43.7% lower inference cost, and 18.8% lower average query latency.
