# SpecDB: Assessing the Faithfulness of Database Writes

- arXiv ID: `2612.21642v1`
- Authors: Yueting Chen, Belina Zhu, Nick Koudas, Divesh Srivastava, Xiaohui Yu
- Published: 2026-12-14
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.21642v1) | [pdf](https://arxiv.org/pdf/2612.21642v1)

## Abstract

Text-to-SQL lets users interact with databases in natural language. Large language models (LLMs) have advanced this capability. Research has largely focused on read queries. Writes can change the given database instance, so translation errors can affect later requests and applications. We study whether generated SQL produces the requested database state on every instance satisfying the schema. We consider inserts, updates, deletes, and ordered programs that combine them. To solve the task, we propose SpecDB, a checker placed between the text-to-SQL model and the DBMS. Given the request and schema, the contract extractor produces a contract that describes which data to change and how to change it. We then parse the candidate SQL into the same contract representation and compare the two contracts symbolically. By reasoning about possible rows, we can identify differences that execution on the given database instance may miss. We further extend this comparison to programs, and use symbolic checking with limited rows for additional cases. Comparisons that remain undecided pass to execution checks or an LLM judge. To evaluate SpecDB, we construct SpecBench for single writes and SpecProgram for ordered programs. With the reference contract, SpecDB detects every candidate labeled unfaithful on both benchmarks. End to end, it reduces misses by 56-100% compared with execution using the same constructed instances.
