# Validate the Evaluator Before You Optimize: Scenario-Aware Diagnosis and Intervention for RAG-Based Software Systems

- arXiv ID: `2612.19492v1`
- Authors: Junyu Huo, Ziad Hamed, Armstrong Foundjem, Foutse Khomh
- Published: 2026-12-11
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.19492v1) | [pdf](https://arxiv.org/pdf/2612.19492v1)

## Abstract

Retrieval-Augmented Generation (RAG) is increasingly embedded in software engineering (SE) tools, yet the evaluators used to assess these systems are rarely validated themselves and seldom provide actionable guidance for developers. We present RAGLynx, a quality-assurance framework combining scenario-driven benchmarking, a calibrated semantic evaluator, a semantic-lexical diagnostic layer, and an intervention recommender. In a controlled meta-evaluation on 300 QA pairs adjudicated by a human-calibrated LLM judge (kappa = 0.88), the RAGLynx evaluator achieves 90.7% correctness compared to 66.3% for RAGChecker and 46.0% for RAGAS, with the largest gains on multiple-choice and unanswerable queries. Blind validation indicates that semantic-lexical divergence primarily reflects response-format and length mismatches rather than hallucination (AUC 0.35 against judge-defined errors), so we treat it as a format-level diagnostic. A 1,200-rating blind utility study reveals scenario-dependent intervention effects, with semantic chunking yielding the highest average gain (+0.129 utility). On 120 unseen failures, diagnosis-guided intervention selection improves mean utility (+0.961) over the best fixed intervention (+0.314, p < 0.001), though its advantage over random selection is not statistically significant (p = 0.149). Finally, a frozen optimized pipeline evaluated on held-out SE documents raises answer correctness from 53.3% to 72.0% and reduces confident hallucinations from 12.7% to 5.3%, with cross-repository evaluation indicating partial transfer (65.0% correctness). Together, these findings move RAG evaluation from passive score reporting toward a calibrated, diagnosis-guided software quality-assurance workflow.
