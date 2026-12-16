# Studying and Benchmarking Automated Test Generation for SQL

- arXiv ID: `2612.23632v1`
- Authors: Xiaohui Wang, Tianqin Meng, Chloe Wei, Lizhi Liao, Weiyi Shang, Andrei Toma, Catalin Sporea, Sarah Sajedi
- Published: 2026-12-15
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.23632v1) | [pdf](https://arxiv.org/pdf/2612.23632v1)

## Abstract

SQL routines implement data retrieval, business logic, and persistent state changes, but unit testing them is labor-intensive because tests must recreate schema context, database state, dependencies, side effects, and execution assumptions. While LLMs show promise for automated test generation, most evidence focuses on conventional programming languages like Java. SQL routines pose a distinct challenge because routines are query-oriented and tightly coupled to database state.
  This paper first presents an empirical study of LLM-based SQL test generation on four open-source SQL projects and an industrial project from Company A. On open-source subjects, one-shot generation succeeds on 1,236 of 2,470 test cases (50.0%), while an agent-based generation improves success to 1,762 of 2,450 cases (71.9%). Company A remains substantially harder: one-shot generation succeeds on 103 of 427 test cases (24.1%), and the agent-based generation succeeds on 222 of 430 cases (51.6%). To explore the challenges of testing industrial SQL routines, we analyze unsuccessful routines from Company A and derive six challenge families: Hidden Dependencies, Stateful Data and Side Effects, Runtime-Constructed Context, Transaction and Test-Isolation Interaction, Environment-Coupled Logic, and Non-Trivial Behavioral Oracle. These challenges indicate that industrial SQL test generation often requires reconstructing required database state, object dependencies, execution conditions, and complex behavioral contracts that are underrepresented in existing open-source projects. Based on these findings, we propose a taxonomy-guided benchmark that augments open-source SQL routines with industrial-style challenge characteristics. The resulting BenchWWI contains 90 validated variants derived from 46 WWI seeds, covers all six challenge families.
