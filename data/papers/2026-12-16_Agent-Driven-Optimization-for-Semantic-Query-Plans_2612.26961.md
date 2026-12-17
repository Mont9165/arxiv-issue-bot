# Agent-Driven Optimization for Semantic Query Plans

- arXiv ID: `2612.26961v1`
- Authors: Joy Ren, Matthew Russo, Michael Cafarella, Tim Kraska, Samuel Madden
- Published: 2026-12-16
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.26961v1) | [pdf](https://arxiv.org/pdf/2612.26961v1)

## Abstract

Semantic query processing engines use LLM-powered maps, filters, joins, and aggregates to query large unstructured datasets. These engines execute trees of LLM-powered and relational operators called semantic query plans. Optimizing these plans is difficult due to the combinatorial nature of the plan search space and the complex performance trade-offs between optimizations. Current optimizers for these plans are ineffective and inefficient: they often fail to find the best-performing plans and have large optimization overheads. To address these limitations, we present RAPTOR: an agent-driven query optimizer that efficiently finds high-performing plans by iteratively exploring the dataset and plan performance, writing semantic query plans, and learning optimization trade-offs. Unlike existing optimizers that use predefined algorithms to apply one optimization at a time, our agent-driven framework fully leverages frontier LLMs' strong reasoning capabilities to make several high-potential query rewrites and accelerate the search process. Furthermore, RAPTOR supports a broader space of operator- and plan-level optimizations and is equipped with finer-grained metrics to better understand complex interactions between operators. We evaluated RAPTOR on workloads with varying domains, query tasks, and query complexity against baselines and MOAR, a state-of-the-art optimizer. RAPTOR's plans achieved higher quality than any plan on MOAR's frontier in 28% of queries with an average $1.12\times$ quality improvement, and, averaged over the remaining queries, $3.79\times$ lower cost than a MOAR plan with similar quality. RAPTOR achieved these gains while also searching very efficiently. Averaged across searches, 58% of RAPTOR's explored plans improved the cost-quality Pareto frontier (only 23% of MOAR's did) and RAPTOR incurred $6.05\times$ and $2.89\times$ lower optimization cost and latency.
