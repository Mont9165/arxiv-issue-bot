# "The Secret Is in the Sauce": Partitioning Agent Skills to Protect Core Logic

- arXiv ID: `2612.07652v1`
- Authors: Qianli Wang, Huayong Wan, Yufei Ning, Junchao Wu, Boyang Ma, Lei Zhang, Biwei Yan, Yue Zhang
- Published: 2026-12-04
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.07652v1) | [pdf](https://arxiv.org/pdf/2612.07652v1)

## Abstract

Agent Skills enable large language model (LLM) agents to reuse domain expertise, but distributing Skills exposes proprietary logic, while hosting entire Skills remotely increases seller-side computational costs. Our key insight is that a Skill's core functionalities directly realize its advertised capabilities and can be separated from auxiliary operations. We present SkillSplit, a framework that automatically partitions existing Agent Skills to protect core functionalities while preserving local execution. SkillSplit identifies core functionalities across natural-language instructions and executable scripts, derives service interfaces, and rewrites Skills to invoke protected operations on demand. Across eight task categories, two agent-model combinations, and four deployment settings, disabling core access eliminates all observed full-task completion gains and reduces aggregate subgoal scores by 39.6%. With core access enabled, SkillSplit retains 98.5% of the complete Skills' aggregate subgoal score while reducing seller-side CPU consumption in all evaluated comparisons.
