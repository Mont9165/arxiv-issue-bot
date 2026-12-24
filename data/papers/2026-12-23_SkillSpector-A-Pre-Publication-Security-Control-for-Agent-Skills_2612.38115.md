# SkillSpector: A Pre-Publication Security Control for Agent Skills

- arXiv ID: `2612.38115v1`
- Authors: Nir Paz, Keshav Pradeep, Narendran Raghavan, Ashley Nikirk, Yashraj Basavaraj Patil, Mohit Gupta
- Published: 2026-12-23
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.38115v1) | [pdf](https://arxiv.org/pdf/2612.38115v1)

## Abstract

Agent skills package procedural knowledge for large language model (LLM) agents in a form that can be discovered and loaded at inference time. They let agents acquire domain-specific workflows without retraining, but they also create a new software supply-chain surface: a skill may combine natural-language instructions, activation metadata, permission declarations, dependencies, and executable helper code. Existing scanners rarely reason across all of these together. We present SkillSpector, a pre-publication security scanner for agent skills. SkillSpector normalizes a skill bundle into a shared state and runs static pattern detectors, AST and taint analyzers, manifest consistency checks, metadata poisoning checks, supply-chain checks, and optional LLM-based semantic analyzers. Its taxonomy is grounded in OWASP guidance for LLM and agentic AI applications, MITRE ATLAS, and OSV.dev vulnerability data. It produces terminal, JSON, Markdown, and SARIF output, a 0-100 risk score, and 64 rule patterns across 16 categories. Deterministic analyzers form the enforcement core; LLM-backed analyzers are advisory signals for human review. Functional validation exercises distinct skill risk surfaces, an unlabeled 178-skill field exercise checks operability on real skill layouts, and a 1,058-trace internal CI/CD analysis characterizes finding distribution and reviewer workload on a benign-skewed catalog. We do not claim precision, recall, or ecosystem-scale accuracy without a labeled corpus. The goal is to make skill risk visible, reviewable, and actionable before publication or installation.
