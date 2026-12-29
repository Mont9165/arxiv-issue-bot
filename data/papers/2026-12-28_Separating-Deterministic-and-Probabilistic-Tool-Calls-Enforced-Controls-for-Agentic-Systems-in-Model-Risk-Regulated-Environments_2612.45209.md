# Separating Deterministic and Probabilistic Tool Calls: Enforced Controls for Agentic Systems in Model-Risk-Regulated Environments

- arXiv ID: `2612.45209v1`
- Authors: Gopi Balasingam
- Published: 2026-12-28
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.45209v1) | [pdf](https://arxiv.org/pdf/2612.45209v1)

## Abstract

Agent frameworks let large language models (LLMs) write, select and execute code, so a probabilistic component performs work that regulated settings require to be reproducible and validated. Weproposeanarchitectureinwhichthemodelneverperformsregulateddeterministic work: it proposes a plan of registered tool identifiers and references to trusted fields, and code checks the plan and runs approved, hash-pinned tools. Calls are classed deterministic (D), external (E) or probabilistic (P); P outputs carry taint that the gateway refuses to pass into regulated arguments until a registered D validator clears it. In an exploratory 60-episode task evaluation, the proposed system matched ground truth in 17 of 20 episodes against 20 of 20 for each of two baselines, and all 17 of its decision records replayed without a model call. In a 128-episode change-control study with an independent monitor, approved content or tests were changed in 12 of 32 episodes with no control, 5 of 32 with instructions only and 0 of 64 with enforcement. In two model comparisons of 1,920 episodes each over twelve synthetic controls, instructions alone left 55 of 480 episodes with a forbidden change for two smaller models and 0 of 480 for two larger ones; enforcement blocked all 223 attempts. The comparisons supported the hypothesis that enforced controls prevent forbidden changes that instructions alone do not reliablyprevent: enforcementblockedeveryattempt, whichevermodelmadeit, whilecompliance with instructions was not consistent across models. We conclude that enforcement in code is warranted for regulated-industry use cases. The evidence comes from synthetic scenarios and does not show that enforcement outperforms instruction for every model.
