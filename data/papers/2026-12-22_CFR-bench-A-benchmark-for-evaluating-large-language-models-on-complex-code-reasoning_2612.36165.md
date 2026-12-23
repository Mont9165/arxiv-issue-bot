# CFR-bench: A benchmark for evaluating large language models on complex code reasoning

- arXiv ID: `2612.36165v1`
- Authors: Ye Cao, Jiabao Zeng, Yujie Zheng, Jie Yang, Min Zhou
- Published: 2026-12-22
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.36165v1) | [pdf](https://arxiv.org/pdf/2612.36165v1)

## Abstract

Reasoning about code is an important capability of large language models (LLMs). Many existing benchmarks focus on individual functions, testing how well models predict inputs and outputs or whether the code they generate is functionally correct. These tasks offer limited coverage of the longer reasoning chains that arise when execution spans multiple function calls. We introduce CFR-bench, a benchmark for complex code reasoning that asks LLMs to predict the value of a variable at a specified point in a program. This task assesses how well models track changes in program state across function calls. We generate candidate problems from manually curated code examples and obtain reference answers by executing the programs. We use function call traces and the responses of reference models to adjust the difficulty distribution during generation. To balance evaluation cost with the ability to distinguish among models, we select 500 problems from more than 6,000 candidates. Accuracy on CFR-bench ranges from 1.6% to 98.98% across 42 LLMs. Several models that predict function outputs accurately on CRUXEval-O achieve substantially lower accuracy on CFR-bench. These findings suggest that relying on output prediction alone may overestimate some models' ability to reason about complex code. CFR-bench complements existing evaluations by directly assessing how models track program state across function calls.
