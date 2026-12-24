# JITHub: An Adaptive, Low-Latency, and Portable Query Compilation Framework

- arXiv ID: `2612.37907v1`
- Authors: Pei Mu, Bita Asoodeh, Antonio Barbalace, Anderson Chaves Carniel, Amir Shaikhha
- Published: 2026-12-22
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.37907v1) | [pdf](https://arxiv.org/pdf/2612.37907v1)

## Abstract

Compiling database queries into compact and efficient machine code yields excellent performance. However, query compilation still suffers from three limitations: (1) machine code is specialized to a static plan with inaccurate cardinality estimation, (2) heavy query compilation overhead often exceeds the query execution time and hinders opportunities for dynamic plan adjustments during runtime, and (3) query compilers are tightly coupled to their host engine, causing significant system complexity in implementing them for different DBMSs. To address these challenges, we propose JITHub, a portable framework that uses runtime statistics to optimize query compilation adaptively while reducing compilation latency. To demonstrate portability, we integrate JITHub with two widely used DBMS engines, DuckDB and PostgreSQL, and evaluate it on the Join Order Benchmark (JOB) and the Decision Support Benchmark (DSB). JITHub speeds up PostgreSQL by 3.05x on JOB and 1.65x on DSB, and DuckDB by 2.0x on JOB and 1.08x on DSB, demonstrating the effectiveness of JITHub in accelerating query execution while amortizing the compilation overhead.
