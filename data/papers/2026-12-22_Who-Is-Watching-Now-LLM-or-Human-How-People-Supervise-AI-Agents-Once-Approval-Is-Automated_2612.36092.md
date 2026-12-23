# Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated

- arXiv ID: `2612.36092v1`
- Authors: Zihan Chen, Di Zhu, Lei Nico Zheng
- Published: 2026-12-22
- Primary category: `cs.HC`
- Categories: `cs.HC`, `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.36092v1) | [pdf](https://arxiv.org/pdf/2612.36092v1)

## Abstract

AI coding agents ask people to approve their actions through permission requests, also called approval prompts, and people approve almost all of them. One vendor calls the result approval fatigue. It now lets a classifier built on a large language model (LLM) decide in the person's place. A permission request asks whether an action may run. We ask what else developers did with it, and what changes when the decision is automated. We analyze 88,787 tasks and 1,142,417 tool calls from real sessions of Claude Code, covering the months in which its auto mode arrived. Refusals were rare, about 3.5% of inferred requests to edit a file. In 29% of refusals in the default mode the developer typed text. Of the 437 typed texts, 64% tell the agent to change its approach, scope or sequence, and 5% mention a danger. Read against the session, 88% of these redirecting texts state a requirement the developer had not given before, and 69% choose among options that would have worked. The agent's next relevant action followed the text in 86% of cases. Developers also typed guidance while approving. Where the system did not ask, the same developers almost never refused. The classifier blocks ordinary commands 5.7 times less often than people declined them, and a block carries no new instruction from the developer. Among 47 developers who moved from ask-first modes to auto mode, the share of tasks with a refusal fell by 2.3 percentage points from 4.0%. Interruptions and feedback on plans show no clear increase, and where the requirements go remains open. In mixed-initiative terms, a permission request is also an occasion to specify the work. Evaluations of automated approval and of human oversight of AI agents should measure the opportunities people keep to guide work before it happens.
