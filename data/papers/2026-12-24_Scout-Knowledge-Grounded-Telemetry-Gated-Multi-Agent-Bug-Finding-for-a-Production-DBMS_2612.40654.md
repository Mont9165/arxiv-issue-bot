# Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS

- arXiv ID: `2612.40654v1`
- Authors: Jyoti Leeka
- Published: 2026-12-24
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.40654v1) | [pdf](https://arxiv.org/pdf/2612.40654v1)

## Abstract

Large database management systems accumulate faults across query optimization, execution, storage, recovery, and cloud-service boundaries. Synthetic testing provides executable oracles, while production telemetry shows customer exposure, but neither alone connects a suspicious implementation path to a reproducible, prioritized, independently reviewed engineering change. We present Regression Scout, a deployed workflow combining feature-specific telemetry ontologies, code knowledge graphs, incident and retrospective knowledge, parallel bug-hunting agents, independent tester agents, isolated DBMS reproduction, duplicate detection, and a production-evidence gate. The gate permits a defect to be rated High or Critical only when production telemetry shows its symptom or exact trigger, with a narrow exception for code-proven security defects. In an observational deployment on Microsoft SQL Server, 47 runs produced 679 candidate records. Independent testers confirmed 372 defects; 73 candidates were duplicates and 177 remained below the publication threshold. The current evidence policy classified 166 confirmed defects for filing: 127 High and 39 Critical, spanning 68 features in seven engine areas. Of these, 145 had production telemetry evidence and 21 used the security exception. All 97 filed defects executable in an isolated retail SQL Server environment reproduced; 69 depended on cloud services or distributed components and were validated using path-specific tests plus production evidence. Ninety-four percent were latent, pre-existing faults rather than recent regressions. Two case studies show a per-execution vector-search memory leak and a restore-time metadata defect crossing service and storage-engine boundaries.
