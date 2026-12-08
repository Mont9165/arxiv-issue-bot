# Towards Reliable Evaluation of AI Systems for Code

- arXiv ID: `2612.09169v1`
- Authors: Ali Asgari
- Published: 2026-12-05
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.09169v1) | [pdf](https://arxiv.org/pdf/2612.09169v1)

## Abstract

AI systems for code, from large language models (LLMs) to autonomous agents, are increasingly used in software development. As these systems take on more software engineering tasks, evaluation becomes essential to assess their reliability and robustness. Without proper evaluation, incorrect code or patches may introduce defects, security vulnerabilities, and unexpected behavior. However, this remains challenging and costly because benchmarks are large, and tasks may require repeated agent runs and test suite execution. Another challenge is that reported success rates may be affected by memorization of public benchmarks, raising concerns about these systems' robustness. This PhD research studies the evaluation of AI systems for code, focusing on robustness testing and reducing evaluation cost as two open problems the industry currently faces. Our results show that test selection can reduce the cost of success-rate estimation and early failure detection under a limited budget, while combining metamorphic testing and negative log-likelihood (NLL) can detect memorization and assess the AI system's robustness. Our next steps extend test selection to SWE generative coding agents and focus on combining it with metamorphic testing.
