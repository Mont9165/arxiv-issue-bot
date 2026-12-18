# Beyond Fixed Rubrics: An LLM-Written Per-Problem Verifier for Math Diagrams

- arXiv ID: `2612.28801v1`
- Authors: Shahrzad Esmat, Sriram Chakaravarthy, Sanyukta Tuti, Aryan Mistry, Kiran Byadarhaly, Ali Jannesari, Harish Kashyap
- Published: 2026-12-17
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.LG`
- Links: [abs](http://arxiv.org/abs/2612.28801v1) | [pdf](https://arxiv.org/pdf/2612.28801v1)

## Abstract

Large language models (LLMs) are widely used in education, and they can now draw the diagrams for mathematics problems. However, the bottleneck is verifying, at scale, that each diagram is correct. Prior work such as DiagramIR uses a fixed rubric: it looks for the same properties, regardless of what the diagram shows or what the problem asks for. We instead let an LLM write the checks for each problem, in three steps: it first lists the properties a correct diagram must have, then writes code for checking each property, and finally re-checks every property that the code reports as violated. A diagram is rejected only when the code and the LLM both find a property violated. But the properties and the code are themselves written by an LLM, and they can be wrong. We test the checks that Claude Opus 5 writes for 225 school-geometry problems. We borrow two tools from software verification: vacuity detection, which finds checks that pass on every diagram, and mutation testing, which asks whether a check passes a correct diagram and fails a wrong one. We first build wrong diagrams by injecting errors into correct ones, and then keep only the 58 that our experts confirm to be wrong from a human perspective. The experts also rate the properties, the code and the diagrams. One in eight of the checks passes on every diagram we run it on. The experts find only 5 of the 462 LLM-written properties wrong, but the code tests what its property says in only 27% of the checks. The LLM is far better at saying what to check than at writing the code that checks it. Using Claude Opus 5, our verifier is significantly better than DiagramIR on correct and on wrong diagrams: it rejects 20% of the correct diagrams drawn by GPT-5, GPT-5 mini and DeepSeek V4 Flash, while DiagramIR rejects 40%, and it catches 57% of our wrong diagrams, while DiagramIR catches 28%.
