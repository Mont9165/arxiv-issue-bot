# AI-Powered Text-to-SQL System for Large Databases

- arXiv ID: `2612.28376v1`
- Authors: Mukesh Kumar Singh
- Published: 2026-12-17
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.28376v1) | [pdf](https://arxiv.org/pdf/2612.28376v1)

## Abstract

Enterprise Resource Planning (ERP) databases are large, highly interconnected, and encoded with domain-specific terminology, making them challenging for conventional Text-to-SQL approaches. This paper presents an end-to-end AI-powered Text-to-SQL system for a real enterprise ERP application spanning 68 tables and 1,078 columns across two functional modules.
  The system comprises four phases: (1) ingestion of ERP design documents into an SME-reviewed schema and business-vocabulary store; (2) hybrid retrieval combining BM25 and a dense embedding model (BAAI/bge-m3) through Reciprocal Rank Fusion (RRF); (3) runtime inference covering module detection, ambiguity resolution, structured intent generation, deterministic SQL compilation, and validation; and (4) local Small Language Model (SLM) training using Qwen2.5-3B-Instruct with LoRA supervised fine-tuning followed by RLVR using Group Relative Policy Optimization (GRPO).
  Deterministic SQL compilation enforces critical, non-derivable business rules such as a default revision-sequence filter. On a 50-question held-out evaluation set, the trained SLM achieved 92% table-selection accuracy and 98% rule compliance, matching the key production metrics of a hosted frontier-LLM baseline across two independent RLVR runs. RLVR increased the training reward from approximately 1.27 after SFT to above 2.2, at a total training cost of approximately USD 1-2 using free-tier GPU credits.
  The results demonstrate that schema grounding, hybrid retrieval, deterministic SQL generation, and verifiable reinforcement learning can enable a small, locally deployable model to provide an accurate and cost-effective alternative to hosted LLMs for well-scoped enterprise Text-to-SQL tasks, while keeping proprietary schema and query data entirely within the deploying organization's own environment.
