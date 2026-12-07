# Plasmod: An Agent-Native Database for Event-Derived Memory, State, and Evidence

- arXiv ID: `2612.07772v1`
- Authors: Zhenke Duan, Yongsheng Yang, Bo Hu, Fanghen Li, Xiaochuan Ding, Qianlong Xia, Furui Shen, Jianbin Qin, Huiju Wang, Xinyuan Song, Hanwen Ning
- Published: 2026-12-04
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.07772v1) | [pdf](https://arxiv.org/pdf/2612.07772v1)

## Abstract

Long-running AI agents continuously generate observations, tool results, state updates, artifacts, memories, and inter-agent messages. Reusing these records requires semantic retrieval together with object identity, causal provenance, temporal validity, and access scope. Existing systems often distribute these responsibilities across relational databases, vector databases, and hybrid storage systems, leaving applications to coordinate state evolution, cross-object relationships, and evidence reconstruction.
  We present Plasmod, an agent-native database that manages evolving execution contexts as persistent database state. Plasmod records runtime activities as causally linked events and materializes them into typed canonical objects, including memories, agent states, and artifacts, with explicit relations and versions. Retrieval indexes are maintained as derived projections of authoritative canonical state. Four coordinated execution chains support ingestion, memory evolution, query and evidence construction, and multi-agent collaboration. Queries hydrate retrieved candidates from canonical objects and return evidence with version, relation, provenance, and policy context. These mechanisms support traceable, governed access while reducing application-level coordination.
  We evaluate Plasmod on retrieval performance, heterogeneous object ingestion, freshness under mixed-write workloads, visibility modes, dynamic state maintenance, and event-log reconstruction. Results show competitive retrieval performance, efficient ingestion, and accurate dynamic state access. Ablations show the contributions of event-log replay, typed materialization, evidence construction, access governance, and tiered storage. Source code is available at https://github.com/CodeSoul-co/Plasmod.
