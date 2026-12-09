# From LLM Reasoning to Verified Behavior: Execution-Grounded Specification Induction for Compatibility Auditing

- arXiv ID: `2612.12648v1`
- Authors: Yuchen Zhang, Yuwei Liu, Yanhao Wang, Minghua Wang, Lin Huang
- Published: 2026-12-08
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.12648v1) | [pdf](https://arxiv.org/pdf/2612.12648v1)

## Abstract

Large language models (LLMs) can reason about software behavior from documentation and source code, but their conclusions are difficult to check when requirements are implicit. In compatibility auditing, test suites encode behavioral expectations in individual tests, while direct LLM auditing can report differences that the systems do not exhibit.
  We present SysAudit, an LLM-agent framework for execution-grounded specification induction and compatibility auditing. SysAudit independently infers a specification for each implementation, expressing each claim as a condition and an expected observable outcome. It generates probes to test and refine claims on the corresponding system, then aligns the supported claims under a shared schema to identify candidate differences. For each candidate, SysAudit checks that the preconditions hold on both systems and reports a divergence only if the probes reproduce the predicted difference.
  We evaluated SysAudit on all 239 system calls implemented by Asterinas, a memory-safe, Linux-compatible operating system. Across three runs, SysAudit found 18 distinct compatibility bugs that Asterinas developers confirmed. Direct LLM auditing found 12, Syzkaller found 8, and each of the three syscall test suites found at most 4. These results demonstrate that execution-grounded, falsifiable reasoning can make LLM agents more reliable for semantic analysis under implicit behavioral requirements.
