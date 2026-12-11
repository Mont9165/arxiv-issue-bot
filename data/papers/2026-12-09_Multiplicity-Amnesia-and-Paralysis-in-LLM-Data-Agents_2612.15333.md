# Multiplicity Amnesia and Paralysis in LLM Data Agents

- arXiv ID: `2612.15333v1`
- Authors: Peter S. Eldridge, Mateusz Faltyn, Minh Nguyen
- Published: 2026-12-09
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.15333v1) | [pdf](https://arxiv.org/pdf/2612.15333v1)

## Abstract

LLM agents with SQL access to data warehouses test many subgroup hypotheses and report the most striking. We study two failure modes: unassisted agents lost count of their tests and reported noise (multiplicity amnesia), while some prompted to be rigorous over-corrected and reported almost nothing (multiplicity paralysis). We compare a statistician prompt, stratified statistics, and SignalGuard, a ledger that counts every hypothesis the database evaluates and certifies findings against the correlation-adjusted breadth of the search. In two pre-registered studies (328 sessions, four frontier models) on synthetic credit warehouses with known ground truth, unassisted agents reported spurious subgroups in 18 of 28 null-warehouse sessions, against 0 of 28 for both SignalGuard and a prompted statistician (one-sided Fisher p = 6.2e-8); the statistician recovered 13.9% of planted signals, SignalGuard 55.6%. The safety gap replicated on new seeds (21 vs. 4 of 28; p = 4.6e-6). A statistician with a Benjamini-Hochberg procedure and the same statistics but no ledger was about as safe (6 of 28) and recovered more signals (69.4% vs. 57.2%). A third pre-registered study ran both protocols with two local open-weight models (656 sessions). Unassisted agents reported noise in 111 of 112 null sessions; for the primary model, Gemma 4 31B, SignalGuard reduced this to 4 and 5 of 28. It was safer than a statistician with the same statistics (5 vs. 15 of 28; Holm p = 0.017), though the arms also differ in prompt, and no safer than a prompted statistician under the Study 1 protocol (4 vs. 4 of 28). Amnesia was robust across models and studies; paralysis depended on model and prompt. For the frontier models, most protection came from a procedural prompt with correctly stratified statistics, and the pre-registered tests did not show added value from session-level accounting.
