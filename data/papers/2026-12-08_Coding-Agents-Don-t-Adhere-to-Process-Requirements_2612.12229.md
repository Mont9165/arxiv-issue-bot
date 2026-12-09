# Coding Agents (Don't) Adhere to Process Requirements

- arXiv ID: `2612.12229v1`
- Authors: Zipeng Ling, Dayi Lin, Prachi Patel, Summer Davies, Sarah Payne, Judge Hiciano, Gemma Garriga, Zhou Yang
- Published: 2026-12-08
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.CL`
- Links: [abs](http://arxiv.org/abs/2612.12229v1) | [pdf](https://arxiv.org/pdf/2612.12229v1)

## Abstract

Software development builds on shared processes that turn past experience into guidance for everyday work. For example, reproducing a bug before editing and checking it again after a repair helps developers establish what failed and whether their changes addressed it. As coding agents take over development tasks, they also need to follow the processes specified for their work. Yet current evaluation (e.g., checking a patch against tests) does not establish that the agent followed those processes. This motivates us to conduct a study of such process requirements and agents' adherence to them. We extract 771 process requirements from 51 instruction sources, and then mutate them by changing their semantics. We run four models with mini-SWE-agent on 100 SWE-bench Pro tasks under the original and the mutated process requirements. Our evaluation reveals substantial gaps in agents' adherence to process requirements. Even under the original ones, the four models follow only 38.4%-52.5% of the evaluated requirements on average. In our mutation experiments, removing a requirement from the prompt lowers adherence to it, but agents still adhere to it at 28.2%-42.4%, far higher than zero, while reversing a requirement lowers adherence to its revised version. Our findings motivate training AI agents to follow process requirements and correcting violations during agent runtime.
