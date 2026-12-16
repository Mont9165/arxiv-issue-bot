# Few-Shot Design Matters: Understanding the Impact on LLM Performance and Cost - A Case Study on GitHub Issue Classification

- arXiv ID: `2612.23213v1`
- Authors: Syrine Khelifi, Ali Ouni, Ahmed E. Hassan
- Published: 2026-12-14
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.23213v1) | [pdf](https://arxiv.org/pdf/2612.23213v1)

## Abstract

Large Language Models (LLMs) have gained traction in supporting various Software Engineering (SE) tasks. Few-shot prompting has emerged as an effective alternative to fine-tuning by leveraging in-context examples to guide model behavior. However, its effectiveness depends on the number, selection, and ordering of examples, which can substantially affect prediction quality and inference cost. In this paper, we present an empirical study investigating the impact of few-shot prompt design on GitHub issue classification, a critical SE task supporting issue triaging, feature prioritization, and coordination in open-source software (OSS) development. We systematically analyze three dimensions: (1) the number of examples, (2) their selection, and (3) their ordering within prompts. We evaluate multiple prompt configurations across five OSS repositories using four open-source LLMs: Gemma, Llama, Mistral, and Qwen. For each configuration, we measure classification performance and prompt token usage to assess the trade-off between effectiveness and inference cost. Our results reveal that few-shot prompting is highly sensitive to example selection and ordering. We observe diminishing returns beyond 8 to 12 examples, with additional examples providing limited performance improvement. Across repositories, different example selections lead to 57% performance variation, while different orderings of the same examples result in performance variations of up to 99% and cost differences of up to 62%. Our findings highlight the importance of systematic, reproducible, and cost-aware few-shot prompt construction to improve the reliability and efficiency of LLM-based SE applications.
