# Extending GPU Databases with Semantic Queries over Multimodal Data

- arXiv ID: `2612.05153v1`
- Authors: Rathijit Sen, Matteo Interlandi
- Published: 2026-12-03
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.05153v1) | [pdf](https://arxiv.org/pdf/2612.05153v1)

## Abstract

Data analysts increasingly want to run SQL over unstructured, multimodal data (text, images, audio) with AI operators that filter, classify, extract, score, and join rows using large language models. GPU databases accelerate relational queries by running scans, joins, and aggregations on the GPU. Although there is a natural synergy between the two, surprisingly, these capabilities remain separate: semantic query engines run the relational layer on CPUs, while GPU databases lack first-class support for semantic operators.
  We present GSQ, the first engine to address this gap. GSQ runs the relational operators of a semantic query on the GPU together with its AI operators in-process on the same GPU with cheaper, task-specialized, non-generative proxy models wherever possible. Across text, image, and audio workloads, GSQ runs semantic queries up to two orders of magnitude faster than served multimodal LLMs (MLLMs). GSQ broadens the applicability of GPU databases to GPU-native execution of semantic queries.
