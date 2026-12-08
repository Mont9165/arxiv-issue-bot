# The Case for Synthesizing Dataset-Specific Indexes

- arXiv ID: `2612.11649v1`
- Authors: Geoffrey X. Yu, Ryan Marcus, Tim Kraska
- Published: 2026-12-07
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.11649v1) | [pdf](https://arxiv.org/pdf/2612.11649v1)

## Abstract

A longstanding theme in the design of index data structures is specialization: exploiting properties of the workload, dataset, and operating environment to achieve better performance. However, most existing index structures only specialize within constrained human-defined design spaces (e.g., fitting CDF models in learned indexes, or selecting node sizes in an adaptive radix tree). Recent advances in large language models (LLMs) offer an opportunity to take this specialization to the extreme: can we automatically synthesize an entire index implementation tailored to an individual dataset? We present Syndex: a system that synthesizes and optimizes dataset-specific read-only indexes for lower-bound queries over sorted data. Syndex guarantees the functional correctness of its generated indexes through either a lightweight runtime correctness check with a trusted fallback, or automated formal verification of the synthesized code. Our evaluation on real-world integer and string datasets shows that Syndex indexes achieve geomean lookup speedups of 1.40x and 1.86x, respectively, over human-designed indexes that use comparable amounts of space.
