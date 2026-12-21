# PG-SB: Benchmarking Schema Discovery for Property Graphs

- arXiv ID: `2612.31027v1`
- Authors: Sophia Sideri, Georgia Troullinou, Elisjana Ymeralli, Vasilis Efthymiou, Themis Palpanas, Dimitris Plexousakis, Haridimos Kondylakis
- Published: 2026-12-18
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.31027v1) | [pdf](https://arxiv.org/pdf/2612.31027v1)

## Abstract

Property Graphs (PGs) enable flexible and evolving data modeling, but the absence of explicit schemas hinders data management. Despite recent advances, the field lacks a shared evaluation target and a standardized benchmark for reproducible evaluation. Primarily targeting GQL graph types with key-label-set typing, we introduce PG-SB, a benchmark-oriented specification of the discovery task: a fixed target language, input-relative validity conditions, and an explicit convention that selects one reference among the many valid schemas of a graph. PG-SB unifies ten heterogeneous real and synthetic datasets with systematically constructed reference schemas, a configurable perturbation framework, and a multi-metric evaluation suite, enabling controlled stress-testing across nine structural and semantic choke points. Our study reveals that no method is universally best: label-driven approaches excel on clean, fully labeled graphs but degrade sharply under missing labels and synonymy, whereas structure-aware methods remain more robust yet underperform on edge-type inference. Moreover, high F1 scores can coexist with inaccurate schemas, underlining the need for schema-level metrics. By relating failures to the conditions that cause them, PG-SB helps explain why methods fail and establishes a reproducible foundation for systematic progress in PG schema discovery.
