# Managing Per-Thread State in C++ Across Threading APIs and Implementations: An Experimental Study and Guidelines

- arXiv ID: `2612.30482v1`
- Authors: Daniel Langr
- Published: 2026-12-18
- Primary category: `cs.DC`
- Categories: `cs.DC`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.30482v1) | [pdf](https://arxiv.org/pdf/2612.30482v1)

## Abstract

Libraries used by multithreaded programs often keep per-thread state in threads created by the program. Whether such state is managed correctly depends on the mechanism for thread-local data, the threading API and its implementation, the form of the library, and how threads are reused and ended. We study this configuration space experimentally for C++ on Linux, with OpenMP in three implementations, C++ threads, POSIX threads, and oneTBB. Based on the findings, we derive guidelines for developers of libraries and programs on managing per-thread state both correctly and efficiently. Their purpose is safer multithreaded software in the future: libraries and programs that follow them can be combined regardless of how their threads are created. The recommended design needs no per-thread calls by the program, only standard C++, and a few nanoseconds per access. To be effective in practice, the guidelines are also provided as instruction files and skills for AI coding agents. In an evaluation with two large language models, they made an agent produce code that passed all checks of the study more often, at 1.2 to 2.3 times as many tokens.
