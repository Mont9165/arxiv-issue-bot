# Zeta: One Log, Many Consumers -- A Database Family Built for AI Agents

- arXiv ID: `2612.45476v1`
- Authors: Gene Zhang
- Published: 2026-12-28
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`, `cs.DC`
- Links: [abs](http://arxiv.org/abs/2612.45476v1) | [pdf](https://arxiv.org/pdf/2612.45476v1)

## Abstract

AI agents are becoming a new kind of database user. They build and operate enterprise applications whose business data is as large as any, and they keep state of their own: they explore and back out, keep append-only records of what they did, run everywhere from a browser tab to a cloud fleet, and know the database interfaces in their training data. Zeta is a family of databases, written from scratch in Rust, built on one decision: transaction state lives in the log and in memory, never in the stored data, and the stores that serve reads, from the row store and its indexes to a columnar store for analytics, a change stream and branches of the whole database, are consumers of that log. This report describes the architecture that follows from the decision and how it serves two goals. For agents, versioned data gives branches that copy no data, a view of the past for as long as it is kept, and undo at the grain of a statement, a savepoint or a branch, behind PostgreSQL and MySQL interfaces, with agent memory (Zengram) and an agent-facing query language (Pipette) in layers above an engine that stays compatible. For scale, a commit on one shard is one append, no reader looks up another transaction's status on another node, nothing is left to clean up after commit, and isolating analytics from transactions becomes a choice of where a log consumer runs. We ground the agent requirements in a survey of production agent systems, compare where transaction state lives in Zeta and in Spanner, CockroachDB, YugabyteDB and TiDB, and say what the TLA+ models of its commit protocol have found. Each part is marked as built, designed or planned: this is a report on work in progress, and performance is left for later ones.
