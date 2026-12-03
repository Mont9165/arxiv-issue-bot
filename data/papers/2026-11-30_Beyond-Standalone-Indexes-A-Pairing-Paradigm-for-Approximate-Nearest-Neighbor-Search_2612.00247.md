# Beyond Standalone Indexes: A Pairing Paradigm for Approximate Nearest Neighbor Search

- arXiv ID: `2612.00247v1`
- Authors: Ahmed Samin Yeaser Kabir, Xiao Luo, Dimitris Dimitropoulos, Nikos Mamoulis, John Paparrizos
- Published: 2026-11-30
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.00247v1) | [pdf](https://arxiv.org/pdf/2612.00247v1)

## Abstract

Similarity search is a core database operation, and large-scale deployments rely on approximate nearest neighbor search (ANNS) methods from four main families: graph, quantization, hashing, and tree methods. Each family offers distinct recall--search--construction trade-offs. Prior evaluations provide limited insight into how the results of different ANNS methods relate, or how stable they remain across datasets and parameter choices. Motivated by these gaps, we conduct an empirical study of representative ANNS methods on 20 real-world datasets that reveals substantial behavioral differences between methods and complementarity between their results. Guided by these observations, we investigate the effectiveness of combining ANNS results from different methods, and systematically compare the performance of ANNS index pairings against standalone methods. We demonstrate that index pairings attain accuracy comparable to, and often exceeding, that of tuned standalone indices under identical search and construction latency budgets, limiting the need for per-dataset parameter tuning. Furthermore, we demonstrate that shared vector storage substantially reduces storage overhead and improves query efficiency, with limited impact on construction time.
