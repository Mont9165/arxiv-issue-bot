# PathConFuzz: Constraint-Guided Fuzzing via Path Analysis for Web Applications

- arXiv ID: `2612.05131v1`
- Authors: Xiarun Chen, Jiaxing Xu, Chenhui Cui, Chunrong Fang, Wenjun Wu, Weiping Wen, Tao Li, Rubing Huang, Tsong Yueh Chen
- Published: 2026-12-03
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.CR`
- Links: [abs](http://arxiv.org/abs/2612.05131v1) | [pdf](https://arxiv.org/pdf/2612.05131v1)

## Abstract

Automated vulnerability detection is essential for web application security. Although fuzzing is widely adopted, complex structural and semantic constraints cause existing fuzzers to generate invalid inputs that fail to reach sensitive operations. Static analysis identifies candidate paths to sensitive operations, yet reports only potential reachability rather than concrete triggering inputs or confirmed exploitability. While large language models (LLMs) can extract implicit constraints, applying them directly to web fuzzing struggles with complex execution paths and reasoning errors. We propose PathConFuzz, a constraint-guided fuzzing framework integrating static analysis with LLM semantic reasoning. A query model produces CodeQL queries to locate candidate paths, and a constraint model recovers structured path constraints that LLM mapping translates into reusable fuzzing configurations. Findings require dynamic execution confirmation. We build a Java dataset of 1802 annotated paths and evaluate PathConFuzz on open-source projects. The default model qwen-7b(FL) achieves 87.59% F1, and PathConFuzz confirms 60.4 of 72 main and 20 of 21 extended benchmark vulnerabilities while discovering 17 unknown vulnerabilities (16 CVEs).
