# CoRE: An Agentic Framework for Relational Schema Evolution

- arXiv ID: `2612.23517v1`
- Authors: Runze Li, Hanchen Wang, Ying Zhang, Wenjie Zhang
- Published: 2026-12-15
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.23517v1) | [pdf](https://arxiv.org/pdf/2612.23517v1)

## Abstract

When a new table arrives at a relational database (RDB), the system must determine whether to insert its rows into an existing relation, extend that relation with new attributes, or create a new relation. Schema correspondences can suggest related columns, but do not determine the role of the incoming rows or the structural changes needed to accommodate them. We formulate this task as incoming-table-driven RDB evolution and present CoRE, a hybrid agentic framework combining semantic profiling and relational candidate selection with joint database-level evolution reasoning. CoRE compiles the inferred transformation into an explicit proposal and assesses a before-and-after preview through deterministic structural checks and large language model (LLM)-based semantic plausibility assessment. Across 1,100 controlled cases spanning four database benchmarks, CoRE achieves the highest decision macro-F1, target-table accuracy, and proposal F1 among the evaluated methods, exceeding a single-shot LLM baseline by up to 27.9 percentage points in decision macro-F1. The source code and accompanying artifacts are available at https://github.com/RazeenLI/CoRE.git.
