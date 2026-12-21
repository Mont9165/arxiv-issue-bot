# Porting a Production CFD Code from Fortran to C++ Using a Self-Hosted LLM with Bitwise Validation

- arXiv ID: `2612.30539v1`
- Authors: Kengo Suzuki, Takeshi Iwashita, Kenya Kitada, Ryoichi Kurose
- Published: 2026-12-18
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.30539v1) | [pdf](https://arxiv.org/pdf/2612.30539v1)

## Abstract

We report a case study of porting a real-world computational fluid dynamics (CFD) code with approximately 110,000 lines of Fortran to C++ using a self-hosted large language model (LLM). This work investigates two aspects of LLM-based code porting. First, we examine whether a self-hosted LLM combined with a general-purpose coding agent can handle production-scale code porting. Second, we explore a ``vibe coding''-like approach in which humans provide only instructions without directly writing, editing, or reviewing any code, including test scripts, during the porting process. We used a self-hosted DeepSeek-family model with OpenCode and adopted bitwise identity of numerical outputs as the acceptance criterion. The porting process took 18 active days and consumed approximately 7.2 billion tokens, including 7.0 billion cached tokens. Independent validation after porting confirmed that the Fortran and C++ implementations produced bitwise-identical numerical outputs under the tested conditions, demonstrating the feasibility of both approaches. However, stable operation of the self-hosted LLM and agent remained challenging, and the effectiveness of bitwise validation depended on the test conditions and the numerical outputs examined. These findings suggest the importance of managing reliable agent execution and carefully selecting verification conditions.
