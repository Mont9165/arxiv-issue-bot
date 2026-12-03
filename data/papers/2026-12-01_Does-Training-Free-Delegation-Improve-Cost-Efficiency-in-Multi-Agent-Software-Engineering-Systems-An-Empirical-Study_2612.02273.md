# Does Training-Free Delegation Improve Cost Efficiency in Multi-Agent Software Engineering Systems? An Empirical Study

- arXiv ID: `2612.02273v1`
- Authors: Mootez Saad, Mohammad Masudur Rahman, Tushar Sharma
- Published: 2026-12-01
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.02273v1) | [pdf](https://arxiv.org/pdf/2612.02273v1)

## Abstract

Large language model agents are increasingly used for software engineering (SE) tasks, but relying solely on frontier models incurs high costs. Prior work reduces these costs by delegating subtasks to cheaper models via learned routing policies, which require costly task-specific trajectory data, or fixed roles, which hinder generalizability. Consequently, little is known about training-free, role-free delegation across distinct SE tasks. We conduct a controlled empirical study comparing two settings with the same frontier model, and environment, differing only in whether the model can act as an orchestrator offloading subtasks to cheaper, read-only, ephemeral delegates from a three-model pool. Across two orchestrators on issue resolution (SWE-Bench Pro) and code review (c-CRAB), we show that delegation reduces median execution costs by 13.0%-13.6% and 44.8%-82.6%, respectively, with no statistically significant change in performance. We find that these savings stem primarily from shorter orchestrator trajectories, with less command repetition and closing-step looping. Delegation is also selective: orchestrators favor specific delegates and adapt what they offload across tasks and models. Our findings demonstrate that training-free delegation lowers SE agent costs without rigid workflows, motivating task-aware delegation and trajectory-level evaluation.
