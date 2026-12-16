# An Empirical Study of Optimization-Type-Aware Test Generation for Compiler Fault Localization

- arXiv ID: `2612.23462v1`
- Authors: Han Le Bao Do, HeuiChan Lim
- Published: 2026-12-14
- Primary category: `cs.PL`
- Categories: `cs.PL`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.23462v1) | [pdf](https://arxiv.org/pdf/2612.23462v1)

## Abstract

Compiler fault localization often relies on passing and failing test programs. However, generating these programs can require expensive mutation search and/or program analysis, including control-flow and data-flow graphs. With the advancement of modern large language models (LLMs), there is ongoing research into the effectiveness of LLMs in generating test programs to localize faults in compiler source code. In this work, we investigate whether LLMs can generate effective test programs using limited bug information, particularly the optimization pass suspected of containing the fault. To investigate this question, we developed OptWit, an LLM-based prototype that uses optimization-specific guidance to generate and validate test programs for compiler fault localization. We evaluated OptWit using OpenAI's GPT-5.2 on 59 real LLVM bugs that span 14 optimization types. We compared its fault-localization and runtime performance against a baseline approach, RecBi. OptWit localized 31 of the 59 bugs within Top-10, compared with 29 for RecBi, while achieving approximately 4.5x lower median runtime on the 54 bugs where both approaches successfully generated passing witnesses. These results suggest that LLM-based witness generation with limited optimization-specific information can achieve competitive fault localization at significantly lower runtime.
