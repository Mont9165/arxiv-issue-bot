# From ICL to SFT: Rethinking Workload-Adapted Enterprise NL-to-SQL with Fine-Tuned SLMs

- arXiv ID: `2612.20252v1`
- Authors: Ayush Agarwal, Ashish Talreja, Manasi Patwardhan, Sunita Sarawagi
- Published: 2026-12-12
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.20252v1) | [pdf](https://arxiv.org/pdf/2612.20252v1)

## Abstract

Large Language Models (LLMs) have significantly advanced natural language to SQL (NL-to-SQL) capabilities, enabling intuitive database interfaces. Enterprise databases present a unique setting in that they contain rich logs of historical NL-SQL queries, commonly referred to as the database workload that could be leveraged to boost the NL-to-SQL capabilities of LLMs. However, due to limited availability of labeled workload data, In-Context Learning (ICL) with proprietary LLMs has emerged as the dominant approach in the literature. In this work, we challenge this reliance on ICL by exploring the efficacy of fine-tuning open-source, task-aware Small Language Models (SLMs) directly on the available workload. Our findings demonstrate that Vanilla Supervised Fine-Tuning (SFT) with SLMs over workload, with and without augmentation of LLM-generated synthetic data, matches few-shot ICL with an LLM while reducing inference latency substantially. We thus propose a compelling, robust, and efficient alternative to proprietary LLMs for workload-adapted NL-to-SQL task.
