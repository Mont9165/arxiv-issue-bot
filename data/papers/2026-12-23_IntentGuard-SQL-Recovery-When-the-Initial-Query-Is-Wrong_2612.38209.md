# IntentGuard: SQL Recovery When the Initial Query Is Wrong

- arXiv ID: `2612.38209v1`
- Authors: Jiaheng Huang, Dingfeng Wang, Huck Boon Soon
- Published: 2026-12-23
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.38209v1) | [pdf](https://arxiv.org/pdf/2612.38209v1)

## Abstract

When SQL synthesized from natural language times out, preserving equivalence to the failed query can silently reproduce temporal-boundary or join-fanout errors. We present IntentGuard, a pre-execution verifier that compiles a compact structural contract from the user's question and schema DDL, then symbolically screens candidate rewrites via SQL abstract syntax tree analysis before database execution (1.41 ms median, 3.88 ms P99). We formalize a checked relational fragment and prove soundness properties for precision-aware temporal normalization and bottom-up superkey and multiplicity propagation across non-recursive CTEs, subqueries, and scoped outer joins. On ContractSemantics-112, IntentGuard achieves 104/104 correct in-scope verdicts, compared with 55/104 for an unhardened outer-block checker. We evaluate seven PostgreSQL 16 cohorts covering 11.62 million distinct rows, including four prospective cohorts with a frozen verifier, a three-call LLM budget, and a 15-second recovery deadline. On natural timeouts, IntentGuard achieves 59/59 correct recoveries on GPT-4.1 and 38/42 on GPT-4.1-mini, with no silent wrong answers, outperforming prompt-only contracts (25/59 and 11/42) and an LLM contract critic (24/59 and 11/42). On held-out warehouses, it achieves 29/30 correct recoveries without fabricating answers to six ambiguous questions. Under consistent timeout conditions, symbolic screening improves accuracy from 71/96 to 86/96 (p = 0.000061) and reduces silent errors from 17 to 1. We also identify limitations from contract compiler over-abstention and physical scan latency, observing parity with prompt-only recovery (32/60) on a timestamp-free workload derived from BIRD-Dev.
