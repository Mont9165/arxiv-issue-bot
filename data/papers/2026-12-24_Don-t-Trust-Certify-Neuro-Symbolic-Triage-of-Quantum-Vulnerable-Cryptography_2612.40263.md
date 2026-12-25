# Don't Trust, Certify: Neuro-Symbolic Triage of Quantum-Vulnerable Cryptography

- arXiv ID: `2612.40263v1`
- Authors: Lei Zhang
- Published: 2026-12-24
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.40263v1) | [pdf](https://arxiv.org/pdf/2612.40263v1)

## Abstract

Fault-tolerant quantum computers running Shor's algorithm threaten widely deployed RSA and elliptic-curve cryptography. Migrating affected software to post-quantum cryptography requires identifying which source occurrences need modification and which can be dismissed. We propose SOVA-Q, a neuro-symbolic triage method that separates semantic review from dismissal authority: heuristics and large language model (LLM) roles propose interpretations, while source-based verification authorizes removal. On 602 historical occurrences in Python, Java, and JavaScript, SOVA-Q retains 297 of 298 reference positives. Relative to the single-LLM baseline, recall rises from 88.59% to 99.66% and F1 from 66.17% to 70.55%. Across four LLMs, replaying identical role judgments with source-obligation dismissal improves F1 by 3.96--4.66 percentage points. A separate C++ feasibility pilot comprises 36 component and 16 configuration questions. The symbolic layer requires no additional LLM requests over the multi-agent baseline. These emerging results support source-verified triage and motivate broader checking contracts and reviewed migration changes.
