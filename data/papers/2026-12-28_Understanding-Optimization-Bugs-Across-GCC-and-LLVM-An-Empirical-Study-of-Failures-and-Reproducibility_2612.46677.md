# Understanding Optimization Bugs Across GCC and LLVM: An Empirical Study of Failures and Reproducibility

- arXiv ID: `2612.46677v1`
- Authors: Abdullah Al Noman, Jace Yarborough, Mengfei Ren, Hailong Jiang, Sihong He, Xinda Wang
- Published: 2026-12-28
- Primary category: `cs.PL`
- Categories: `cs.PL`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.46677v1) | [pdf](https://arxiv.org/pdf/2612.46677v1)

## Abstract

Modern compilers rely on increasingly complex optimization pipelines to improve program performance while preserving program semantics. When these optimizations fail, they can cause subtle miscompilations, crashes, and other incorrect behaviors. Although prior compiler testing research has detected many optimization bugs, the available evidence remains fragmented between individual studies and compiler repositories. This fragmentation limits our understanding of how such bugs manifest across compiler infrastructures, what artifacts are preserved for subsequent analysis, and whether historical failures can be reliably reproduced.
  In this paper, we present an empirical cross-compiler study of optimization bugs in GCC and LLVM. Our goal is to establish a systematic empirical foundation for understanding these failures and improving future optimization-oriented compiler testing. We systematically collect bugs reported by previous compiler testing studies, map them to the corresponding compiler repository records, and analyze 196 GCC and 296 LLVM optimization bugs. Our results show both shared patterns and substantial differences between compilers. Wrong code is the most frequent failure type in both compilers, while bug concentration differs across compiler components and optimization passes. Artifact support differs even more strongly. Only 32.7% of GCC bugs preserve an original Proof-of-Concept (PoC), whereas every valid LLVM case does, with LLVM artifacts spanning source code and intermediate representation. For all 132 GCC bugs without an original PoC, our AI-assisted procedure generated standalone PoCs that were subsequently validated against the reported failures. These findings provide empirical evidence for designing optimization-oriented testing and preserving reusable compiler bug artifacts.
