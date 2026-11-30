# Memory Matters, but Retrieval Is Not Enough: An Empirical Study of Memory Systems

- arXiv ID: `2611.35997v1`
- Authors: Muhammad Waseem, Md Nasir Uddin Shuvo, Md Aidul Islam, Sampo Autio, Juho Poteri, Arto Salminen, Pekka Abrahamsson
- Published: 2026-11-26
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2611.35997v1) | [pdf](https://arxiv.org/pdf/2611.35997v1)

## Abstract

Large language model (LLM)-based systems increasingly use external memory to retain and reuse information across iterative interactions. This capability is relevant to AI-supported software evolution and engineering workflows, in which later steps depend on earlier decisions, constraints, and intermediate results. However, evidence remains limited about whether implemented memory systems improve performance on interdependent tasks or mainly increase retrieval activity. We conduct a matched comparison of a stateless baseline and three memory systems, Mem0, Hindsight, and Acontext, across 40 MemoryArena-based interdependent tasks, three LLMs, and three repeated executions, yielding 1,440 task-level observations. We examine partial progress, strict completion, Pass@k, position-specific and LLM-dependent effects, and observable retrieval and application behavior. Mem0 and Hindsight increase mean progress from 0.238 for the stateless baseline to 0.316 and 0.311, respectively, whereas Acontext provides a smaller gain that does not remain significant under the task-level analysis. Strict completion remains near the floor. Gains emerge at specific subtask positions and vary across LLMs, with the largest gains for GPT-5.5 and no reliable gain for Gemini 3.5 Flash. Retrieval volume alone does not explain performance: Acontext retrieves the most records but has the lowest answer overlap and marked usage, while Mem0 retrieves fewer records and, conditional on successful retrieval, has the highest values on both diagnostics. These findings show that memory can support partial progress without ensuring reliable task completion and should be evaluated as part of the complete LLM-memory configuration.
