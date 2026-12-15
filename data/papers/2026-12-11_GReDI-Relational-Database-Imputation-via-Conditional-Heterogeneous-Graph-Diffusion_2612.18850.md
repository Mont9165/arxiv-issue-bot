# GReDI: Relational Database Imputation via Conditional Heterogeneous Graph Diffusion

- arXiv ID: `2612.18850v1`
- Authors: Yaqi Yang, Ziqi Xu, Yongli Ren, Xin Zheng
- Published: 2026-12-11
- Primary category: `cs.LG`
- Categories: `cs.LG`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.18850v1) | [pdf](https://arxiv.org/pdf/2612.18850v1)

## Abstract

Relational databases (RDBs) have attracted increasing attention for representing structured tabular data through multiple tables connected by primary-foreign key relations. Despite recent advances in predictive learning, RDB missing value imputation remains largely unexplored. Unlike single-table imputation, RDB imputation faces several unique challenges, including cross-table dependency capture, complex relational topology learning, and the trade-off between distribution alignment and imputation quality. To address these challenges, we propose the first generative and conditional heterogeneous graph learning framework for relational database imputation, namely conditional heterogeneous Graph diffusion based Relational Database Imputation, dubbed GReDI. Specifically, our proposed GReDI contains three core submodules, including (1) dynamic observation-aware diffusion, (2) intra-table attribute dependency modeling, and (3) distribution-imputation representation consistency, enabling effective and accurate imputation of missing values in RDBs. We further introduce a comprehensive evaluation scheme covering four real-world RDB datasets with four missingness ratios, eleven baseline methods, and three evaluation metrics. Across more than 700 experimental cases, GReDI consistently demonstrates its superior performance for RDB imputation.
