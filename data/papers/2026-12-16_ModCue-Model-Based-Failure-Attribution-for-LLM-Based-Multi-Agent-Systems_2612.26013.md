# ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems

- arXiv ID: `2612.26013v1`
- Authors: Ranjun Peng, Xuan Xie, Zhijie Wang
- Published: 2026-12-16
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.26013v1) | [pdf](https://arxiv.org/pdf/2612.26013v1)

## Abstract

In large language model (LLM)-based multi-agent systems, early errors propagate across turns before task failure. Failure attribution identifies the responsible agent (WHO) for the earliest decisive error and its fault step (WHEN). However, existing methods require repeated LLM queries, ground-truth task answers, task re-execution, LLM fine-tuning, or internal access without modeling observable step transitions. In this work, we propose ModCue, a model-based method that extracts $\langle \textit{Agent}, \textit{Action}, \textit{State} \rangle$ triples in one LLM call per trace. From annotated failure traces, ModCue learns term suspiciousness scores for field and Action-State interaction terms, groups steps into abstract states, and estimates a discrete-time Markov chain (DTMC). For a new trace, it sums normalized content scores by agent for WHO and weights that agent's scores with DTMC transition surprisal to locate WHEN without further LLM queries. On Who&When across three LLM backbones, ModCue outperformed CHIEF, FALAT, and FAMAS in overall WHO and exact WHEN accuracy, reaching 68.37% WHO and 37.77% exact WHEN with DeepSeek-V4-Flash. It also reduced token consumption by 84.3%-85.2% over CHIEF and 48.8%-53.2% over FALAT, whereas FAMAS used 241-289 times as many tokens.
