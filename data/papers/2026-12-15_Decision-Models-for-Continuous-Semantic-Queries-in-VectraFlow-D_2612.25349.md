# Decision Models for Continuous Semantic Queries in VectraFlow-D

- arXiv ID: `2612.25349v1`
- Authors: Peter Popescu, Shu Chen, Ugur Cetintemel, Deepti Raghavan
- Published: 2026-12-15
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.25349v1) | [pdf](https://arxiv.org/pdf/2612.25349v1)

## Abstract

Continuous semantic queries repeatedly evaluate natural-language conditions over arriving records. Many of these evaluations require a decision rather than generated text: whether an article matches a question, whether a new record continues a semantic window, or how relevant a record is to a standing query. Building on the decision-model implementations described in Continuous Prompts, we present VectraFlow-D, a software release that includes a library and the VectraFlow Studio interface for composing, executing, and inspecting continuous semantic queries over archived and live data. The execution engine maintains query state, and each operator uses a backend suited to its task. This report focuses on implementation and functionality rather than query optimization or comparative performance.
