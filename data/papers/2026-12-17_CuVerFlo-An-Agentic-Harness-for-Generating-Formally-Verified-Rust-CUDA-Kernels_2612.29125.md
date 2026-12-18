# CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels

- arXiv ID: `2612.29125v1`
- Authors: Mahadi Hasan, Anamul Hoque Emtiaj, Xiayan Ji, Wenxi Wang
- Published: 2026-12-17
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`, `cs.PL`
- Links: [abs](http://arxiv.org/abs/2612.29125v1) | [pdf](https://arxiv.org/pdf/2612.29125v1)

## Abstract

Rust is increasingly used to develop CUDA kernels. Implementing these kernels requires substantial engineering effort, motivating the use of large language model (LLM) coding agents. However, bugs in agent-generated kernels can silently corrupt numerical results, a serious risk in model training. We therefore seek to formally verify that agent-generated Rust CUDA kernels satisfy their specifications. Verus is a natural choice for this task, but verifying these kernels requires models of their single-precision arithmetic and parallel execution. Moreover, agents may bypass proof obligations, and compiled kernels may deviate from the modeled behavior. To address these challenges, we introduce CuVerFlo, an agentic harness that combines kfloat, a library of trusted floating-point axioms, with a trusted GPU execution model. The harness uses Verus feedback to guide the agent as it refines the kernel and its proof, rejects specification changes and unauthorized assumptions, scans compiled Parallel Thread Execution (PTX) code for incompatible instructions, and runs verified kernels on the GPU, comparing their outputs with a verified oracle. We evaluate CuVerFlo with frontier agents on 30 Rust CUDA kernel tasks spanning five operation groups. With a fixed budget of verifier calls per task, the best agent solves all tasks, producing kernels that are formally verified and pass hardened tests designed to catch reward hacking.
