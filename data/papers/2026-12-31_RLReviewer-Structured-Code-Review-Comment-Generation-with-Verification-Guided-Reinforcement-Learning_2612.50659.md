# RLReviewer: Structured Code Review Comment Generation with Verification-Guided Reinforcement Learning

- arXiv ID: `2612.50659v1`
- Authors: Junji Yu, Dong Wang, Shuochuan Li, Tao Xiao, Yanjie Jiang, Junjie Chen
- Published: 2026-12-31
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.50659v1) | [pdf](https://arxiv.org/pdf/2612.50659v1)

## Abstract

Code review is a fundamental practice in modern software development, yet generating high-quality review comments remains labor-intensive. Existing approaches leveraging pre-trained and large language models show promise but are often limited by noisy supervision and direct code-to-comment formulations that leave key review decisions implicit, reducing interpretability and practical usefulness. In this paper, we propose RLReviewer, a reinforcement learning (RL)-based framework that models automated code review as a structured, multi-stage decision-making process. RLReviewer constructs rule-grounded review supervision by enriching diff-based representations with function-level context and explicitly categorizing review comments into explicit rules. It then initializes an LLM via supervised fine-tuning to acquire foundational knowledge, followed by verification-guided RL optimized through Group Sequence Policy Optimization. A multi-dimensional reward jointly evaluates code localization accuracy, rule categorization correctness, and comment quality. Experiments on the CodeReviewer benchmark show that RLReviewer consistently outperforms state-of-the-art LLMs and specialized code review approaches across all metrics. Further analyses demonstrate robust performance across different rule categories and highlight the benefit of combining syntactic and semantic signals in reward design. Human and LLM-assisted evaluation confirms that RLReviewer produces review comments that are more accurate, readable, and relevant to developers, demonstrating the effectiveness of structured and interpretable RL for automated code review.
