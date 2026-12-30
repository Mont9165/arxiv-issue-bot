# HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents

- arXiv ID: `2612.45906v1`
- Authors: Yinbo Yu, Jiehao Zhang, Jing Fang, Sai Xu, Chunwei Tian, Qi Zhu
- Published: 2026-12-29
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.45906v1) | [pdf](https://arxiv.org/pdf/2612.45906v1)

## Abstract

Persistent large language model (LLM) agents execute consequential tool-driven actions across tasks, runtime sessions, worker handoffs, and process failures. Authorizing these actions requires tracking prior approvals, protected data accesses, and cumulative resource use. However, the relevant history depends on each policy's logical authorization scope, which may not align with runtime session or principal identities. Binding authorization state to a narrower scope fragments shared histories and may permit unauthorized actions, while binding it to a broader scope merges unrelated histories and may deny legitimate requests. To address this problem, we present \textsc{HistBound}, a framework for checking and enforcing authorization-history scopes. \textsc{HistBound} makes each policy's logical history owner explicit and verifies that monitored events, storage keys, and lifecycle transitions preserve the intended scope. It further applies domain scope invariants to identify cases where structurally consistent mappings violate the policy's intended business scope. At runtime, \textsc{HistBound} uses transactional gates to mediate external effects, coordinate concurrent reservations, and reconcile failures using authenticated provider evidence when available. We evaluate \system using a 2,304-episode benchmark, native agent SDKs, stateless MCP retry flows, policy-session bridges, LLM workloads, and multi-process fault injection. The results show that \textsc{HistBound} detects structural misconfigurations and the evaluated domain-scope errors while preventing unauthorized provider commits across the tested agent lifecycles.
