# EviFix: Strategy-Constrained Evidence Reasoning for Automated Vulnerability Repair

- arXiv ID: `2612.50929v1`
- Authors: Fujie Zhou, Yang Wang, Lyuye Zhang, Hui Li, Wei Wang, Haoye Tian
- Published: 2026-12-31
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.CR`
- Links: [abs](http://arxiv.org/abs/2612.50929v1) | [pdf](https://arxiv.org/pdf/2612.50929v1)

## Abstract

In light of automated vulnerability repair (AVR), LLM-based approaches have emerged as a promising direction, yet they remain fundamentally limited: most existing approaches lack structured domain knowledge tailored to security repair, and rely heavily on statically pre-extracted context, limiting their ability to actively exploit repository-level information during reasoning.
  We present EviFix, a strategy-constrained evidence reasoning framework for AVR that grounds repair decisions in source-anchored facts and a curated strategy space. Taking only a sanitizer crash log and the vulnerable source code as input, EviFix centers on two interlocking components: a strategy database that encodes domain-expert knowledge as a hierarchical mapping from ten security invariants to concrete repair strategies, where each strategy carries a falsifiable applicability condition; and an evidence-exploration agent that actively navigates the codebase over Code Property Graph, with each step directed at confirming or falsifying one such condition, to collect source-anchored facts linking error symptoms to structural root causes. The agent jointly produces a structured evidence package and a set of priority-ranked repair plans. Independent generation agents then instantiate each plan into a candidate patch and validate it through compilation and PoC re-execution.
  Evaluated on real-world C/C++ vulnerabilities from the Vul4C benchmark, EviFix correctly repairs 82.8% of them, 17.1 percentage points above the strongest baseline. On a contamination-free set of 30 vulnerabilities disclosed after the LLM training cutoff, it correctly repairs 70.0% of them, matching the strongest baseline at about a quarter of its token cost. These results position strategy-constrained evidence reasoning as cost-efficient, targeted repair, and show that it repairs unseen vulnerabilities without relying on memorized patches.
