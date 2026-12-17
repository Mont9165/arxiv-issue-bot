# Agent-written tapeless adjoints: a rule-constrained writer-reviewer procedure for hand-style reverse-mode automatic differentiation in C++ and CUDA

- arXiv ID: `2612.26419v1`
- Authors: Andrew Green, Carolyn Devereux, Raimund Kirner, Uwe Naumann
- Published: 2026-12-16
- Primary category: `cs.MS`
- Categories: `cs.MS`, `astro-ph.IM`, `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.26419v1) | [pdf](https://arxiv.org/pdf/2612.26419v1)

## Abstract

Reverse-mode automatic differentiation is central to optimisation, inverse problems and gradient-based inference. Handwritten adjoints offer control over execution time, memory use and parallel execution but require specialist effort to construct, verify and maintain. We present agent-written tapeless adjoints for automating source-level adjoint construction and maintenance. A header-only C++20/CUDA library shares expression text between forward and reverse assignments. Nine construction rules govern reversal, control flow, intermediate storage and execution semantics. Separate writer and reviewer agents construct and inspect adjoints, with an independent verification harness assessing correctness.
  Across 264 study runs covering GradBench problems, five classical numerical kernels and twelve functions from MAGRATHEA, an open-source planetary-interior modelling code, every target ultimately received a verified adjoint. No full-procedure run produced a false success, and hidden tests identified no incorrect verified adjoints. The adjoints generally outperformed CoDiPack on shallow workloads; the complete MAGRATHEA objective and gradient cost 1.54--1.78 primal solves. Deep compositions incurred recomputation costs but avoided large operation tapes. The reviewer detected a defect missed by numerical tests, and dependency tracking identified all 63 value-changing maintenance mutations. Silent gradient errors in tested Enzyme configurations reinforce the importance of independent verification. The approach enables inspectable, maintainable scientific adjoints, with performance, verification and token-cost trade-offs.
