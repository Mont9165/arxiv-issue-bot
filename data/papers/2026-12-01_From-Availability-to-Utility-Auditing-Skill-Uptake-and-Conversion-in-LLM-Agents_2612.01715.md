# From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents

- arXiv ID: `2612.01715v1`
- Authors: Penghao Jiang, Jiayi Li, Jiaojiao Jiang, Yulei Sui, Xiao Cheng
- Published: 2026-12-01
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.01715v1) | [pdf](https://arxiv.org/pdf/2612.01715v1)

## Abstract

Reusable skills extend large language model agents with procedural instructions, code, and task-specific knowledge. Yet availability does not ensure utility. In realistic agent harnesses, an agent must discover a skill, interpret it, and translate its guidance into verifier-compliant actions. Many benchmarks directly provide task-matched skills and leave this uptake process unobserved. We present a controlled audit of clean skill availability across 87 tasks and four model families. Using 348 paired no-skill (NS) and with-skill (WS) model--task outcomes aggregated from 2,088 primary runs, together with 1,044 diagnostic runs, we measure performance, trajectory-level engagement, failure mechanisms, and execution cost.
  Making skills available raises the pass rate from 32.2% to 42.0%, with 57 failure-to-pass transitions and 23 regressions, although 77.0% of pairs remain unchanged. Effects vary across models, with gains ranging from 3.4 to 21.8 percentage points and only Claude showing a statistically detectable model-specific improvement. Discovery and conversion both limit utility. Only 44.5% of WS cells inspect the resources, 43.4% read SKILL.md, and 9.2% execute or import provided code. Controls show that neither the hint nor the package helps alone, while an instruction to read the skill adds 18.4 percentage points over the package alone. Among the 39 recoveries after skill reading, documentation-only engagement accounts for 84.6% and shows the strongest observed benefit-to-harm profile. Post-read failures, including 12 regressions, are dominated by semantic errors, incomplete artifacts, and output-contract violations rather than infrastructure failures. Efficiency trade-offs remain model-dependent. Skill availability is therefore not a complete measure of skill utility. Evaluation should trace the path from resource discovery to verifier-accepted execution and report its cost.
