# gTrex: Making LLM Extractions Auditable. Compliance-Grade Provenance with Five Levels of Grounding and Guarded Repair

- arXiv ID: `2612.09958v1`
- Authors: A. Orhun Gun, Pierre Jinghong Liang
- Published: 2026-12-06
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.DL`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.09958v1) | [pdf](https://arxiv.org/pdf/2612.09958v1)

## Abstract

Grounded extraction with large language models (LLMs) requires tracing each value to its source. Although grounding is often treated as a binary property, we define five distinct levels from G0 (evidence retention) to G4 (claim support). Models often quote evidence with small deviations, and each one costs another model pass or a missed data point. gTrex (Grounded Text Reconciliation for Extraction, release 1.4.9) verifies quotations on one CPU core in under a fifth of a millisecond each, and repairs near misses. It deterministically verifies G1 (containment) and G2 (location) under declared normalization policies and checks exports for missing evidence (part of G0), while leaving G3 (field support) and G4 for downstream review. We audited four SEC-filing pipelines and a ten-model study across legal, financial, patent, and news text. Depending on the policy, 37% to 81% of one pipeline's 186,539 quotations matched re-parsed filing sections. LangExtract's default highlighter located every planted meaning-changing edit; gTrex and normalized substring search rejected them all. Guarded repair substituted verified source spans for most nonmatching study quotations, keeping the model's wording. Two domain experts labeled 100 random real repairs. After resolving disagreements, 93% were not judged meaning-changing, and in 5 of the other 7, the repair restored text the model had dropped.
