# Specializing LLM Agents for Natural Language GUI Test Execution

- arXiv ID: `2611.35800v1`
- Authors: Ange Bardet, Moncef Zermache, Alexis Thomas, Arthur Gonzalez, Damien Nortier, Tom Millerat, Sébastien Salva, Redha Taguelmimt
- Published: 2026-11-26
- Primary category: `cs.MA`
- Categories: `cs.MA`, `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2611.35800v1) | [pdf](https://arxiv.org/pdf/2611.35800v1)

## Abstract

Executing natural language (NL) test cases directly on graphical user interfaces (GUIs) with large language model (LLM) agents can reduce the cost of developing and maintaining test scripts. However, existing approaches use relatively general-purpose agent architectures, limiting their ability to exploit differences between LLMs across testing capabilities. We address this limitation with a five-agent framework that decomposes GUI test execution into specialized agents and enables capability-specific LLM assignment based on measured performance for each task. To obtain reliable capability measurements, we introduce verified interaction with context replacement, which detects silent interaction failures and prevents corrupted GUI states from propagating to subsequent evaluations. Experiments with 11 locally deployable LLMs reveal substantial performance differences across capabilities, which supports the need for optimizing the agent assignement.
