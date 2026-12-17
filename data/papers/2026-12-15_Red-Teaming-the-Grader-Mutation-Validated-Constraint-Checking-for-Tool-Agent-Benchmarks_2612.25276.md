# Red-Teaming the Grader: Mutation-Validated Constraint Checking for Tool-Agent Benchmarks

- arXiv ID: `2612.25276v1`
- Authors: Junha Jang
- Published: 2026-12-15
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.25276v1) | [pdf](https://arxiv.org/pdf/2612.25276v1)

## Abstract

A benchmark grader is a verifier: every reported success is a claim the grader certified. For tool-using agents scored by deterministic checks on a final state, a checker that examines too little of that state turns some wrong outcomes into reported successes, and those hide among the passes. We report an audit of one such grader on an 800-scenario benchmark for non-linear video editing, conducted during benchmark development after the evaluation runs had been collected. The audit modifies stored reference trajectories in five ways and asks whether the grader still passes them; a modification that still passes is a candidate, which a coding-agent workflow then judged against the instruction. The audit recorded 527 candidate sites; some led to added checks, some to a corrected stored reference trajectory, and some were left unchanged, most because the instruction leaves the value open. Re-executing comparisons on stored final states, without rerunning evaluated agents, shows changes in both directions: replacing only the scorer file turned 482 failures into passes and 412 passes into failures. The next comparison, changing the surrounding code while holding the scorer file and corpus constant, changed 673 verdicts. We suggest three checks for other final-state graders: inspect accepted outcomes as well as failures; record which scorer file and which code around it produced each verdict; and report fail-to-pass and pass-to-fail changes separately. The evidence comes from one domain and agent-generated semantic judgments without human validation.
