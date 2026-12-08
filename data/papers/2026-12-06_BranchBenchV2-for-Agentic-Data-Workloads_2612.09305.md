# BranchBenchV2 for Agentic Data Workloads

- arXiv ID: `2612.09305v1`
- Authors: Elaine Ang, Sam Weldon, In Keun Kim, Dhiaa Mejdi, Hamdaan Fysudeen, Haonan Wang, Kostis Kaffes, Eugene Wu
- Published: 2026-12-06
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.09305v1) | [pdf](https://arxiv.org/pdf/2612.09305v1)

## Abstract

Autonomous agents increasingly modify databases while executing tasks. They explore alternative courses of action, make speculative changes, and can introduce errors. These behaviors create workloads centered on managing alternative database states, placing new demands on existing systems and motivating new data management architectures. Conventional benchmarks largely assume a single evolving database state, limiting their ability to assess these workloads or guide the development of systems that support them.
  We present BranchBenchV2, a benchmark for database branching in agentic workloads. A common Git-like API exposes branch and data operations across all evaluated backends. An end-to-end macrobenchmark instantiates six representative scenarios spanning agent training, context management, multi-agent collaboration, software development, incident recovery, and data pipelines. It assesses workflow correctness, wall-clock elapsed time, and resource usage. Controlled microbenchmarks over the same interface measure individual branch and data operation costs. We evaluate seven branchable OLTP and HTAP systems from industry and academia.
  Our evaluation reveals substantial differences in branching semantics and performance. It also shows that fast branch creation alone does not establish suitability for agent workloads: history manipulation, reconciliation, and ordinary data processing all determine end-to-end cost and correctness.
