# Reliability Must Be A Protocol-Level Requirement of the Agentic Web

- arXiv ID: `2612.16953v1`
- Authors: Vishesh Narayan, Faizan Wajid, Ashok Agrawala
- Published: 2026-12-10
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.CL`, `cs.DL`, `cs.ET`, `cs.LG`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.16953v1) | [pdf](https://arxiv.org/pdf/2612.16953v1)

## Abstract

Reliability is a core but currently unsatisfied requirement of the Agentic Web, the emerging ecosystem of LLM-powered agents coordinating via standardized APIs such as MCP and A2A. Prevailing agent communication protocols adopt stateless, request-response interaction models that cannot prevent false commitments: cases where an agent confidently commits an incorrect answer after receiving a semantically corrupted tool response that passes transport-layer validation intact. Because such corruption is invisible to the protocol, output verification is required independently of model intelligence. To examine whether a session-layer design can address this gap, we implement the Agent Contract Protocol (ACP), a proof-of-concept protocol built on three primitives: persistent context handles, structured error signaling, and deterministic task bounds. We evaluate ACP against MCP across four published benchmarks: APPS (code generation), InterCode-Spider (multi-turn SQL), SWE-bench Verified (software engineering), and TravelPlanner (constrained planning) under controlled semantic noise injection at the tool-output level. Across all benchmarks and noise levels ($ε\in [0.0-0.6]$), ACP achieves an FCR of 0.000: no committed output fails the execution oracle. MCP, lacking protocol-level verification, achieves FCR of 0.27-1.00 depending on task difficulty, even at zero injected noise. These results hold across three model families: OpenAI (GPT-4o-mini), Anthropic (Claude Haiku 4.5), and Google (Gemini 2.5 Flash), confirming that the reliability gap is structural, not capability-dependent. More capable models achieve higher task completion rates under ACP, demonstrating that the protocol channels capability rather than suppressing it.
