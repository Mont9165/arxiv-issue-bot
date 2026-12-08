# Scenarios as Modelling Unit for Grammar-Constrained Model Generation with Large Language Models

- arXiv ID: `2612.09756v1`
- Authors: Milliam Maxime Zekeng Ndadji, Franck Bruno Tonle Noumbo
- Published: 2026-12-06
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`, `cs.CL`
- Links: [abs](http://arxiv.org/abs/2612.09756v1) | [pdf](https://arxiv.org/pdf/2612.09756v1)

## Abstract

Large language models (LLMs) are increasingly used to turn textual descriptions into models (process models, domain models, state machines), but the models they write are often malformed or unfaithful to their description, and the existing remedies (constrained decoding, validation and repair) still leave the expert with an abstract model to review. We propose SGMS (Scenario-Grounded Model Synthesis), a method in which the LLM never writes the abstract model: it writes concrete scenarios under a grammar specialised to the vocabulary of the system, a deterministic synthesiser abstracts them into the model, and diagnostics illustrated by concrete witnesses drive the repair of the scenarios. We state what a modelling language must provide to accommodate the method and the properties expected from its synthesiser, and instantiate it on LSAWfP process models, UML class diagrams and finite state machines. On four benchmarks (97 descriptions, 9,470 runs with two OpenAI models), SGMS always yields a model of the language and clearly outperforms unconstrained generation, but only matches generation under grammar and generation with validation and repair. Its benefit lies in validation: on administrative processes, a simulated expert reviewing three scenarios detects 88% of wrong models without false alarm, whereas reviewing the model raises false alarms on 64% of correct ones. The implementation, the raw outputs of all calls and the analysis scripts are publicly available.
