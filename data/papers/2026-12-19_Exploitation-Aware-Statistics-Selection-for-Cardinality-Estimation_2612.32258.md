# Exploitation-Aware Statistics Selection for Cardinality Estimation

- arXiv ID: `2612.32258v1`
- Authors: Huiju Wang, Jiacheng Lou, Xiao Yue, Yuanfei Sun
- Published: 2026-12-19
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.32258v1) | [pdf](https://arxiv.org/pdf/2612.32258v1)

## Abstract

A statistics advisor chooses which multivariate statistics to maintain. When statistics overlap, the order in which the estimator uses them can change cardinality estimates even for a fixed selection. We study exploitation-aware statistics selection (ESS) when one unknown priority governs all queries. Global scores a selection by its worst aggregate loss over shared priorities. PESS relaxes the shared constraint to obtain an upper bound by summing per-query maxima. We compare both with advisors that know or control the priority. We model PostgreSQL 16.14 two-column MCV exploitation by maximal matchings. In this model, evaluating shared risk is NP-hard even with two eligible objects per task. Enumerating acyclic conflict orientations preserves exact risk and speeds up greedy selection by up to 15.42 times over permutation enumeration. On four AreCEL datasets at two budgets, tuning selection to a known priority yields lower Test mean absolute log Q-error (MALE) than Global under that priority in seven comparisons. Global has both lower mean and lower maximum observed MALE across orders in those seven. The remaining comparison uses the same set. PESS yields order?invariant estimates in all eight cases. Its bound is tight at each selected set, yet penalizes a risk-reducing addition on every dataset.
