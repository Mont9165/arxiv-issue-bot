# Beyond Left-to-Right: An Empirical Study of Diffusion Large Language Models for Code Comprehension

- arXiv ID: `2612.42245v1`
- Authors: Jiahui Dong, Yuxuan Cui, Haoran Liu, Zhen Yang
- Published: 2026-12-25
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.42245v1) | [pdf](https://arxiv.org/pdf/2612.42245v1)

## Abstract

Diffusion large language models (dLLMs) can predict multiple tokens in parallel and refine them in a flexible order. How well does this approach work for explaining existing code? We compare nine dLLMs and seven autoregressive (AR) models on code summarization and commit message generation in Java and Python. We also evaluate selected models on long-code extraction, README generation, and repository-level question answering. With model- and task-specific decoding settings for dLLMs and fixed settings for AR baselines, the dLLM group scores 19.7% higher in mean BLEU and 30.6% higher in mean ROUGE-L on code summarization. The corresponding relative gains on commit message generation are 40.8% and 46.8%. No single decoding configuration performs best across all models and tasks. With few denoising steps, the three dLLMs tested for efficiency can exceed the token throughput of AR baselines with KV caching, but higher throughput does not always shorten decoding time per function. LLaDA-1.5 and Dream-v0-Instruct-7B retain some ability to extract code structure beyond their nominal context windows. On README generation, Claude Sonnet 4.5 achieves higher BLEU and ROUGE-L, while Mercury 2 achieves higher structural similarity and code consistency. Both models generate substantially shorter documents than the longest references. Across 259 paired SWE-QA-Pro questions, repository tools raise Mercury 2's mean score from 29.98 to 39.22 out of 50, with the largest gains in correctness and completeness.
