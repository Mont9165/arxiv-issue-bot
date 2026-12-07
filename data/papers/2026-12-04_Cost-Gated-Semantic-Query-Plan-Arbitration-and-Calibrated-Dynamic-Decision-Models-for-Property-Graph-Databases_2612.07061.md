# Cost-Gated Semantic Query Plan Arbitration and Calibrated Dynamic Decision Models for Property-Graph Databases

- arXiv ID: `2612.07061v1`
- Authors: Madhulatha Mandarapu, Sandeep Kunkunuru
- Published: 2026-12-04
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.07061v1) | [pdf](https://arxiv.org/pdf/2612.07061v1)

## Abstract

Database engines and enterprise knowledge graphs frequently evaluate decisions over dynamic candidate sets---selecting physical query plans under stale statistics, routing multi-dialect tools, or triaging subgraphs when valid options vary per request. Classical fixed-head classifiers require retraining whenever candidate options change, whereas naive multiple-choice language-model prompting suffers position bias, miscalibration, and prohibitive latency on sub-millisecond OLTP paths. We study compact open-weight dynamic decision models (Shoonya-Decision, $312.1\mathrm{M}$ and $1,065.1\mathrm{M}$ parameters) co-designed with samyama-graph across four pre-registered hypotheses (H1--H4) and four negative controls (NC1--NC4). On Samyama-KG-Decision-Bench-120, we falsify letter-token binding ([A]--[F]), which stalls at $40.83\%$ accuracy with $60.00\%$ order-flip rate due to the small-model symbol-binding bottleneck. Batched Choice-Verify Margin Scoring ($\mathrm{logit}(\mathrm{'Yes'})-\mathrm{logit}(\mathrm{'No'})$), probability-distribution distillation (AdvKD), and temperature scaling yield $0.00\%$ flip rate, $67.50\%$ accuracy ($3.33\,μ\mathrm{s}$ hot-swap LoRA), and $66.67\%$ standalone accuracy ($\mathrm{ECE}=0.0823$, $100.0\%$ [ABSTAIN] recall), beating a $13$-class neural baseline by $+22.92$ points on unseen options ($41.67\%$ vs. $18.75\%$). On Samyama-DBPlan-Bench-100 live executions, ungated inference slows $0.077\,\mathrm{ms}$ OLTP reads by $338\times$ (NC3), whereas cost gating ($τ_{\mathrm{gate}}=5.0\,\mathrm{ms}$) achieves $87.0\%$--$89.0\%$ plan accuracy, $0$ wrong-result leaks (NC4), a $9.65\times$ online speedup, and a $97.18\times$ template-pinned speedup ($24.05\,\mathrm{s}\to 0.25\,\mathrm{s}$).
