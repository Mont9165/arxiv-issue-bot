# Mutation-Guided Hallucination Repair in Large Language Models

- arXiv ID: `2612.47890v1`
- Authors: Borui Yang, Zeyu Sun, Md Afif Al Mamun, Gias Uddin, Fanjiang Xu, Jie M. Zhang
- Published: 2026-12-30
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.47890v1) | [pdf](https://arxiv.org/pdf/2612.47890v1)

## Abstract

Large language models (LLMs) can produce plausible but incorrect answers and code. Many existing methods focus on detection, require external evidence or model adaptation, or assess consistency across perturbed inputs. We propose MutRepair, a self-contained framework that repairs hallucinations by applying metamorphic mutations to model outputs. Starting from an initial response, MutRepair generates variants guided by metamorphic relations, independently examines and repairs each candidate under an explicit fault assumption, and uses LLM-as-Judge Aggregation to select the final output. Task-specific mutation operators adapt this workflow to factual question answering and code generation. MutRepair works with both open- and closed-source LLMs without external knowledge, tools, or retraining. We evaluate four LLMs on three factual question-answering benchmarks and one executable code-generation benchmark. On factual question answering, MutRepair achieves the lowest overall recheck hallucination rate (RHR) for every model, reducing RHR by 9.2%-47.1% relative to the strongest baseline while keeping the overall over-correction rate below 3% for each model. On code generation, MutRepair achieves the lowest RHR and the highest hallucination repair rate (HRR) for all four models. It reduces RHR by 1.61%-40.40% relative to the strongest baseline and repairs 22.3%-44.9% of initially incorrect programs. Repeated runs and sensitivity analyses show that these gains remain stable across stochastic generations and variations in temperature and mutation count.
