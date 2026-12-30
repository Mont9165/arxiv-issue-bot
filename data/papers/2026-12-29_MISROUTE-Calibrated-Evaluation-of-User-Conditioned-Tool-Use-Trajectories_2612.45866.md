# MISROUTE: Calibrated Evaluation of User-Conditioned Tool-Use Trajectories

- arXiv ID: `2612.45866v1`
- Authors: Xinyu Qin, Hanjun Luo, Siyi Li, Jiatai Huang, Zhiao Jia, Yiyu Cai, Lu Wang
- Published: 2026-12-29
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.45866v1) | [pdf](https://arxiv.org/pdf/2612.45866v1)

## Abstract

Tool-using agents can achieve equivalent outcomes through different tool-call routes, making process-level evaluation complementary to outcome scoring. Comparing their tool-call routes directly also misleads, because an agent already varies its route when the same context is repeated. We introduce MISROUTE, an evaluation protocol that pairs a two one-sided equivalence test on official reward with route excess, the route distance between two user-language conditions minus the distance between neutral repeats of the same matched context. Route excess is computed over tool names, canonical arguments, and functional stages and checked against permutation nulls, alternative baselines, and 705 analytic specifications. In a prespecified five-condition study on $τ^2$-Bench with 36 tasks, 3 open-weight models, and 2,680 valid episodes, the primary contrast between urgency-marked and matched-neutral wording establishes pooled reward equivalence within a $\pm$5 percentage-point margin. Tool-use routes nevertheless separate beyond neutral drift at all three levels, at 1.36-1.40 times the neutral baseline, even among pairs that end in the same database state. Neutral drift alone accounts for 72-74% of the raw cross-condition distance, so an uncalibrated comparison would mostly measure repetition noise. The shift relocates the most frequent route without a significant change in dispersion, and 91.5% of divergent pairs involving a write separate at or before the first write. The joint gate combines reward equivalence with detected route separation. A separate upper-bound criterion assesses bounded positive route excess. Calibrated route evaluation thus complements outcome scoring when auditing the evaluated tool-use trajectories. Code, task data, and de-identified traces will be made publicly available.
