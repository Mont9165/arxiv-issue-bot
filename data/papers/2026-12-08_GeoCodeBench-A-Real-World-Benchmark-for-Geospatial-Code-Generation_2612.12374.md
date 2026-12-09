# GeoCodeBench: A Real-World Benchmark for Geospatial Code Generation

- arXiv ID: `2612.12374v1`
- Authors: Hao Zhou, Quanjun Zhang, Jingzhou Chen, Weifeng Sun, Liang Xiao
- Published: 2026-12-08
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.12374v1) | [pdf](https://arxiv.org/pdf/2612.12374v1)

## Abstract

Large language models (LLMs) have made substantial progress in general code generation, yet their code-generation capabilities in scientific domains, particularly on real-world geospatial tasks, remain insufficiently evaluated. To address this gap, we introduce GeoCodeBench, a real-world benchmark for geospatial code generation. It comprises 178 end-to-end tasks reconstructed from real open-source projects and covers four core categories of geospatial applications. Each task provides a natural-language specification, real geospatial input data, and a reproducible Docker environment, together with a dedicated evaluator for validating the results. Models must generate code that completes the full processing workflow and produces the required geospatial data products. We evaluate 11 state-of-the-art LLMs and two agent frameworks. Even the best-performing model-agent configuration achieves a correctness pass rate below 58%, revealing clear limitations of current code-generation systems on real-world geospatial tasks. GeoCodeBench provides a reproducible testbed for identifying these capability boundaries, and we hope it will advance the development of LLMs and agents for scientific code generation, particularly in the geospatial domain.
