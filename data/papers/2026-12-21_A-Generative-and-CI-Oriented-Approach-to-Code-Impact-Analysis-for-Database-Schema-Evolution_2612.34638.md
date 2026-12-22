# A Generative and CI-Oriented Approach to Code Impact Analysis for Database Schema Evolution

- arXiv ID: `2612.34638v1`
- Authors: Jesus García-Molina, María José Ortín Ibañez, José Ramón Hoyos Barcelo, Antonio Perez Serrano
- Published: 2026-12-21
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.34638v1) | [pdf](https://arxiv.org/pdf/2612.34638v1)

## Abstract

Database schema evolution may require corresponding changes to application code. Identifying the affected code constructs remains challenging, particularly when different database paradigms and persistence technologies are involved. This paper presents OrionFlow, a generative and continuous-integration-oriented approach to analysing the impact of database schema changes on application code. Building on Orion, a language for specifying platform-independent schema change operations (SCOs), OrionFlow introduces a systematic method for deriving schema-aware code-impact rules. These rules relate SCOs to potentially affected source-code constructs and the developer actions that may be required. A modular generator translates these operations into persistence-specific CodeQL queries, which are automatically executed within a GitHub Actions workflow to report potential impacts before schema changes are accepted. The approach is instantiated for Java/Spring applications using JPA for relational databases and Spring Data MongoDB for document databases.
  We evaluate OrionFlow on four applications across both persistence technologies. The primary final evaluation comprises 15 schema-change cases, with the implementation frozen and the corresponding cases, source-code scopes, and ground truth established before executing the detector. OrionFlow achieves a precision of 0.912, a recall of 0.872, and an F1 score of 0.892 at the level of affected source-code constructs. Overall, the results support the effectiveness of OrionFlow in identifying code impacts across the evaluated persistence technologies and its feasibility for integration into continuous integration workflows, while highlighting limitations involving indirect dependencies and string-encoded schema references.
