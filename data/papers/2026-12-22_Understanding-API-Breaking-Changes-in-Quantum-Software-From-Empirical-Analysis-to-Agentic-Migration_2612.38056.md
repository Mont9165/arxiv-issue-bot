# Understanding API Breaking Changes in Quantum Software: From Empirical Analysis to Agentic Migration

- arXiv ID: `2612.38056v1`
- Authors: Haruto Ohto, Yuta Ishimoto, Shinji Kusumoto
- Published: 2026-12-22
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.38056v1) | [pdf](https://arxiv.org/pdf/2612.38056v1)

## Abstract

Library evolution can introduce breaking changes, requiring client developers to migrate their code. For classical software, prior studies have shown that breaking changes are common, and large language model (LLM) agents have been proposed to migrate the affected clients. However, it remains unclear whether these findings generalize to quantum software, which is built on libraries such as Qiskit, Cirq, and PennyLane. Therefore, we studied the breaking changes of 18 quantum software libraries and evaluated an LLM agent for migration on the clients that these changes affect. Our analysis covered 573 release pairs of these libraries, 15,228 client repositories, and 22 migrations that developers actually performed in these repositories. The results showed that 60.4% of the release pairs contain at least one breaking change. The LLM agent with Claude Sonnet 5.5 produced correct migrations in 64.5% of the runs. In our analysis of the root causes, 14.3% have quantum-specific causes in circuit compilation and measurement statistics. Our findings highlight the prevalence of breaking changes in quantum software libraries. They also suggest that agentic migration requires knowledge of quantum computing as well as information about breaking changes.
