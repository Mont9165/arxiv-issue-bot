# Structure-Aware Uncertainty in LLM Code Generation: From Error Prediction to Agentic Routing

- arXiv ID: `2612.22031v1`
- Authors: Yiping Jia, Shayan Noei, Ying Zou
- Published: 2026-12-14
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.22031v1) | [pdf](https://arxiv.org/pdf/2612.22031v1)

## Abstract

Large language models (LLMs) generate code and power coding agents, yet generated code can be syntactically valid and still hide logical defects when tests are missing or costly to run. Next-token probability distributions offer a natural risk signal during generation, yet existing estimators apply uniform token cutoffs or pool tokens without code structure, so high-uncertainty comments and syntax tokens dilute signals on executable logic. We propose Structure-Aware Uncertainty, a test-free representation that summarizes token Shannon entropy into upper-quantile line metrics across three abstract syntax tree (AST) dimensions: statement type, nesting depth, and reverse depth. Across seven open-weight LLMs and three Python benchmarks (16,735 programs), all six core executable statement types separate failing from passing code in at least 16 of 21 combinations, led by conditionals (2.73 times comments), while comments and imports show no significant difference. Under Leave-One-Benchmark-Out evaluation, per-model Logistic Regression and Random Forest classifiers trained on our 29 features reach 0.7065 mean ROC-AUC and beat Global-only classifiers (+0.0288), Global Max (+0.0736), and Top-5 token entropy (+0.0492 overall and +0.0711 on reasoning LLMs). Via unsupervised percentile alignment on a few unlabeled cases, we transfer these frozen predictors to coding agents without step-level labels. On SWE-bench Verified, routing the riskiest 10%-25% of edits to a cloud LLM flags failing runs with up to 93.8% precision on Ornith 1.5 and 77.8% on Qwen 3.8 (8.9% Gap Recovery with 5.44% of cloud-only calls at 25%). On long-horizon SlopCodeBench tasks, routing recovers 53.19%-56.60% of the Core and 56.46%-65.86% of the Strict Pass Rate gaps with only 11.50%-13.15% of cloud-only calls and 5.74%-6.61% of cloud-only input tokens.
