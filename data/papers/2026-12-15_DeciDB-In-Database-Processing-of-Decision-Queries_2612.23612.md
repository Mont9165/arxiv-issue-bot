# DeciDB: In-Database Processing of Decision Queries

- arXiv ID: `2612.23612v1`
- Authors: Anh L. Mai, Filip Milisov, Hatim Rehmanjee, Azza Abouzied, Peter J. Haas, Alexandra Meliou
- Published: 2026-12-15
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.23612v1) | [pdf](https://arxiv.org/pdf/2612.23612v1)

## Abstract

We present DeciDB, a database system with built-in constrained optimization capability, and its SQL extension, DeciQL. The DeciQL language allows specification of a wide variety of optimization problems arising both in decision support settings, such as emergency response, and in common data management tasks such as data cleaning. In DeciDB, decision variables are treated as first-class relational values, which lets queries express multiple independently-typed decisions together with constraints and objectives over data-defined groups and sequences. Queries compose constrained optimization with relational operators and feed solved results into subsequent SQL processing. This language design generalizes our prior work on package queries and yields optimization queries that are significantly more concise than other language attempts. DeciDB's query engine, implemented over DuckDB, optimizes relational computation and mathematical program (MP) processing together. For supported problem classes, relational rewrites compute optimal assignments using relational operations alone, avoiding MP construction and solving. Otherwise, the engine automatically generates the underlying MP, sends it to a backend solver, and maps the solution back to an output relation. An adapter-based architecture lets DeciDB target multiple backend solvers and ensures that the generated MP leverages the chosen solver's capabilities. Finally, DeciDB provides novel support for explaining optimization-query outcomes and suggesting repairs if needed. Thus, our initial DeciDB prototype is an important step towards democratizing prescriptive analytics and providing a uniform framework for a wide range of data management tasks.
