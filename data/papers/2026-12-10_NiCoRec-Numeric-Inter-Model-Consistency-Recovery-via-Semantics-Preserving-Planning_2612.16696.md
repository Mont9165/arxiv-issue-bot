# NiCoRec: Numeric Inter-Model Consistency Recovery via Semantics-Preserving Planning

- arXiv ID: `2612.16696v1`
- Authors: Bowen Jiang, Weixing Zhang, Jialong Li, Anne Koziolek
- Published: 2026-12-10
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.16696v1) | [pdf](https://arxiv.org/pdf/2612.16696v1)

## Abstract

Software systems are often described by several models, kept in different tools, that must stay consistent, for example, the total mass in a satellite system's design model must not exceed the bound in its requirements model. A broken constraint needs a repair: a short sequence of model operations that restores it. After each operation, however, the tools run their own consistency rules, which can change the values being repaired. We encode repair under these rules as a task for a standard numeric planner, so that the planner decides the repair. We prove that, if the encoding is faithful and the rules' execution order does not matter, the plans are exactly the valid repairs, the cheapest plan gives the cheapest repair, and a task without a plan has no repair. NiCoRec reads the model files with hand-written adapters or a large language model (LLM), writes the planning task with a deterministic encoder or LLM encoders, and replays every plan. On four modelling frameworks, NiCoRec is correct in all 60 repair tasks with adapters and the deterministic encoder and in 98% with LLM encoders; from raw model files plus the engineer's operations, with three LLMs, it is correct in 87% with LLM encoders and 81% with the deterministic encoder, against at most 28% for LLM-only baselines. The deterministic encoder needs no LLM but new code for new constructs; the LLM encoders handled 16 further semantic features but are limited by output length. In an exploratory comparison, LLMs used as planners returned longer repairs or ignored rule effects.
