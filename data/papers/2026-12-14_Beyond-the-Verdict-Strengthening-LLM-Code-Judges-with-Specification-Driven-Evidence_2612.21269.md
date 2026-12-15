# Beyond the Verdict: Strengthening LLM Code Judges with Specification-Driven Evidence

- arXiv ID: `2612.21269v1`
- Authors: Salma Roshdy Aly, Hussein Assaf, Ziad Kobt
- Published: 2026-12-14
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.21269v1) | [pdf](https://arxiv.org/pdf/2612.21269v1)

## Abstract

Reference-free large language model (LLM) judges assess code correctness without execution, test suites, or reference implementations. However, their reliance on interpreting candidate programs makes them susceptible to overlooking subtle functional defects. Inspired by perceptual decision-making and top-down program comprehension, we propose the TopDown method (TDM), a training-free approach that strengthens existing LLM code judges through specification-driven evidence. TDM separates expected program behavior from simulated execution: specification-only agents predict expected outputs for concrete inputs, while code-tracing agents infer the corresponding program outputs without execution. Discrepancies trigger bidirectional feedback, allowing both sides to reassess their outputs without access to the opposing answer. Persistent discrepancies are weighted according to their estimated reliability and incorporated into the judge's original verdict. Preliminary experiments on HumanEvalPack across six programming languages and MBPP+, using two open-weight LLM families, demonstrate improvements in Kendall's $τ$ of 12-19% and 10-23%, respectively, over standalone judging, with statistically significant ranking improvements in 11 of 12 comparisons against standalone judging, self-consistency, and multi-agent judging. Compared with MCTS-Judge, TDM achieves higher pairwise accuracy across all four model-benchmark configurations while consuming approximately one-sixth of its generated tokens. TDM also significantly improves Matthews correlation coefficient for Qwen-7B, with no statistically significant differences for Llama-8B. These findings highlight the potential of feedback-driven evidence refinement for improving execution-free code correctness evaluation. Our replication package is publicly available.
