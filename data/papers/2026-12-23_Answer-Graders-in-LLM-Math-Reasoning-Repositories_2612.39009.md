# Answer Graders in LLM Math Reasoning Repositories

- arXiv ID: `2612.39009v1`
- Authors: Ehsan Rassekh
- Published: 2026-12-23
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.CL`, `cs.LG`
- Links: [abs](http://arxiv.org/abs/2612.39009v1) | [pdf](https://arxiv.org/pdf/2612.39009v1)

## Abstract

Research on mathematical reasoning with large language models (LLMs) depends on answer graders: small programs that decide whether a model answer matches the reference answer. These programs are often copied from one repository to another. This paper studies 57 popular repositories; grader files are found in 25 of them. Copies are rarely edited after they are added, and 12 of the 25 repositories contain a file that calls eval(), a pattern linked to a published vulnerability. Graders from different families disagree on simple inputs. On 220 model responses with one numeric answer from VerifierBench, the share of accepted responses ranges from 6.8% to 57.7% depending on the grader, while human annotators accept 55.9%. The results suggest that papers should report which grader they use, and that copied grading code needs maintenance.
