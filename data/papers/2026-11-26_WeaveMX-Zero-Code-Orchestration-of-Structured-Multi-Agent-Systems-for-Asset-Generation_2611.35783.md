# WeaveMX: Zero-Code Orchestration of Structured Multi-Agent Systems for Asset Generation

- arXiv ID: `2611.35783v1`
- Authors: Martin Lukasiewycz
- Published: 2026-11-26
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.MA`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2611.35783v1) | [pdf](https://arxiv.org/pdf/2611.35783v1)

## Abstract

Single-prompt Large Language Model (LLM) inference works well for self-contained queries, but generating complex, multi-part digital assets requires coordinated multi-agent systems (MAS). Existing tools pull in two directions. Code-centric state graphs demand heavy engineering and costly optimization. Open-ended harnesses and single-agent loops avoid that cost, yet suffer from inconsistent runs, lossy handoffs, and poor visibility into progress. As a remedy, this paper presents WeaveMX (Multi-agent eXecution), a declarative orchestration layer for agent harnesses whose main contribution is the zero-code definition of structured MAS in plain Markdown. Authors define orchestrators and isolated workers in partially predefined Markdown files that pair natural-language instructions with file and parameter ports, written by hand or from a brief. Dedicated skills guide agents through a predictable protocol, while programmatic Model Context Protocol (MCP) tools isolate worker directories, check port contracts, and track lifecycles in weave.md manifests. Declared port signatures induce cyclic workflow graphs that unwind at runtime into acyclic provenance graphs under concurrent execution and subset I/O, grounding static auditing and runtime checks. Because the LLM orchestrator reasons over files and resumable sessions rather than a compiled state machine, WeaveMX supports both batch runs and interactive human-AI workflows. Creators inspect live assets in a zero-token filesystem UI, steer at review gates, and make cross-stage surgical edits in natural language without pre-wired edges or checkpoint replay. WeaveMX supports Google Antigravity (agy) app and IDE, VS Code, and Cursor out of the box, with setup notes for Claude Code and Windsurf. Case studies in agy evaluate WeaveMX across rapid pipeline synthesis and production-scale interactive asset generation.
