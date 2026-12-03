# Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?

- arXiv ID: `2612.04093v1`
- Authors: Lang Gao, Shangxuan Chen, Jinghui Zhang, Chenxi Wang, Xiuying Chen
- Published: 2026-12-02
- Primary category: `cs.LG`
- Categories: `cs.LG`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.04093v1) | [pdf](https://arxiv.org/pdf/2612.04093v1)

## Abstract

Domain-specific models often make repeated prediction errors on certain inputs -- mistakes that are hard to fix when data and technical support are limited. Can large language models (LLMs) repair these models by editing their weights directly? To test this, we introduce Bench-DoReMi, a benchmark of 65 faulty models across seven domains and three modalities. By varying tool access and information disclosure, we check whether LLM edits can fix targeted errors without hurting performance on other inputs. Across seven leading open and closed LLMs, only the strongest closed models succeed in most trials, especially when they can use code to analyze weights and run the target model. When the fault is known and the model can be run, LLMs succeed in 62% of trials. However, when given only the weights, they often miss errors that lack obvious outliers, and success drops sharply to 4%. Overall, while LLMs can repair some models with enough context and tools, reliable repair under tight resource limits remains a major challenge. Code and data: https://github.com/HeartyHaven/Bench-DoReMi
