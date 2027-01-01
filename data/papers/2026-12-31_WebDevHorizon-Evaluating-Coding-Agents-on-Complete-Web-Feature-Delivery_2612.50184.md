# WebDevHorizon: Evaluating Coding Agents on Complete Web Feature Delivery

- arXiv ID: `2612.50184v1`
- Authors: Lishui Fan, Zhiyuan Zhai, Jingyao Li, Michelle Shu, Bingjin Chen, Zheng-Fan Wu, Zhongxin Liu
- Published: 2026-12-31
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.50184v1) | [pdf](https://arxiv.org/pdf/2612.50184v1)

## Abstract

Driven by rapid advances in large language models, autonomous coding agents are increasingly applied to full-stack Web development. Existing benchmarks, however, typically evaluate either the resolution of isolated repository-level issues or the greenfield development of Web applications from scratch. In practice, developers regularly implement user-facing features within established Web codebases. Delivering such features is inherently a long-horizon, cross-layer endeavor: an agent must understand and modify frontend interfaces, backend logic, and often database schemas, while keeping states synchronized across these layers through iterative test and runtime feedback. Yet, it remains uncertain how reliably autonomous agents can complete such full-stack feature implementation tasks. In this paper, we introduce WebDevHorizon, a benchmark for long-horizon, full-stack Web feature delivery. It comprises 114 tasks obtained from 52 releases across 24 public repositories. Each task corresponds to a product feature shipped by the repository maintainers, with its behavioral requirements reconstructed from the project's development history. To evaluate feature-level behavioral completeness, WebDevHorizon maps these requirements to executable checks of component behavior, API contracts, persistent state, and browser workflows as needed. The environments and test suites are human-verified, and a task is resolved only when all target and regression checks pass. Evaluating nine frontier LLMs with mini-swe-agent highlights the difficulty of long-horizon delivery: across trajectories averaging 61-195 agent steps per task, models resolve 13.16%-54.39% of tasks, led jointly by Opus 5.5 and GPT-6.1-Sol.
