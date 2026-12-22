# When Specifications Are Only Partially Formalized: Towards Reliable Clinical Reasoning

- arXiv ID: `2612.34198v1`
- Authors: Fucheng Niu, Songtao Jiang, Qinxin Wu, Tianxiang Hu, Yuan Wang, Shangde Gao, Hualiang Wang, Zuozhu Liu
- Published: 2026-12-21
- Primary category: `cs.CV`
- Categories: `cs.CV`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.34198v1) | [pdf](https://arxiv.org/pdf/2612.34198v1)

## Abstract

Modern coding agents succeed when their environments provide reliable, machine-checkable feedback that can constrain model behavior. Software development exemplifies this regime: executable artifacts, compilation, testing, and execution create dense feedback signals that make actions verifiable and correctable. Clinical reasoning presents a different challenge. Clinical guidelines provide rich specifications, but only part of their content can be converted into machine-checkable structure, while the remainder requires context-dependent semantic judgment. The challenge is therefore to operationalize the executable portions of clinical specifications without forcing inherently semantic decisions into rigid rules. We introduce GEVHarness, a guideline harness for reliable clinical reasoning under partially formalized specifications. GEVHarness partitions guidelines into machine-checkable structure, which receives deterministic runtime authority over explicit state, and contextual judgments, which remain model-mediated. The model interprets evidence, while the runtime decides what follows, withholds commitment when evidence is incomplete, and makes every trajectory verifiable by replay. Across eight frozen benchmark panels spanning workflow control, open clinical reasoning, and evidence control, GEVHarness is the strongest interface among matched text and model-guided structured baselines for both evaluated backbone blocks; it improves accuracy on cases whose correct decisions change with the evidence, and controlled interventions further show that the value of formalization depends not only on how much of the specification is executable, but on where runtime authority is placed. These results position partially formalized specifications as a distinct inference-harness regime: a specification need not be a complete execution oracle to govern inference.
