# FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM

- arXiv ID: `2612.23954v1`
- Authors: Haobin Li, Zhichao Huang, Liang Jiang, Zhenyu Huang, Mouxing Yang, Xi Peng
- Published: 2026-12-15
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.23954v1) | [pdf](https://arxiv.org/pdf/2612.23954v1)

## Abstract

Computational Fluid Dynamics (CFD) simulations are central to numerous industrial applications, yet involve complex workflows that demand substantial domain expertise. To lower this barrier, large language models (LLMs) equipped with general harnesses, e.g., Claude Code and Codex, have emerged as a promising paradigm. However, the lack of CFD-oriented knowledge and the complexity of CFD procedures limit the direct extension of existing general harnesses to CFD scenarios. As a remedy, we study a practical yet less-explored research problem, i.e., adapting general harnesses to CFD scenarios through recursive self-improvement (RSI), which continuously accumulates CFD-oriented knowledge from practical execution and thus facilitates resolution of CFD tasks. To this end, we reveal two core observations in CFD scenarios: i) domain and software knowledge provide complementary guidance for task success; ii) execution trajectories share recurring and error-prone operation sequences. Motivated by this, we propose a novel recursive self-improvement method, dubbed FoamRSI. Specifically, FoamRSI first distills domain and software knowledge from reference cases through hierarchical skill induction. After that, a dual-level recursive evolution mechanism exploits execution experience to simultaneously refine skills and develop reusable tools through iterative reflection and consolidation. Extensive experiments demonstrate that FoamRSI outperforms existing general-purpose and specialized harnesses across different LLMs.
