# Can Agentic-based Code Generation Convergence serve as a Correctness Signal?

- arXiv ID: `2612.38770v1`
- Authors: Aayush Garg, Jordi Cabot, Renzo Degiovanni
- Published: 2026-12-23
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.38770v1) | [pdf](https://arxiv.org/pdf/2612.38770v1)

## Abstract

LLM-based code generators are stochastic, meaning independent runs on the same input can potentially produce different output. This phenomenon is even more evident in agentic-based code generation, where LLM non-determinism is propagated throughout iterative generations, affecting the agent's autonomous decisions. While running the agent multiple times can help to gain confidence on the LLM's certainty when it converges to the same implementation (self-consistency), it raises the question of whether agreement across runs can serve as a correctness signal. We study this question on SWE-bench Verified (500 real-world GitHub issues) using SWE-agent with nine LLMs spanning three capability tiers (large, mid, and small) with six independent runs per bug, and evaluate patch correctness with augmented test suites. We define convergence as successive runs producing equivalent patches, measured via both semantic (identical test outcomes) and syntactic (identical LLM-generated patches) similarity. Our results show that convergence can serve as a strong indicator for correctness, with its strength as a signal for correctness correlating with LLM capability. For large-tier LLMs, full semantic convergence yields a correctness ratio of up to 76.3%. This convergence-correctness relationship generalizes to mid-tier and small-tier LLMs, though with lower correctness ratios. For cross-model convergence across 10 within-tier LLM pairs, semantic agreement correlates with correctness, reaching a correctness ratio of 83.6%. We further analyze how the convergence-correctness relationship varies across bug difficulty levels (Easy, Medium, Hard, and Very Hard). We find that convergence, as a signal for correctness, is the strongest for Easy and Medium difficulty bugs. These findings indicate that convergence can serve as a practical indicator for correctness that complements test-based verification.
