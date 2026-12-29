# LLMUS-TGen: LLM-Assisted Abstract Test Case Generationfrom User Stories via Use-Case and CFG Modeling

- arXiv ID: `2612.42062v1`
- Authors: Zhenzhen Yang, Tao Li, Chenhui Cui, Sida Deng, Rubing Huang, Shikai Guo, Nan Niu, Tsong Yueh Chen
- Published: 2026-12-25
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.42062v1) | [pdf](https://arxiv.org/pdf/2612.42062v1)

## Abstract

Requirements-based test generation derives test cases from software requirements to verify system behavior against user needs. User stories with acceptance criteria (ACs) are widely used to express functional requirements in agile development. Large Language Models (LLMs) offer potential for automating test generation from such requirements. However, direct generation may provide incomplete coverage of business processes, introduce requirement-unsupported behaviors, and produce inconsistent outputs across repeated runs. To address these issues, we propose LLMUS-TGen, an LLM-assisted approach that generates abstract test cases from user stories through explicit use-case construction and deterministic behavioral modeling. LLMUS-TGen comprises three main stages: (1) LLM-Based Use Case Construction; (2) CFG Construction and Path Derivation; and (3) Path-Conditioned Test Case Generation. We evaluate LLMUS-TGen against AutoUAT and LLM-Direct on 60 user stories from six application domains using three LLMs. Results show that LLMUS-TGen generates fewer test cases with lower fragmentation and fewer requirement-unsupported behaviors, while achieving greater stability in output size and semantic similarity across repeated runs. However, these improvements come with lower reference-test coverage. These findings highlight the potential of explicit behavioral modeling to improve the compactness and stability of LLM-based test generation while reducing requirement-unsupported behaviors.
