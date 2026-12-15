# Kustodian: Discovering Cloud Telemetry Semantics for Agentic Querying

- arXiv ID: `2612.20169v1`
- Authors: Lucas Castanheira, Philip A. Bernstein, Jonathan Mace
- Published: 2026-12-12
- Primary category: `cs.DC`
- Categories: `cs.DC`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.20169v1) | [pdf](https://arxiv.org/pdf/2612.20169v1)

## Abstract

Production telemetry is easy to collect but hard to interpret. Tables expose column names and types, but not what the data means, creating a semantic gap between telemetry data and the entity model of the service it observes. LLM-driven agents resort to query-time exploration: they sample values, calculate statistics, and pattern-match the data, and often settle on the first plausible interpretation. When agents misinterpret telemetry semantics they suffer silent failures: queries appear correct and execute without errors but the results are misleading or wrong. To improve agent correctness, we circumvent query-time exploration. Our solution, Kustodian, instead directly informs agents with semantic schemas: reusable descriptions of the service entity model, the physical telemetry, and how to map between the two. Kustodian discovers those semantics a priori with an agent-based discovery pipeline and records them in a knowledge graph. Several challenges arise when using agents in this setting: agents often improvise inefficient and error-prone investigation strategies, and terminate prematurely without full coverage. To address these challenges, Kustodian supplies agents with source code, query logs, documentation, and precomputed analyses of the data; guides them with investigation strategies for known classes of semantics; and tracks their progress to prevent early termination. In our production evaluation across three cloud services, agents using Kustodian answer questions with 82.8% accuracy, compared to 27.5% without it. Simultaneously, Kustodian reduces agents' total database CPU load by 11.3x.
