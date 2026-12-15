# From NoSQL to KnowSQL: Queryable Schema Inference in NoSQL Databases

- arXiv ID: `2612.20367v1`
- Authors: Calvin Thomas Dani, Shiva Jahangiri, Thomas Hutter, Wail Alkowaileet, Michael J. Carey
- Published: 2026-12-13
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.20367v1) | [pdf](https://arxiv.org/pdf/2612.20367v1)

## Abstract

Semi-structured data (e.g., JSON documents, logs, IoT telemetry, and API outputs) is central to modern analytics, governance, and operational monitoring. Because its structure evolves and varies across sources, NoSQL DBMSs often store it without a dependable schema, complicating exploration, query authoring, validation, and schema-drift detection.
  We present four native SQL schema-inference functions implemented inside the database engine. Unlike external, Spark-style pipelines, our functions avoid data export and separate analytics jobs, enabling low-latency, iterative schema-on-read workflows over large collections. They infer schemas from datasets, query results, and internal system structures by leveraging LSM components, existing metadata, and sampling, making schema information directly queryable in the DBMS. Experiments on real-world datasets show at least two orders of magnitude speedup over Spark-based methods.
