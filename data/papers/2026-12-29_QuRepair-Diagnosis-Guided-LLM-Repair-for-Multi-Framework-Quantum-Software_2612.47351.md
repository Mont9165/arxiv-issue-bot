# QuRepair: Diagnosis-Guided LLM Repair for Multi-Framework Quantum Software

- arXiv ID: `2612.47351v1`
- Authors: Ali Slim, Haydar Hamieh, Jawad Kotaich, Yehya Ghosn, Mahdi Chehimi, Ammar Mohanna
- Published: 2026-12-29
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.47351v1) | [pdf](https://arxiv.org/pdf/2612.47351v1)

## Abstract

Large language models (LLMs) have shown strong performance in classical program repair, but quantum programs introduce challenges arising from quantum-specific operations, semantics, and programming frameworks. We introduce QuRepair, a structured quantum-aware repair framework in which static linter diagnostics, API evidence, and quantum-semantic rules inform a structured typed diagnosis produced by a decision model (Jev). A separate repair LLM uses this diagnosis and a textual circuit rendering to iteratively repair the program. For controlled evaluation, we also introduce a multi-framework fault-injection methodology spanning Qiskit, Cirq, PennyLane, and OpenQASM. Faults are defined by their intended effect and aligned across frameworks through canonical-source mutation and validated translation, with API faults realized through framework-specific mutations. Real-world Bugs4Q-Robust faults provide an independent external evaluation. Evaluating five general-purpose and quantum-specific baselines, we find that existing methods vary substantially across frameworks and struggle on quantum-semantic faults, especially relative-phase and noncommuting operation-order errors. With GPT-4o, QuRepair achieves 62.83% overall repair success, 15.79 percentage points above the strongest baseline at 47.04%, with the highest success on three frameworks and a tie with the strongest baseline on OpenQASM. It also leads on real-world Bugs4Q-Robust faults (72.4% vs. 62.1% for the next-best method, and 21 vs. 18 of 29 tasks), and its advantage over direct repair persists across four underlying LLMs. Ablation results further demonstrate the contribution of quantum-semantic evidence, whose removal reduces repair success by 7.40 percentage points. Code and benchmark artifacts are available at https://github.com/JawadKotaichh/qurepair.
