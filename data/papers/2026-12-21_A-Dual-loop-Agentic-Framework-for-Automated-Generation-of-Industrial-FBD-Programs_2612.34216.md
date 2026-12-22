# A Dual-loop Agentic Framework for Automated Generation of Industrial FBD Programs

- arXiv ID: `2612.34216v1`
- Authors: Qiang Liu, Dongxia Wang, Wenhai Wang
- Published: 2026-12-21
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.34216v1) | [pdf](https://arxiv.org/pdf/2612.34216v1)

## Abstract

Large language models (LLMs) are increasingly applied to programmable logic controller (PLC) programming, yet existing work focuses almost exclusively on textual Structured Text (ST). In industrial practice, and in process automation in particular, much control logic is engineered in Function Block Diagram (FBD), where proven control strategies are kept as reusable templates. Generating FBD is substantially harder than generating ST. An FBD is a typed dataflow graph whose correctness depends on global topological properties, and a single unresolved reference renders a diagram unimportable. As a result, LLMs rarely obtain the compiler and runtime feedback that has made closed-loop ST generation successful, and existing FBD approaches remain open-loop, leaving correction and testing to the engineer. We present a dual-loop agentic framework that generates FBD programs without human intervention. In the inner loop, an agent retrieves block definitions on demand and incrementally constructs a typed FBD graph under deterministic topological guardrails; the graph is then compiled into PLCopen XML and schema-validated, aiming for an importable candidate. In the outer loop, CODESYS imports and compiles the program and executes it on a soft PLC against requirement-linked test cases, and compiler diagnostics and functional counterexamples are returned to the agent for evidence-grounded repair. We evaluated the framework on 294 FBD task specifications, with one repetition per task. We also compared targeted variants that disable knowledge retrieval, incremental construction, structural interception, or industrial-feedback repair. The framework passed the end-to-end functional evaluation on 290 tasks (98.64%). Its mean per-task resource use was 50,240 tokens and 111.65 seconds of time.
