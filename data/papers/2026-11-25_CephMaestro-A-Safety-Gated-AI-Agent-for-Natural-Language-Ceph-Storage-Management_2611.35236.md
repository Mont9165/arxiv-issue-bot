# CephMaestro: A Safety-Gated AI Agent for Natural-Language Ceph Storage Management

- arXiv ID: `2611.35236v1`
- Authors: Vladislav Esaulov, Lipeng Wan
- Published: 2026-11-25
- Primary category: `cs.DC`
- Categories: `cs.DC`, `cs.AI`, `cs.OS`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2611.35236v1) | [pdf](https://arxiv.org/pdf/2611.35236v1)

## Abstract

Managing Ceph storage clusters is challenging because operators must reason across interacting subsystems such as OSDs, placement groups, pools, CRUSH topology, and recovery behavior, and many tasks require multi-step diagnosis and careful verification. Large language models (LLMs) could reduce this burden through natural-language management, but two challenges arise. First, storage management is safety-critical: incorrect actions can cause outages, data loss, recovery storms, or severe client-I/O disruption. Second, large proprietary LLMs are expensive and slow for interactive operations, motivating designs that work with smaller open-source models.
  This paper presents CephMaestro, a safety-gated AI agent for natural-language Ceph storage management. CephMaestro uses an LLM to interpret operator intent, select tools, and construct workflows, while separating model-driven planning from deterministic execution control. It exposes 112 typed Ceph tools, combines a fast path for simple requests with a bounded ReAct-style loop for multi-step workflows, and mediates state-changing actions through a deterministic action engine that performs risk classification, confirmation gating, dry-run handling, rate limiting, and audit logging. We evaluate CephMaestro with five locally served open-source models on 122 Ceph management prompts. ReAct-style execution consistently improves workflow completion, with the best model reaching 91.3% goal achievement; deterministic shortcuts raise this to 91.9% while cutting average latency from 90.3s to 3.8s. The safety layer achieves 100% risk-classification accuracy on 95 labeled actions and gates all 37 high-risk workflow cases with zero observed unsafe leaks. These results show that smaller open-source LLMs can support useful Ceph management when model planning is constrained by storage-aware execution control.
