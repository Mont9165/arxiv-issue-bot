# An Evaluation of Consistency-Aware Transactions

- arXiv ID: `2612.10991v1`
- Authors: Zenon Zacouris, Benedikt Jutz, Ralf Reussner, Maribel Acosta
- Published: 2026-12-07
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.10991v1) | [pdf](https://arxiv.org/pdf/2612.10991v1)

## Abstract

Multi-model systems maintain multiple coupled models that semantically overlap. To ensure cross-model consistency, multi-model systems need consistency-preservation rules (CPRs) to automatically update the semantically interdependent elements in overlapping models when one resource changes due to an edit operation. Under concurrency, these system-generated updates compete for the same model element, yet how the structure of the rules affects performance is not yet well understood. We empirically investigate this and model multi-model systems as a directed graph with four parameters: the fraction of resources with CPRs, the average and maximum number of CPRs per resource, and target concentration. To evaluate their impact, we extended M2TS, a consistency-aware multi-model simulator under serializable two-phase locking, and we validated it against PostgreSQL. Our results show that the fraction of resources with CPRs is the dominant factor. When it is high, cascading updates cause frequent aborts. Transactions then spend up to 95% of their time in backoff; even when the number of cores is increased, throughput remains more than three times below the CPR-free baseline. The average number of CPRs per resource has a smaller effect, and the maximum number has none. Concentrating CPR targets has little effect on throughput when the average number of triggered CPRs is low, but improves it when the average is high. Furthermore, the fraction of resources with a CPR and the average number of triggered CPRs amplify each other's effects. We repeat the experiments across various concurrency control and waiting protocols and find no significant changes in throughput. To conclude, M2TS and our current results can guide the design of CPRs and model boundaries in multi-model systems that must scale under concurrency.
