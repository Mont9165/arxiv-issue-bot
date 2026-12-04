# Toward an Adaptive Optimizer for Generative Inference with Large Language Models

- arXiv ID: `2612.05420v1`
- Authors: Ruben Mayer, Nikita Agrawal, Alisa Pogodaeva
- Published: 2026-12-03
- Primary category: `cs.DC`
- Categories: `cs.DC`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.05420v1) | [pdf](https://arxiv.org/pdf/2612.05420v1)

## Abstract

LLM inference systems expose a growing set of optimizations for memory, compute, scheduling, and execution, making it increasingly difficult to hand-tune the systems for evolving generative workloads. We argue for introducing a logical--physical separation for generative execution. Our vision is to represent inference through logical state, operators, and constraints, and to map admissible logical plans to cost-optimized physical realizations. Because inference state and resource conditions evolve during generation, planning must be state-dependent and adaptive, with support for both physical and logical replanning. This abstraction aims to provide a common foundation for composing existing LLM serving optimizations and for building more autonomous and cost-aware inference systems.
