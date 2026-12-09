# Let Code Measure, Let the LLM Explain: Answering Kernel Trace Questions with TraceAssist

- arXiv ID: `2612.12143v1`
- Authors: Sneh Patel, Yuvraj Sehgal, Mahsa Panahandeh, Francois Tetreault, Naser Ezzati-Jivan
- Published: 2026-12-07
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`, `cs.PF`
- Links: [abs](http://arxiv.org/abs/2612.12143v1) | [pdf](https://arxiv.org/pdf/2612.12143v1)

## Abstract

Engineers at Ciena diagnose slow and stuck programs from Linux kernel traces. Reading a trace takes expertise, and a trace is far too large and too interleaved for a large language model (LLM) to read: a model that sees only part of it declines to answer or reports a problem that is not there, and a false alarm costs an engineer hours. We present TraceAssist, an assistant inside Trace Compass in which code measures and the LLM explains. Analyzers compute measured findings from the whole trace; the LLM makes only small decisions that code checks, writes the answer from the findings alone, and opens the Trace Compass views that show the evidence. To measure false alarms as well as answers, we built TraceSymptoms, a benchmark of nine fault-switch programs whose 56 traces come with answer keys written by the programs themselves, and whose questions are asked of traces with and without each symptom. TraceAssist's verdicts reach a balanced accuracy of 0.93, stable across three runs, against 0.58-0.69 for baselines in which an LLM reads trace text or TMLL's analyses. A coding agent with the same answering model and a shell over the whole trace finds nearly as many problems (recall 0.91 against 0.93), but raises nearly five times as many false alarms, most of them on the everyday wording of the questions, and takes 13 times as long per answer.
