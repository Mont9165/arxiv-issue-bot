# WAFFLE: Expressive Loop Control for Distributed Visual Dataflows

- arXiv ID: `2612.19375v1`
- Authors: Xinyuan Lin, Xiaozhen Liu, Chen Li
- Published: 2026-12-11
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.DC`
- Links: [abs](http://arxiv.org/abs/2612.19375v1) | [pdf](https://arxiv.org/pdf/2612.19375v1)

## Abstract

Workflows represented as directed acyclic graphs (DAGs) give analysts and AI agents a structured view of a data analysis. Analysts can build and inspect workflows through a graphical interface, while agents can use a large language model to reason about individual steps and their dependencies. Yet the rules for repeating part of a workflow can be difficult to express on the graph. For example, an analyst running k-means may want to try several cluster counts and stop when a quality score reaches a target. Many visual workflow systems provide specialized operators for different loop patterns and focus on single-machine execution. We present WAFFLE, a novel framework for expressive loop control in distributed visual workflows. An author marks the part of the workflow to repeat and uses four programmable primitives to specify how the loop starts, what input each iteration receives, how the loop state changes, and when to continue. To execute such loops across machines, WAFFLE delivers loop variables to the workers that need them and coordinates when each iteration can begin. We implemented WAFFLE in Apache Texera and evaluated it through experiments and a user study. Our results show that WAFFLE expresses a wider range of loop behaviors than the specialized operators in existing systems and supports loops in both materialized and pipelined execution.
