# An Empirical Study of Architectural Violation Detection: The Effects of Rule Semantics, Finding Attribution, and Configuration Sensitivity

- arXiv ID: `2612.48244v1`
- Authors: Farid Feyzi
- Published: 2026-12-30
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.48244v1) | [pdf](https://arxiv.org/pdf/2612.48244v1)

## Abstract

Evaluating static architecture-conformance tools is often circular because no independent ground truth identifies violations of the intended architecture. This study introduces a contract-relative evaluation protocol that breaks this circle. A source-level oracle, independent of the evaluated tools, validates 86 grid mutations against a documented architecture contract, with an independent bytecode-level extractor confirming all frozen-core verdicts. Eleven Java systems at three evidence levels provide 277 mutation candidates: 97 oracle-validated (86 grid mutants and 11 executed external transfers) and 180 record-based external candidates. Baseline qualification excludes 2,722 records before tool execution. One engine is evaluated across 27 configurations, while a second is evaluated within its supported scope. An executed extension verifies 176 of 180 record-based anchors and assesses detection under operationalizable constraints. The engines agree on all 229 comparable slots, yet contract-side re-analysis reclassifies 39 verdicts under the specified modular-cycle semantics, showing that agreement does not establish correctness. Attribution precision for injected cycles is 0.060 (48/800), while no false positives occur on 150 permitted structures; the ported package-level rule fires on 32/40. Detection ranges from 0/86 to 86/86 across configurations. External detection reaches 9/9 for executed candidates and 162/169 for record-based candidates. The extension detects all 14 evaluable candidates; 143 others fall outside its declared coverage. The main contribution is a reusable, hash-pinned evaluation protocol, with researcher-operationalized ground truth as its principal limitation.
