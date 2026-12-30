# Code Change Intent Prediction: A Comparative and Instance Space Analysis of Large Language Models

- arXiv ID: `2612.45887v1`
- Authors: Issam Oukhay, Moataz Chouchen, Ali Ouni, Mahi Begoug, Fatemeh H. Fard
- Published: 2026-12-29
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.45887v1) | [pdf](https://arxiv.org/pdf/2612.45887v1)

## Abstract

Source code evolves through changes that fix defects, add features, refactor code, or improve performance. Understanding change intent is essential for supporting Modern Code Review (MCR), helping reviewers interpret modifications and improve review quality. Prior studies infer change intent using simple heuristics, such as keyword matching in commit messages. However, these heuristics are often ambiguous, inconsistent, and fail to capture nuanced intentions. We introduce LLM4CCI, an approach that uses Large Language Models (LLMs) to predict the intent of a Gerrit code change from its textual description and source code modifications. We evaluate LLM4CCI on 1,134 code changes from three large open-source projects, Android, OpenStack, and Qt, labeled with seven intents. We compare eight LLMs, proprietary and open-weight, general-purpose and code-specialized, under zero-shot and few-shot prompting, and compare the best ones with a keyword heuristic, traditional Machine Learning (ML) classifiers, and fine-tuned transformer encoders. We use Instance Space Analysis (ISA) to study how change characteristics relate to LLM performance. DeepSeek, GPT-4o, and Gemini achieve the highest macro-F1 scores (0.76-0.80), outperforming all baselines, including GraphCodeBERT (0.56) and the keyword heuristic (0.47). Few-shot prompting does not meaningfully improve the top LLMs, and deprecate is the hardest intent. ISA shows that changes submitted by automated accounts, such as bot merges, are the hardest for almost all LLMs. Longer titles are associated with lower performance, and LLMs mostly miss intents rather than add incorrect ones. Our results help practitioners choose LLMs for intent-aware code review and identify changes for which predictions require greater scrutiny.
