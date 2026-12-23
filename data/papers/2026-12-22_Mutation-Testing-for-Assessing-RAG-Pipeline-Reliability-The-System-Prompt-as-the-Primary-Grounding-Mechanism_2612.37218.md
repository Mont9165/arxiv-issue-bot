# Mutation Testing for Assessing RAG Pipeline Reliability: The System Prompt as the Primary Grounding Mechanism

- arXiv ID: `2612.37218v1`
- Authors: Yahya Momtaz, Massimo Brescia, Adriano Ettari
- Published: 2026-12-22
- Primary category: `cs.IR`
- Categories: `cs.IR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.37218v1) | [pdf](https://arxiv.org/pdf/2612.37218v1)

## Abstract

Retrieval-Augmented Generation (RAG) systems are increasingly deployed in production environments; however, systematic methods for testing their reliability remain underdeveloped. This work adapts mutation testing to RAG pipelines by defining a set of operators across four stages: retrieval, context assembly, generation configuration, and query formulation. The approach is evaluated on a deployed heritage RAG system encompassing a multilingual collection of 15th-century incunabula, utilizing multiple independent large language model (LLM) judges and validation across two generator models. The results indicate that retrieval and context mutations primarily degrade relevance while preserving faithfulness, whereas removal of the grounding instruction leads to substantial hallucination, with the stronger generator exhibiting increased hallucination. Introduction of a novel adversarial context operator demonstrates that the LLM relies on retrieved context rather than parametric knowledge within this specialized domain. Statistical testing confirms significance for generation mutations and non-significance for all retrieval mutations. The proposed operators are system-agnostic and applicable to any RAG pipeline.
