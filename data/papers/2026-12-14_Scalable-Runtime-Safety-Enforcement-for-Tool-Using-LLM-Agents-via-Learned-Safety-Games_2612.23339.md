# Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games

- arXiv ID: `2612.23339v1`
- Authors: Ruiyang Xu, Shimeng Dai, Xinyu Qiu, Chuhong Xu, Bo Su, Ziyao Chen
- Published: 2026-12-14
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.AI`, `cs.LG`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.23339v1) | [pdf](https://arxiv.org/pdf/2612.23339v1)

## Abstract

Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face state-space explosion. We propose a scalable runtime shielding framework that formulates tool-call enforcement as a two-player safety game and learns intervention strategies through self-play and policy/value-guided Monte Carlo tree search. On AgentDojo with a live open-weight LLM agent, our shield reduces in-distribution attack success from 24.2% to 0.0%, with protection comparable to a probabilistic-monitoring baseline and more stable results than model-free reinforcement learning in the tested seeds. In controlled scaling experiments, exact graph analysis exceeds a preset 60-second budget beyond six million reachable states; learned-shield inference remains around 230 us per decision, excluding training and other deployment overhead. We further show that specification-free safety policies generalize to unseen attacks, with domain-dependent trade-offs between protection and benign task utility. These results demonstrate a practical approach to scalable runtime monitoring and enforcement for autonomous, tool-using software systems.
