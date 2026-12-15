# NetLife: Detecting Resource Lifetime Bugs in Long-Running IoT Software

- arXiv ID: `2612.20716v1`
- Authors: Xueli Sun, Shuangxiang Kan, Weibei Fan, Zhenjiang Dong
- Published: 2026-12-13
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.20716v1) | [pdf](https://arxiv.org/pdf/2612.20716v1)

## Abstract

Long-running IoT software repeatedly exercises failure and recovery paths while managing resources drawn from bounded memory, descriptor tables, packet pools, and RTOS objects. Lifetime errors on these paths can accumulate into resource exhaustion and service unavailability. Detection at scale is difficult because IoT code is hard to build for analysis, manages resource kinds that existing analyzers do not model, and wraps resource operations in project-defined helpers. We present NetLife, a build-free resource-lifetime analyzer for C and C++ IoT software. NetLife encodes heterogeneous resource semantics in reusable contracts, infers project-level acquire, release, and ownership-sink summaries, and tracks resource obligations over control-flow graphs with failure-aware path refinement. An LLM verifier then reviews the resulting candidates to reduce false positives. Across 20 production projects, NetLife discovers 45 previously unknown lifetime bugs; 40 of these bugs have been fixed or merged, and one has been assigned a CVE identifier. Ablation results show that resource contracts and acquire/release summaries provide detection coverage, while ownership-sink summaries, path refinement, and LLM verification reduce false positives and verification cost. Runtime case studies on five of these bugs show that they can exhaust bounded resources and block recovery.
