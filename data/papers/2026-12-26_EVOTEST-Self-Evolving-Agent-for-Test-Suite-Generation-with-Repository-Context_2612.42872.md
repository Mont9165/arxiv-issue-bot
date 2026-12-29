# EVOTEST: Self-Evolving Agent for Test Suite Generation with Repository Context

- arXiv ID: `2612.42872v1`
- Authors: Shuai Liu, Chang Sun, Xiaoyu Zhang, Ruite Fei, Chenwei Tian, Tianlin Li, Weisong Sun, Chao Shen
- Published: 2026-12-26
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.42872v1) | [pdf](https://arxiv.org/pdf/2612.42872v1)

## Abstract

Large Language Models (LLMs) have demonstrated significant potential in autonomous software engineering, yet test suite generation with repository context remains challenging due to structural blindness, coarse-grained feedback, and repeated failures. To address these limitations, we propose EVOTEST, a self-evolving agent that formulates test generation as a continuous closed-loop exploratory process over repository contexts. EVOTEST first constructs lightweight structural abstractions of repository entities and dependencies to provide explicit execution constraints and mitigate hallucinated test generation. It then employs a coverage-guided feedback module that transforms raw runtime coverage into structured exploration reports governed by control-flow constraints, enabling targeted exploration of previously uncovered execution paths. Finally, EVOTEST incorporates an experience memory system that continuously summarizes and reuses repository conventions and debugging knowledge across tasks to prevent repeated failures and improve generation efficiency. We evaluate EVOTEST on two real-world test generation benchmarks against three representative baselines. The results show that EVOTEST outperforms the best comparable baseline on each metric by up to 16.25 percentage points in Any Pass@1 and 12.37 percentage points in Line Coverage. Ablation studies and case analysis further confirm the effectiveness of the three modules designed in EVOTEST.
