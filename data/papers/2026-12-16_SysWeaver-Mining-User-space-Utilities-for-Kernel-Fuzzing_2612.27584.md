# SysWeaver: Mining User-space Utilities for Kernel Fuzzing

- arXiv ID: `2612.27584v1`
- Authors: Xinqian Sun, Zijun Hu, Ziyi Guo, Meng Xu, Xinyu Xing
- Published: 2026-12-16
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.OS`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.27584v1) | [pdf](https://arxiv.org/pdf/2612.27584v1)

## Abstract

Kernel subsystems are inherently stateful, and traversing their state machines often requires well-formed syscall sequences that satisfy complex temporal and relational constraints. Although a domain-specific language (DSL) such as Syzlang can comprehensively describe individual syscalls, it is limited in expressing meaningful syscall sequences. In contrast, a fuzzing harness written in C/C++ can encode such sequences and their subtle constraints, enabling exploration of deep code paths in a kernel subsystem. But building such harnesses requires domain knowledge and manual effort. Much of the required domain knowledge, however, already exists in the userspace utilities shipped with a kernel subsystem. In this paper, we present SysWeaver, a subsystem-oriented kernel fuzzer that automatically synthesizes high-fidelity harnesses by weaving the kernel-interaction logic embedded in userspace utilities with downstream kernel code. SysWeaver extracts kernel-side manifests and performs LLM- assisted semantic slicing over userspace utilities to recover cross-interface workflows and constraints. It then uses this information to refine a reachability-first harness skeleton into mutation-friendly harnesses. We evaluate SysWeaver on diverse Linux subsystems and representative out-of-tree modules. Across targets, SysWeaver improves code coverage and bug-finding effectiveness over Syzkaller-based baselines and kernel-only harness generation, uncovering 11 previously unknown bugs.
