# Many Cardinalities, One Sketch: Continuous Estimation for Temporal Kernels

- arXiv ID: `2612.33105v1`
- Authors: Alberto Ferreira, Augusto Peres, Iker Perez, Guilherme Jardim, Ana Sofia Gomes, Hugo Ferreira, Pedro Bizarro
- Published: 2026-12-20
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.DS`
- Links: [abs](http://arxiv.org/abs/2612.33105v1) | [pdf](https://arxiv.org/pdf/2612.33105v1)

## Abstract

Real-time stream processing demands tracking the distinct cardinality of events across complex, time-weighted profiles, including sliding windows. However, standard approximate query processing methods for cardinality estimation cannot natively expire historical data, forcing systems to rely on orchestrated workarounds. These include retaining dense arrays of explicit timestamps, deploying background sweeping threads, or maintaining redundant parallel sketches to answer temporal queries. In this paper, we introduce a continuous streaming priority sketch capable of natively tracking distinct cardinality over a broad class of temporal kernels. Unlike prior models, we achieve bounded temporal estimations by decoupling the data structure's internal orchestration from the target aggregation: distinct items are projected into a hash-coordinated priority space driven by an exponentially decayed base measure. This yields a unified state that evaluates temporal kernel profiles via a single Horvitz-Thompson estimator. To ensure hardware efficiency, we integrate stochastic quantization with logarithmic spacing guarantees, compressing temporal dynamics into a fractional state with minimal overhead. By eliminating explicit timestamps, pointer-chasing, and asynchronous sweepers, our data structure delivers state-of-the-art throughput and memory footprint, with bounded error guarantees. Empirical evaluations across dense, sparse and volatile arrival regimes demonstrate significantly higher throughput and lower memory consumption than popular baselines, even on the restricted subset of temporal queries they natively support.
