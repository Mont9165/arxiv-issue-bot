# AlgoEng: Can LLM Agents Speed Up Published Algorithm Implementations?

- arXiv ID: `2612.43668v1`
- Authors: Jialong Chen, Shangwen Lv, Xiaochen Cai, Chuan Chen
- Published: 2026-12-27
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.43668v1) | [pdf](https://arxiv.org/pdf/2612.43668v1)

## Abstract

Agents powered by large language models (LLMs) have shown a remarkable ability to optimize code. However, many benchmarks derive their tasks from performance improvements that developers have already made. In these tasks, we know in advance that a faster implementation exists. Less is known about how much further agents can improve code that experts have carefully optimized. To investigate this question, we turn to algorithm engineering, a field in which improving the practical efficiency of algorithms is itself a central research goal. We introduce AlgoEng, a benchmark built from 51 research papers and their authors' implementations. We evaluate eight LLMs, each making three independent attempts per task. Surprisingly, on 42 of the 51 tasks, both leading models achieve a geometric mean speedup of $2\times$ or more in at least two attempts. Even when we require each qualifying submission to reach $2\times$ on \emph{every} held-out input, both models still meet this criterion on 31 tasks. The code for AlgoEng is available at https://github.com/GalenChen320/algoeng.
