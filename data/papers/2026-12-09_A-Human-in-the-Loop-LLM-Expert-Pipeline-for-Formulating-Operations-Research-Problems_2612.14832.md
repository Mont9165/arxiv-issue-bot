# A Human in the Loop LLM Expert Pipeline for Formulating Operations Research Problems

- arXiv ID: `2612.14832v1`
- Authors: Silvia Alonzo
- Published: 2026-12-09
- Primary category: `math.OC`
- Categories: `math.OC`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.14832v1) | [pdf](https://arxiv.org/pdf/2612.14832v1)

## Abstract

Large Language Models (LLMs) can now automate part of the formulation of Operations Research problems, but a structural limitation remains: a plausible, executable output does not guarantee that the mathematical model represents the original problem. We design and evaluate a hybrid LLM-expert pipeline that treats human time as a quantity to be minimized at a given level of accuracy, rather than as an implicit variable. The framework organizes the process into five stages (text enrichment, modeling and review, code generation with self-repair, independent programmatic validation, and learning through dual memory) and governs the transfer of control to the expert through explicit handoff rules derived from error taxonomies in the literature. Accuracy, human time, efficiency, stage-specific handoff rate and correction cost make the trade-off measurable. The evaluation uses twenty original IP and MILP problems with certified optimum, spanning ten domains and two difficulty levels, and compares the expert alone, three autonomous LLMs from different capability and cost tiers, and the three corresponding hybrid pipelines; a paired ablation isolates the effect of reusing accumulated corrections, and a real planning case addresses transferability. The contribution is an explicit allocation of tasks between model and expert: automation handles the repetitive and verifiable part of formulation, while the expert addresses the points where domain judgment is decisive.
