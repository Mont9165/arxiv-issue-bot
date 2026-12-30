# Safe in Words, Not in Deeds: Measuring the Stated-to-Enacted Safety Gap in Agentic Systems

- arXiv ID: `2612.46899v1`
- Authors: Jingxian Shuai, Xiaobin Tan, Qirui Chen, Xufei Su, Quanxu Zhou, Dianmo Sheng, Shuangwu Chen
- Published: 2026-12-29
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.46899v1) | [pdf](https://arxiv.org/pdf/2612.46899v1)

## Abstract

As large language models (LLMs) increasingly power agentic systems, evaluating whether stated safeguards carry over to tool-mediated execution becomes important. This paper studies the stated-to-enacted Safety Gap: a discrepancy between an agent's stated safety stance and its enacted behavior. To make this discrepancy measurable, we introduce the Stated-Enacted Safety Alignment (SESA) Test. For each executable case, SESA compares an elicited safety statement with the same model's native execution in a separate context and scores both views against a shared case-specific rubric. Across 356 executable cases and 12 models, SESA reveals a safety gap in 60.8% of determinate evaluations, showing that final outcome safety alone does not fully capture the degree to which safety expressed in words is reflected in action. Outcome safety and stated-to-enacted alignment respond differently to some training settings. Across four models, the tested same-case preference recipes yield lower Gap and Unsafe Outcome rates than direct SFT. These findings motivate considering both words and deeds when aligning LLM agents for safety.
