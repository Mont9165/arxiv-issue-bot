# Enhancing Structural Fitness Evaluation Fidelity in LLM-driven Automated Heuristic Design via Affordable Parameter Optimization

- arXiv ID: `2612.11134v1`
- Authors: Qinglong Hu, Xialiang Tong, Mingxuan Yuan, Qingfu Zhang
- Published: 2026-12-07
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.11134v1) | [pdf](https://arxiv.org/pdf/2612.11134v1)

## Abstract

Existing Large Language Model-driven Heuristic Design (LHD) frameworks typically evaluate generated heuristics using the default parameters embedded within the generated code. We identify a key flaw in this evaluation practice: unoptimized parameters distort the structural fitness evaluation of candidate heuristics, triggering rank inversions that misdirect the search process. While integrating in-the-loop parameter optimization (PO) effectively mitigates this evaluation distortion, it creates prohibitive computational overhead due to the extensive evaluations required. To address this efficiency-effectiveness dilemma, we propose \textbf{O}nline \textbf{I}nstance \textbf{S}pace \textbf{A}nalysis (OISA), a framework-agnostic and feature-free plugin that makes in-the-loop PO computationally affordable. By analyzing the evaluation data accumulated during the LHD process, OISA continuously characterizes the instance space and dynamically distills the full set of instances into a representative coreset, thereby reducing evaluation costs while preserving structural evaluation fidelity. Experiments across three representative LHD methods spanning three tasks show that OISA consistently maintains final heuristic performance while reducing evaluation costs by up to 45.6\%, enabling high-fidelity heuristic design at lower computational cost.
