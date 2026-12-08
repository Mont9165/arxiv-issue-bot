# SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow

- arXiv ID: `2612.09384v1`
- Authors: Hongcheng Gao, Yipeng Wei, Hongda Li, Xinyi Zhou, Jianwei Wen, Yi Li, Shuo Sun, Yu Lei, Weiheng Li, Yajiao Wang
- Published: 2026-12-06
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.AR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.09384v1) | [pdf](https://arxiv.org/pdf/2612.09384v1)

## Abstract

Large language models (LLMs) are adept at generating general-purpose code but struggle in semiconductor engineering, where programs must follow the interfaces and conventions of specific industrial software, and such code is scarce in general training data. We present SiliconCoder, a 27B code LLM for semiconductor engineering that improves domain coding ability through a knowledge-tree-driven data flywheel and two-stage training. The flywheel maps industrial workflow stages to software packages and organizes each package's functions into a knowledge tree. Model performance on held-out tree-anchored tasks identifies evolving knowledge and capability gaps, guiding multiple rounds of targeted data collection and synthesis of automatically verifiable coding tasks with ground-truth answers. We first distill verified teacher responses, then train on the model's own verified responses once distillation gains plateau. When all samples for a task fail verification, its ground-truth answer guides error diagnosis and repair, yielding verified repair trajectories for training. Across 10 coding benchmarks spanning register-transfer-level (RTL) design, VHDL, Python hardware description languages (HDLs), SPICE netlists, and design-rule scripting, SiliconCoder scores higher than its base model on every benchmark, averaging 70.93% versus 52.47% while generating 37.2% fewer output tokens on average. With about 100$\times$ fewer parameters, it performs on par with its 2.8T-parameter distillation teacher Kimi K3 and beats it on five benchmarks, and outperforms Gemini 3.0 Flash and Claude Sonnet 5.0.
