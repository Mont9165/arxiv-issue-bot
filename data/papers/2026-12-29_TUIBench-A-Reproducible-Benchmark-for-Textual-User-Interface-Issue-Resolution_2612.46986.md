# TUIBench: A Reproducible Benchmark for Textual User Interface Issue Resolution

- arXiv ID: `2612.46986v1`
- Authors: Fulun Ye, Jiongchi Yu, Kai Huang, Xiao Peng, Haoran Wang, Zhaoxuan Li, Zhipeng Liu, Ziming Zhao
- Published: 2026-12-29
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.46986v1) | [pdf](https://arxiv.org/pdf/2612.46986v1)

## Abstract

Textual user interfaces (TUIs) have become an increasingly important interaction layer in modern developer workflows, especially as large language model (LLM)-based coding agents operate through terminal-native interfaces. Yet TUI reliability remains underexplored. Unlike conventional command-line interfaces (CLIs) and graphical user interfaces (GUIs), TUIs are governed by terminal-mediated interaction state, including rendering behavior and session context. Their output and control share one byte stream that the terminal renders as a cell grid, so observing a TUI failure requires replaying input and inspecting or emulating the full rendered terminal screen grid.
  To bridge this gap, we present TUIBench, a reproducible benchmark for understanding and evaluating real-world TUI issue resolution. TUIBench contains 110 validated issue-resolution instances collected from real TUI bug reports across 11 actively maintained, test-backed open-source TUI projects, each paired with its developer fix and hidden verifier tests. Based on TUIBench, we conduct an empirical characterization of TUI bugs and derive a taxonomy covering 15 user-observable symptoms and 10 underlying root causes, which two independent coders applied consistently with high inter-rater agreement.
  We run eight model-scaffold configurations three times each. The best configuration resolves only 39.4% of the instances on average, and 41 instances are never resolved. Agents rarely run the TUI in a terminal, and many failed repairs address the symptom rather than the fault. TUIBench's verifiers check the UI model and the rendered frame rather than a live terminal. These results position TUIBench as a benchmark for developing repair techniques and verifiers that account for terminal-mediated interaction and full screen-level rendering behavior.
