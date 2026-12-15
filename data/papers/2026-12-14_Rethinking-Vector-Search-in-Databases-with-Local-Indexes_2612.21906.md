# Rethinking Vector Search in Databases with Local Indexes

- arXiv ID: `2612.21906v1`
- Authors: Leonardo Kuffo, Simon van Noort, Peter Boncz
- Published: 2026-12-14
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.21906v1) | [pdf](https://arxiv.org/pdf/2612.21906v1)

## Abstract

We propose to rethink vector indexing in databases by adapting vector storage and lookup to the facilities of a DBMS, rather than bolting a vector library onto it. Concretely, we introduce DuckIR, a deep database integration of PDX vector indexing in DuckDB that creates one local index per DuckDB row group. Doing so defeats many standing vector search problems: it achieves efficient ingestion at any scale, resilience against distribution drift, parallelism of all operations via row groups, and efficient execution of queries that contain both database and vector predicates. We finally argue that the idea of local indexes could also work for other data (e.g., text, geo) and could facilitate indexing in Data Lakes. We open-source DuckIR as a DuckDB community extension at: https://github.com/cwida/DuckIR
