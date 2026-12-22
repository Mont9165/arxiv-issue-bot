# Federated Multi-Relational Data Synthesis with Differential Privacy

- arXiv ID: `2612.35274v1`
- Authors: Gauri Pradhan, Antti Koskela, Tejas Kulkarni
- Published: 2026-12-21
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.LG`
- Links: [abs](http://arxiv.org/abs/2612.35274v1) | [pdf](https://arxiv.org/pdf/2612.35274v1)

## Abstract

Traditional differentially private data synthesis algorithms predominantly assume centralized access to the protected data. This assumption overlooks the practical setting in which data is horizontally partitioned across multiple clients. If clients synthesize their data independently, combining their synthetic datasets may yield a biased estimate of the global data distribution. Existing private data synthesis algorithms for the federated setting focus on single-relation databases. In practice, databases usually contain multiple relations, and analyses of these databases depend on the re-lationships between records across relations. In this paper, we adapt PrivPetal, a state-of-the-art algorithm for differ- entially private relational data synthesis, to the federated setting. We propose two variants, both of which keep source records at the clients. In the trusted-server setting, the server receives exact client summaries and adds noise to their sum. In the honest-but-curious server setting, the server follows the protocol but may use the messages it receives to infer information about individual groups. Each client therefore adds noise before transmission to protect each parent and its dependent records. We evaluate both variants on California census, Instacart, and AirBnB database, using centralized PrivPetal as a baseline for within-relation fidelity and the accuracy of aggregate queries across linked relations. On California census, both variants achieve a median relative query error of at most $2\times$ that of centralized PrivPetal across all privacy budgets.
