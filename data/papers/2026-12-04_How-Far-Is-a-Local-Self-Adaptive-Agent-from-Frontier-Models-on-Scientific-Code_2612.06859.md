# How Far Is a Local Self-Adaptive Agent from Frontier Models on Scientific Code?

- arXiv ID: `2612.06859v1`
- Authors: Wannita Takerngsaksiri, Manya Mahajan, Scott Barnett
- Published: 2026-12-04
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.06859v1) | [pdf](https://arxiv.org/pdf/2612.06859v1)

## Abstract

Autonomous research agents built on large language models (LLMs) now generate the code behind scientific results, and such code often runs yet is scientifically wrong. To mitigate this, in software engineering, iterative code refinement, which later evolved into self-adaptive agents, is known to improve results on unit-test benchmarks. However, little has been measured on scientific code. In addition, while frontier models lead across benchmarks, open-weight models that run locally have grown capable of narrowing the gap, and they can be used where the data of an ongoing study must stay in-house. Therefore, our main research question is to assess how far a local self-adaptive agent is from frontier models on scientific tasks. In this paper, we introduce LoopLab, a harness that runs a self-adaptive coding agent, which executes code, inspects the outcome, and revises based on feedback. We conducted an experiment of LoopLab on 70 AstroVisBench notebooks with two local models, qwen3.5:122b and qwen3.8:27b, analyzing the revision budget up to 30. We compare each budget against three single-pass frontier models. Our findings show that (1) on output correct of processing tasks, 122B reaches Gemini 3.1 Pro, GPT-6 Sol and Claude Opus 5 within two, three, and five rounds respectively, and by thirty rounds leads all three significantly; (2) the improvement comes early, as both models separate from their first-pass by the second round and no increase after the eighth round is significant; and (3) committing the best round rather than the last round increases runs error-free by up to 22.9% and output correct by up to 15.8%. We also observe an oracle gap, the share of code that runs error-free yet is not output correct, of 8.8% to 35.7% depending on the model, task type and budget. This gap suggests the need to improve the scientific knowledge of agents, which the loop cannot supply.
