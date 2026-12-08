# Practice Makes Perfect: Evolving Requirements Interviewer Agents via Skill Accumulation

- arXiv ID: `2612.11035v1`
- Authors: Dongming Jin, Zhi Jin, Yaotian Yang, Linyu Li, Zheng Fang, Yuanpeng He, Jia Li, Xiaohong Chen
- Published: 2026-12-07
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.11035v1) | [pdf](https://arxiv.org/pdf/2612.11035v1)

## Abstract

Requirements elicitation interview is a crucial yet time-consuming process. Recent studies have explored using large language models (LLMs) to build requirements interviewer agents. However, they rely solely on manually designed prompts to drive free-form conversations, which struggle to systematically explore stakeholders' implicit requirements, resulting in low interview effectiveness. This limitation may stem from the difficulty of manually encoding a comprehensive set of skills into prompts. We noticed that human analysts can accumulate interview skills through continuous practice across projects and improve their interview effectiveness. Inspired by this observation, this paper proposes InterviewEvo, an experience-driven framework that enables requirements interviewer agents to automatically accumulate interview skills from dialogue experiences. Specifically, InterviewEvo first constructs requirements elicitation practice scenarios and provides a simulated environment where interviewer agents interact with simulated stakeholders. InterviewEvo then collects the current dialogue trajectory and constructs the ideal trajectory. InterviewEvo summarizes skills to build a skill bank by comparing these trajectories. Finally, a naive interviewer agent is equipped with the skill bank to generate elicitation questions. To validate InterviewEvo, we conduct complementary experiments on academic benchmarks and real-world elicitation settings. The benchmark evaluation shows that InterviewEvo outperforms existing baselines, and the human evaluation highlights its practical effectiveness. To the best of our knowledge, this work represents the first step toward experience-driven and self-evolving requirements interviewer agents, opening a new pathway for building requirements engineering agents.
