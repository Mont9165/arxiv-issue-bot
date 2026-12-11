# Which Rules Govern Which Actions: Specification Modeling of Agent Skills

- arXiv ID: `2612.14628v1`
- Authors: Xiaokun Luan, Xinyi Zheng, Feiran Lei, Guanzhang Yue, Jin Song Dong, Meng Sun, Kailong Wang
- Published: 2026-12-09
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.14628v1) | [pdf](https://arxiv.org/pdf/2612.14628v1)

## Abstract

Agent Skills package instructions, scripts, and configuration that direct an agent's external actions. Checking compliance requires identifying the Skill's declared rules and determining which actions they govern and under what conditions. We present Remit, a specification modeling method that combines static code analysis, large language models (LLMs), and human review to model interactions, declared rules, and rule applicability with source evidence. An action is recorded as ungoverned only when every declared rule in the reviewed model is judged not to apply. We evaluate whether the models support answers to questions derived from the source and whether their statements have source support. Across 20 real Skill packages, two answering LLMs using the reviewed models achieved macro-averaged accuracies of 86.4% and 87.3%, compared with 69.2% and 72.5% when the same LLMs answered directly from source. Automatic and reviewed models also yielded higher answer accuracy than other tools' static outputs on matched packages and questions. In a case study, identified rules and additional source provisions guided manual TLA+ modeling of a script; model checking found paths through the model that violated the selected requirements.
