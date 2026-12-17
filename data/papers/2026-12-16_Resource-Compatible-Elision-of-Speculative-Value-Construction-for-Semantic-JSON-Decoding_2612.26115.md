# Resource-Compatible Elision of Speculative Value Construction for Semantic JSON Decoding

- arXiv ID: `2612.26115v1`
- Authors: Qibai Chen, Haoting Qiu, Mengxiao Qian
- Published: 2026-12-16
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.CL`
- Links: [abs](http://arxiv.org/abs/2612.26115v1) | [pdf](https://arxiv.org/pdf/2612.26115v1)

## Abstract

Large language models (LLMs) are widely used to generate JSON outputs for downstream applications. Constraint engines check candidate tokens during generation to ensure that the JSON output satisfies structural and semantic requirements. These checks can temporarily construct partial values and then undo the changes, even when a candidate cannot complete a value or trigger a semantic event. We propose a method that accelerates candidate-token checks by identifying when temporary value construction and its associated undo work can be safely skipped. The method preserves the engine's constraint decisions and resource-limit behavior. We implement and evaluate our method in two constraint engines, MaskForge and OC-Sidememory. On 24 preselected configuration fields from 12 repositories, the method achieves geometric mean speedups of 2.34-3.76 times in processing fixed, complete JSON output sequences. Comparisons use the fastest warmed traversal baseline, selected per instance from implementations without our optimization. With Qwen2.5-Coder-3B-Instruct, our method speeds up full requests by 1.16$\times$ on CPU compared with native MaskForge. When GPU (Metal) inference runs concurrently with constraint checking, speedups are 1.24$\times$ for single requests and 1.32$\times$ for batches of four requests. All 1,025 paired generations produce identical token sequences and output bytes. Capture and imported-membership tasks extend the measured gains to additional runtime semantic relations.
