# Reasoning Length, Calculation Errors and Condition Dilution on WindBench

- arXiv ID: `2612.24519v1`
- Authors: Hailong Qu, Xinzhuo Li, Feng Wang, Zhengyang Zhang, Zhaolin Gu, Zhongke Qu
- Published: 2026-12-15
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.24519v1) | [pdf](https://arxiv.org/pdf/2612.24519v1)

## Abstract

Evaluations of large language models (LLMs) in wind energy have focused primarily on domain knowledge and document retrieval, leaving multistep numerical calculation without a unified closed-book benchmark with independently verifiable results. How attention allocated to numerical conditions specified in an engineering problem evolves over a long reasoning trace also remains unclear. Here, WindBench was developed to assess whether LLMs can apply multiple given parameters across multistep wind energy calculations. The benchmark comprises 1,000 items spanning 10 wind energy subdomains, including 875 multistep calculation items supplied with prescribed operating parameters and independently recomputed reference values. Responses are required in specified units and graded against prespecified relative tolerances. Across 7 frontier models and 3 small open-source models, accuracy generally decreased as the number of given numerical conditions increased, and 5 frontier models with extended reasoning traces generated longer outputs on incorrect attempts than on correct ones. When 248 Qwen3-8B reasoning traces were replayed, attention to the numerical values in the prompt declined progressively along the trace: the median ratio of attention per condition token in the final 1,000 tokens to that in the first 1,000 tokens was 8.55%. Across 60 traces analysed for numerical repetition, mean total attention directed to earlier copies of a value written in the trace was 18.4 times that directed to the original value in the prompt. This progressive decline in attention to the original prompt conditions is termed condition dilution, for which an asymptotic inverse-context-length upper bound on softmax attention is derived under bounded attention scores. Together, the theoretical bound and trace-replay measurements provide a testable hypothesis for error propagation in long engineering calculations.
