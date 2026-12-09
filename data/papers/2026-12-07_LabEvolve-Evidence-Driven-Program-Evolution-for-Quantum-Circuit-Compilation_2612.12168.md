# LabEvolve: Evidence-Driven Program Evolution for Quantum Circuit Compilation

- arXiv ID: `2612.12168v1`
- Authors: Jinghong Hu, Krishna Upadhyay, Umar Farooq, A. B. Siddique
- Published: 2026-12-07
- Primary category: `cs.LG`
- Categories: `cs.LG`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.12168v1) | [pdf](https://arxiv.org/pdf/2612.12168v1)

## Abstract

Many engineering problems, such as quantum circuit compilation, require a program that solves unseen instances within a time limit. Program evolution with large language models (LLMs) can find such programs, but most existing frameworks have three limitations. First, they choose edits based on evaluation results, without measuring why a program falls short. Second, they keep new programs with higher mean scores even when the difference is not statistically significant. Third, they keep the same search strategy when progress stalls. We present LabEvolve, an evidence-driven framework organized like a research laboratory with three roles that base their decisions on diagnostic measurements and statistical tests. An LLM director plans next steps from measurements of the best programs. LLM researchers implement each idea and test it in their own experiments. A rule-based controller replaces a program only with one that passes a paired statistical test. When search stalls, the controller starts a paradigm round restricted to new algorithm types. It then runs a recombination round to combine programs that perform well on different instances. For evaluation, we introduce QCompileBench, a benchmark of 3,168 quantum compilation instances with verifiers, fixed train, validation, and test splits, reference results from classical tools, and an equal-cost protocol. We compare LabEvolve with ShinkaEvolve, GEPA, and AIRA-dojo, on four QCompileBench tasks and two classical tasks at equal cost. LabEvolve achieves the lowest mean test loss on four of the six tasks, with a statistically significant gain on three, and ranks second on the other two. It also obtains the largest reduction in test loss per submitted program on all six tasks. On online bin packing, LabEvolve reduces test loss by 58.7% relative to the start program, nearly twice the 30.1% reduction of the second-best framework, ShinkaEvolve.
