# Rethinking Decomposition: A Controlled Pilot Study of Agentic Text-to-SQL

- arXiv ID: `2611.38183v1`
- Authors: Duoduo Liao, Sehaj Gill, Shubham Sandeep Nirgude, Callie C. Liao
- Published: 2026-11-27
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.DB`, `cs.IR`
- Links: [abs](http://arxiv.org/abs/2611.38183v1) | [pdf](https://arxiv.org/pdf/2611.38183v1)

## Abstract

Agentic Text-to-SQL systems often decompose complex questions into intermediate sub-questions before SQL generation. However, the independent contribution of decomposition remains unclear, as existing approaches typically combine it with other architectural components. To address this gap, we propose a controlled experimental framework to isolate the effects of decomposition and conduct a controlled pilot study. The evaluation compares 100 human-crafted natural-language question-gold SQL pairs from a real-world database and 62 additional questions from selected BIRD benchmark databases. Specifically, we compare direct generation with Large Language Model (LLM)-based manager-orchestrated decomposition under selective and forced routing, while keeping databases, schema, prompts, verification mechanisms, and evaluation protocol fixed across multiple model families. The results show no statistically significant performance improvement from manager-orchestrated decomposition under the evaluated conditions. Direct generation achieves the highest execution accuracy (90% strict, 91% normalized, 92% LLM-judge-gated) while requiring substantially fewer inference calls. Although selective decomposition occasionally solves questions that direct generation fails, these improvements are offset by errors in other cases. Moreover, decomposition more than doubles end-to-end latency without improving accuracy. Human evaluation indicates that decomposition process generally produces valid intermediate sub-questions, suggesting that downstream SQL generation and composition remain key sources of error. These findings suggest that the decomposition should be applied selectively rather than assumed to provide consistent benefits, highlighting the need for more effective routing policies and SQL composition strategies to enhance the reliability and efficiency of agentic Text-to-SQL systems.
