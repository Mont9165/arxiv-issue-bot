# Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild

- arXiv ID: `2612.14408v1`
- Authors: Hantao Lou, Zhe Ye, Hao Wang, Dawn Song
- Published: 2026-12-09
- Primary category: `cs.LG`
- Categories: `cs.LG`, `cs.AI`, `cs.PL`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.14408v1) | [pdf](https://arxiv.org/pdf/2612.14408v1)

## Abstract

Large verified developments are scattered across proof systems with different logics, such as Coq, Isabelle, and Lean. Formal repository translation enables their reuse across systems, but checking translation faithfulness, i.e., whether a translation preserves the meaning of its source, is difficult. Most existing faithfulness metrics check a statement against a reference or an informal description within a single logic, so they do not directly apply to translation. To bridge this gap, we propose counterexample-based faithfulness (CEF), a reference-free metric that reduces faithfulness checking to counterexample finding. A counterexample consists of source and target inputs that semantically represent the same object but lead to incompatible observations. To make counterexample search more reliable and efficient, we build Transformal, an LLM agent supported by four stages of program-analysis tools. The stages extract dependencies and elaborated signatures from the compilers, derive candidate inputs from branch conditions, and replay each candidate in both proof systems. To evaluate Transformal, we construct TF-judge, a benchmark of 297 expert-labeled declaration pairs from 18 real-world Coq and Isabelle repositories translated into Lean. With GPT-5.6 Sol, Transformal reaches 94.92% accuracy and 93.30% balanced accuracy, compared with 80.54% and 78.33% for the same model judging directly. The counterexamples of Transformal also provide precise feedback for translation by showing where a translation diverges. On our translation benchmark TF-translation, using Transformal judge as feedback raises GPT-5.6 Sol's pass rate from 80.25% to 92.48%, four times the gain of compiler feedback. Counterexamples thus make translation faithfulness both measurable and repairable, and Transformal finds them more reliably and efficiently than baselines.
