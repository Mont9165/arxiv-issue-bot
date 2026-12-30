# An Agent-Based Pipeline for Generating BDD Test Scenarios

- arXiv ID: `2612.46143v1`
- Authors: Lucas Alois Griesser, Michael Prokop, Zoe Pfister, Stefan Biffl, Michael Vierhauser
- Published: 2026-12-29
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.46143v1) | [pdf](https://arxiv.org/pdf/2612.46143v1)

## Abstract

Testing small Uncrewed Aerial Systems (sUAS) before deployment requires covering a wide range of operational scenarios, diverse hardware, and environmental conditions. Creating such a test suite often requires extensive domain knowledge, and authoring scenarios grounded in real failure modes does not scale when done manually. Large language models (LLMs) offer an opportunity to scale test scenario authoring. However, while single-shot LLM generation scales authoring, it provides no evidence. Parameters and incident references in generated scenarios do not trace to a reliable source. To address this, we present Aeriscalus, a generator-critic architecture in which an automated critic reviews scenario drafts against retrieved rules, specifications, and documented incidents, and a mandatory human gate is intended to decide on domain plausibility and validity. We evaluate the automated part of Aeriscalus on 40 benchmark prompts with the human gate auto-approved, comparing it with single-shot generation, showing that it improves Gherkin syntax and ISO 29119 structural compliance over a naive single-shot prompt (Holm-adjusted p<0.001). An LLM judge rates on average 55% of a scenario's factual claims as agreeing with the retrieved context. In a two-run replication with condensed agent prompts, however, an instruction-optimized single-shot prompt reaches comparable syntax and ISO scores, and the critic yields no detectable improvement. Porting Aeriscalus to Formula Student technical scrutineering preserved its workflow topology and routing, suggesting that the approach can be adapted to other domains with reasonable effort.
