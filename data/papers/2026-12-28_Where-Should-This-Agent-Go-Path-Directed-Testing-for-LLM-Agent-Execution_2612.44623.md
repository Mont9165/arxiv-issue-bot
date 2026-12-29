# Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution

- arXiv ID: `2612.44623v1`
- Authors: Jincheng Wang, Min Zheng
- Published: 2026-12-28
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.44623v1) | [pdf](https://arxiv.org/pdf/2612.44623v1)

## Abstract

Path-directed testing for large language model (LLM) agents is an essential yet unmet need. Enterprises govern agent workflows with natural-language directives (e.g., skills, system prompts, and standard operating procedures), yet verifying specific conditional paths remains hard because directives are unstructured and traces require auditing for both path adherence and rule compliance. We present AgentGo, the first path-directed testing framework for directive-following LLM agents. Building on agent control-flow graph (ACFG) compilation, AgentGo models any target path as an ordered branch-decision sequence and solves its joint guards with Z3 to synthesize a concrete user prompt. After execution, it passively aligns traces over the full ACFG and uses an alignment-assisted three-judge oracle to separate passes from path deviations, execution violations, generation issues, and environment limits. Across 269 directives and 4,808 runs over two harnesses and four LLMs, AgentGo raises macro target yield by +30.2% (88.2% versus 58.0%), uncovers 2.07x more agent faults, and exposes 727 fault runs, with 56.5% of execution violations occurring along aligned paths.
