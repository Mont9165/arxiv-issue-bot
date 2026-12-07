# PredLock: a Static Code Analysis Framework for Detecting Database Deadlocks in CI/CD Pipelines

- arXiv ID: `2612.07643v1`
- Authors: Sadeem Alsudais, Rawan Alkhalawi
- Published: 2026-12-04
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.07643v1) | [pdf](https://arxiv.org/pdf/2612.07643v1)

## Abstract

This paper presents PredLock, a static analysis framework that detects potential database deadlocks in applications built on Object-Relational Mapping (ORM) frameworks. In such applications, deadlocks arise from the interaction between the transaction logic of the application, the SQL that the ORM generates, and the locks that the database acquires, and they are usually detected only at runtime, after a circular wait has formed. Existing approaches either react to deadlocks after deployment or depend on the coverage of unit tests, so untested paths remain unanalyzed. Deciding exactly whether an application can deadlock is undecidable in general, so PredLock is designed to report potential deadlocks rather than miss them. It reasons about the transaction semantics of the application, not only the SQL it issues, directly from source code, ORM mappings, and schema metadata, without runtime traces or workload replay. A five-step static extractor reconstructs transaction boundaries and the SQL behind each data-access call, and a deadlock analyzer builds a Statement-Conflict (SC) graph and checks candidate cycles with an SMT solver. The pipeline is containerized and runs in CI/CD workflows. We evaluated PredLock on three open-source projects and one closed-source industrial monolith. PredLock reported potential deadlocks with 84.4% precision on the open-source projects, and replaying the reports of one project on MariaDB reproduced 86.1% of them as real deadlocks. It completes in 46 to 101 seconds per open-source project, which shows that static deadlock prediction is practical as a CI/CD pre-merge gate. The source code of PredLock is publicly available.
