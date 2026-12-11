# Four-Boundary Assurance for Authorization Compilation Across Data Platforms

- arXiv ID: `2612.14398v1`
- Authors: Chunhui Shi
- Published: 2026-12-09
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.14398v1) | [pdf](https://arxiv.org/pdf/2612.14398v1)

## Abstract

An authorization policy can change meaning when a compiler translates it for a new data platform or when deployed privileges drift. We present Four-Boundary Assurance for Authorization Compilation (4BAC). For a finite set of requests, it checks intended decisions against Cedar semantics, an executable target model, and a running evaluator. It also compares installed authorization state with the checked deployment plan over time. Our implementation, authz-verify, uses Lean-verified validators for structural policy translation and grant-based enforcement, with an extension for typed row policies. The proof starts at the admitted Cedar abstract syntax tree and trusts the text parser. Apache Ranger agreed with the expected decisions on all 122,880 generated requests. Pinned PostgreSQL and open-source Unity Catalog fixtures agreed on eight and four decisions, respectively. Snowflake and managed Databricks results are development evidence because their evaluators cannot be pinned. The fault study rejected all 157 registered corrupted artifacts, including the 93 later classified as decision-changing. Comparing installed state with the plan also detected an ownership change that left every tested decision unchanged, and reconciliation repaired it. The condition-free table-grant fragment admitted none of 226 CedarBench scenarios, limiting the scope of these results.
