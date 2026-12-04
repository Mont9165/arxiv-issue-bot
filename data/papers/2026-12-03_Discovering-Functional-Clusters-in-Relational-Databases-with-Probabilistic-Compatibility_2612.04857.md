# Discovering Functional Clusters in Relational Databases with Probabilistic Compatibility

- arXiv ID: `2612.04857v1`
- Authors: Shiyuan Liu, Jianwei Wang, Xuemin Lin, Lu Qin, Wenjie Zhang, Ying Zhang
- Published: 2026-12-03
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.04857v1) | [pdf](https://arxiv.org/pdf/2612.04857v1)

## Abstract

Modern relational databases often comprise hundreds or thousands of interrelated tables, making their overall organization difficult to understand. Functional cluster discovery aims to partition these tables into coherent clusters characterized by shared semantics and strong internal relationships. Existing methods typically cluster tables by similarity and output a single partition, overlooking the functional compatibility among tables within a cluster and among clusters across granularities. This is because tables serving the same function often play different roles and are not necessarily similar. To address these limitations, we propose MODA, a framework for functional cluster discovery with two phases: Probabilistic Table-to-Cluster Formation and Cluster-to-Tree Organization. In the Table-to-Cluster Formation phase, we introduce a probabilistic compatibility model to assess whether tables with different roles serve a common function. Within each candidate cluster, the model infers latent contextual roles and evaluates compatibility by how well these roles jointly explain the tables' semantic and relational patterns. In the Cluster-to-Tree Organization phase, we use the same compatibility model to organize the discovered clusters into a tree supporting multi-granularity views. To form each broader view, we adaptively generate compatible pairwise and multiway candidates and select disjoint ones using a greedy weighted set packing algorithm with a per-round approximation guarantee. Experiments on six relational schemas show that MODA improves macro-averaged ARI and AMI by 45% and 31% over the best baseline.
