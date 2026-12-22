# Specializing Language Models for EPANET Coding through Synthetic Data Generation and Fine-Tuning

- arXiv ID: `2612.34530v1`
- Authors: Oriol Alàs, Ian Palacín, Lluís Echeverria, María del Carmen Ramírez-Trujillo, Marcel Ortiz, Júlia Machetti-Vallverdú
- Published: 2026-12-21
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`, `cs.CL`, `cs.LG`
- Links: [abs](http://arxiv.org/abs/2612.34530v1) | [pdf](https://arxiv.org/pdf/2612.34530v1)

## Abstract

Generative and agentic artificial intelligence is transforming system operation and management across engineering domains, enabling natural-language interaction, automated workflows, and decision support. Frontier Large Language Models (LLMs) demonstrate increasing capabilities in domain-specific engineering tasks, including the operation of Water Distribution Networks (WDNs). However, reliance on proprietary models introduces recurring costs, vendor lock-in, and data confidentiality concerns. Custom fine-tuning and deployment of LLMs can be prohibitive due to training data scarcity and computational and maintenance costs. This work proposes a two-stage framework for developing resource-efficient EPANET coding agents based on open-weight language models, combining synthetic data generation with targeted fine-tuning. First, a synthetic data-generation pipeline constructs natural-language problem descriptions and corresponding code solutions and iteratively validates their quality. Second, six open-weight Qwen2.5-Coder models are fine-tuned on the generated corpus, resulting in EPANET-Coder, a family of domain-specialized models for EPANET modelling tasks. We evaluate the framework against general-purpose LLMs and state-of-the-art code generation models across different coding scenarios. EPANET-Coder-32B outperformed all evaluated frontier models, surpassing the best-performing one (GPT-6 Astra) by 3.1 percentage points at lower inference costs, while fine-tuning consistently improved performance, with gains of up to 73.96 percentage points over the respective base models. These findings demonstrate that the framework provides a practical and scalable approach for developing resource-efficient, domain-specialized coding assistants that enable local deployment without transmitting sensitive data to external providers, reducing vendor dependence and protecting data confidentiality.
