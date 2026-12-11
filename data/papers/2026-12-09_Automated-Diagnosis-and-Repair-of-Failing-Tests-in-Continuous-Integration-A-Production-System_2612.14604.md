# Automated Diagnosis and Repair of Failing Tests in Continuous Integration: A Production System

- arXiv ID: `2612.14604v1`
- Authors: Moshe Atlow, Benjamin Gruenbaum, Or Itzahary, Chemi Atlow, Assaf Natanzon
- Published: 2026-12-09
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.14604v1) | [pdf](https://arxiv.org/pdf/2612.14604v1)

## Abstract

Coding agents built on large language models (LLMs) propose fixes for failing tests. Industrial reports count merged fixes. For an intermittent test, one pass after a fix is weak evidence. We present a system that diagnoses and repairs failing end-to-end tests in production continuous integration (CI). An LLM agent diagnoses each failure and states its confidence. A commercial coding agent checks each confident diagnosis and opens a pull request for review. A statistical rule confirms a merged fix once the test passes enough later runs without its original error. The system tried to repair 441 distinct failures, each one test failing with one error. Engineers merged 186 of its 280 pull requests, which addressed 220 distinct failures in the monitored pipeline. Of the merged pull requests, 76 changed product code. The rule confirmed 154 fixes, 18 failed again, and 48 still need more runs. For the fixes whose test ran at least 100 more times, the original error returned within these runs for 3.0%. The median share of runs that the test did not pass fell from 5.8% before the merge to 1.6% after. Diagnosis cost 3.30 USD per run, and repair 20.96 USD per merged pull request.
