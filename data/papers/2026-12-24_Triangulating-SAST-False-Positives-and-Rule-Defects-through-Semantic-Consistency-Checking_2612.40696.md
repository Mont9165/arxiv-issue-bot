# Triangulating SAST False Positives and Rule Defects through Semantic Consistency Checking

- arXiv ID: `2612.40696v1`
- Authors: Kaixuan Li, Yixiang Chen
- Published: 2026-12-24
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.40696v1) | [pdf](https://arxiv.org/pdf/2612.40696v1)

## Abstract

False positives are the dominant barrier to the adoption of Static Application Security Testing (SAST). Most warning-confirmation methods judge the flagged code in isolation, which entangles two questions at different scopes: whether this warning is false, and whether its rule is well-designed. Disentangling them lets a method explain why a warning fires and surface the rule defects behind systematic false positives.
  We recast SAST warning confirmation as structured semantic triangulation via the Semantic Consistency Triangle, which confirms a warning by diagnosing why it fired. The triangle decomposes confirmation into three independently checkable edges (Intent-Mechanism, Mechanism-Observation, Intent-Observation) at two scopes, where two edges judge the warning and one judges the rule. A single pass thus yields two complementary outputs: a per-warning decision that filters false positives, and a rule-level report that pinpoints the design flaw behind systematic ones for upstream repair. We instantiate it in TriGuard, an agentic prototype that extracts rule context and constructs code observations on demand, requiring no labeled data. On the OWASP Benchmark, TriGuard lifts CodeQL's precision from 72.71% to 100% at 98.80% recall, raising F1 from 84.20% to 99.40%; on 11 C/C++ projects it reduces 1,211 Infer warnings to 92 and 259 Cppcheck warnings to 50, surfacing a previously-unknown heap out-of-bounds read; and across real-world projects it reports 13 vulnerabilities (9 acknowledged by maintainers, 7 fixed, including 3 CVEs) and 13 rule defects across four SAST tools (9 merged upstream).
