# SWE-Fuzz: Coding Agents Are Autonomous Software Fuzzers

- arXiv ID: `2612.11350v1`
- Authors: Doha Nam, Yihan Yang, Chenyuan Yang, Lingming Zhang, Yiling Lou
- Published: 2026-12-07
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`, `cs.CR`
- Links: [abs](http://arxiv.org/abs/2612.11350v1) | [pdf](https://arxiv.org/pdf/2612.11350v1)

## Abstract

Software has become a cornerstone of modern society, making it critical to identify software bugs before they reach production systems. Fuzzing is one of the most widely adopted and powerful approaches for bug detection. While Large Language Models (LLMs) and agents have shown promising results in fuzzing, most LLM-based and agentic fuzzers still either require customized fuzzing workflows or rely on traditional AFL-style fuzzing engines as an integral component. In this paper, we ask: how do modern coding agents perform on fully autonomous software fuzzing? To this end, we build SWE-Fuzz, a simple fuzzing pipeline that leverages off-the-shelf coding agents (such as Codex CLI or Claude Code) for coverage-guided fuzzing. More specifically, given any module or program under test, SWE-Fuzz uses coding agents to autonomously explore additional code regions in successive rounds, guided by per-round coverage feedback. Once the coverage gains level off, SWE-Fuzz lets coding agents aim directly at the remaining hard-to-cover code regions in targeted sessions. We have evaluated SWE-Fuzz on key modules from 12 real-world software systems, including LLVM, GCC, PHP, SQLite, OpenSSL, and FFmpeg. The experimental results show that, surprisingly, the simple SWE-Fuzz substantially outperforms developer tests and all studied fuzzing techniques, including state-of-the-art traditional, LLM-based, and agentic ones. On whole programs with up to millions of lines of code (including GCC), SWE-Fuzz also covers 38.5% more branches than the strongest baseline, developer tests accumulated over years. Beyond coverage, our fuzzing campaign has so far found 339 previously unknown bugs, with 126 reported, 120 confirmed by the maintainers, and 96 already fixed. Our study highlights the overlooked potential of fully autonomous fuzzing with coding agents, and we hope SWE-Fuzz will inspire future work in this direction.
