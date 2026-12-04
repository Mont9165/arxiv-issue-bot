# When Labels Are Scarce: Rethinking GitHub Issue Classification

- arXiv ID: `2612.04975v1`
- Authors: Yasaman Abedini, Shahab Hosseini Moghaddam, Mohammad Mahdi Akbar, Leila Sadat Alavi Tabatabaie
- Published: 2026-12-03
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.04975v1) | [pdf](https://arxiv.org/pdf/2612.04975v1)

## Abstract

Automatically classifying GitHub issues can support issue triage and software project management. However, the effectiveness of issue classifiers can degrade when models are applied across repositories, where issue terminology, and reporting practices may differ. Despite its practical importance, the effect of repository shift and the effectiveness of strategies to mitigate it have received limited attention. In this paper, we conduct a comprehensive three-phase empirical study of GitHub issue classification across four practical repository scenarios. First, we quantify the impact of repository shift on fine-tuned classifiers and examine differences across repositories and issue types. Second, we investigate whether training-data scaling and LLM-based prompting can mitigate the observed performance degradation. Finally, we evaluate heterogeneous ensembles that combine probability-based signals from fine-tuned models with semantic predictions from an LLM, comparing voting and meta-learning strategies. Our results show that repository shift substantially reduces classification performance, with F1 decreasing by 11.8--15.6\% across repository-level comparisons and by up to 25.1\% for the Question class. Neither data scaling nor LLM-based prompting consistently eliminates this degradation. In contrast, heterogeneous ensembles partially mitigate the effect of repository shift, with meta-learning improving F1 by 1.5--5.9\% over the corresponding baseline configurations. Error analysis further shows that the ensemble benefits from complementary model predictions, particularly when multiple base models correctly classify an issue. These findings highlight the potential of heterogeneous ensembles to improve robustness while also showing that repository shift remains a persistent challenge.
