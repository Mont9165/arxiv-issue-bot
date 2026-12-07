# Do Execution Profiles Help LLMs Optimize Code? A Controlled Study with Open-Weight Models

- arXiv ID: `2612.06881v1`
- Authors: Nafis Tahmid, Mohammad Sadat Hossain, Rifat Shahriyar
- Published: 2026-12-04
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.PF`
- Links: [abs](http://arxiv.org/abs/2612.06881v1) | [pdf](https://arxiv.org/pdf/2612.06881v1)

## Abstract

Large language models (LLMs) can optimize code by identifying inefficient operations and generating faster alternatives. Scalene, a Python performance profiler, identifies costly operations by showing where execution time is spent. We develop a benchmark and evaluation framework to examine when profiling improves optimization, including when models can revise earlier attempts using execution feedback. Six open-weight models optimize 20 Python functions with bottlenecks that are apparent or hidden in the source, and with either one principal optimization target (single-issue) or several interconnected stages (multi-issue). Across 7,200 calls, we compare independent rewrites with successive revisions, with and without profiles, using correctness tests and controlled performance measurements. Providing the original profile did not measurably improve independent rewrites. During iterative optimization, updated profiles improved speed by 1.20x for hidden bottlenecks (95% CI 1.08-1.33). Feedback increased correctness by 11 percentage points. Across all conditions, multi-issue workloads had lower correctness and smaller speedups.
