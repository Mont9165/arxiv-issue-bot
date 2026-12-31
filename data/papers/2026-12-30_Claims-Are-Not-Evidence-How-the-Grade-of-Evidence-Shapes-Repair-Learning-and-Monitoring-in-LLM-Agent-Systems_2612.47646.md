# Claims Are Not Evidence: How the Grade of Evidence Shapes Repair, Learning and Monitoring in LLM Agent Systems

- arXiv ID: `2612.47646v1`
- Authors: Oleg Grynets, Vasyl Lyashkevych, Danylo Kovalchuk, Dmytro Babarytskyi, Dmytro Koziuberda, Viktoriia Tsymbal, Fuad Huseynov, Ivan Fedorchuk, Iryna Tsudzenko, Roman Mysiuk
- Published: 2026-12-30
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.LO`
- Links: [abs](http://arxiv.org/abs/2612.47646v1) | [pdf](https://arxiv.org/pdf/2612.47646v1)

## Abstract

A migration agent may report success when PostgreSQL executes the converted code. However, Oracle might yield a different result for the same input data. This article examines how six studies on Oracle-to-PostgreSQL migration used existing evidence to refine code, select experience-derived rules, and evaluate prompt revisions. Three large language models (LLMs), acting as judges, agreed with execution results in 28 to 35 of 45 cases each. In a separate experiment, PostgreSQL execution feedback enabled the agent to complete 84 of 87 transformations, compared with 71 successful outcomes on the first attempt. An agent that additionally analyzed its own errors and stored the resulting diagnoses in episodic memory completed 85 transformations while consuming approximately 23 percent more tokens than with feedback alone. Seven of the 28 retained rules originated in tests run only on PostgreSQL. Checks against Oracle led to the removal of six rules and the revision of a seventh. Following a prompt update, the median number of accepted transformations matching the original Oracle output increased from 17 to 46 out of 80 development units. For the 36 held-out units, the median increased only from 10 to 11. A decline in reliability may remain undetected when the distribution of success reports remains unchanged. Independent verification of accepted results can reveal such errors before the agent reuses them in subsequent tasks.
