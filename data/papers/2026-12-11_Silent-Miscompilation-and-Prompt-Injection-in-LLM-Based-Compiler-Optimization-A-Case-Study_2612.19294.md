# Silent Miscompilation and Prompt Injection in LLM-Based Compiler Optimization: A Case Study

- arXiv ID: `2612.19294v1`
- Authors: Boyang Yi, Ningning Xu
- Published: 2026-12-11
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.19294v1) | [pdf](https://arxiv.org/pdf/2612.19294v1)

## Abstract

Large language models are increasingly used to rewrite code inside compilers, where flawed rewrites still compile while silently altering program behavior. Pairing the model with a formal checker is meant to prevent this, yet we find that checker approval does not guarantee correctness. Examining LLM-VeriOpt, an LLVM optimizer that uses Alive2 both in its training reward and as its output gate, we show that on loops, approval and correctness quietly diverge. In the system's released benchmark outputs, 46 of 65 checker-approved loop rewrites (71%) fail a deeper check, and 32 produce wrong results when run; a factorial function, for example, returns 2 instead of 6. Regenerating the rewrites reproduces this failure. In practice, the flaw is invisible: under Alive2's default loop bound, which the system keeps, these errors raise no warning, and that bound looks best on every signal visible at verification time -- yielding the most approvals, the fastest checks, and no timeouts. Deeper checking blocks every error we found, provided undecided results count as rejections, but cuts approved loop optimizations from 65 to 16 of 99, revealing how much apparent performance came from shallow checking. Prompt injection proves the smaller risk here: hidden instructions push the model to replace 13 of 75 functions with return 0, all of them loop-free, yet the checker rejects all 13. Formal approval is only as strong as the check behind it and should be tested against real program behavior, especially when the same checker also rewards the model during training.
