# $α$-Smith: Workflow-Level Fuzzing for Agent Frameworks

- arXiv ID: `2612.20320v1`
- Authors: Yifan Xiong, Hongyuan Liang, Zhenpeng Chen, Yiling Lou
- Published: 2026-12-13
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`, `cs.PL`
- Links: [abs](http://arxiv.org/abs/2612.20320v1) | [pdf](https://arxiv.org/pdf/2612.20320v1)

## Abstract

Agent applications are built on top of agent frameworks, which provide reusable APIs as building blocks. Developers typically design an agent workflow, a high-level blueprint of the application logic, and implement it as an executable agent application by composing framework APIs. Bugs in agent frameworks can thus severely compromise the reliability of agent applications. However, existing fuzzers for agent frameworks primarily target individual APIs in isolation, much like unit testing, and thus overlook bugs arising from API interactions. We propose $α$-Smith, the first workflow-level generation-based fuzzing technique for agent frameworks. Analogous to system-level testing, it generates diverse workflows and instantiates them as equivalent agent applications, thus exercising a wider range of framework API interactions. $α$-Smith introduces a unified workflow language that captures common mechanisms across heterogeneous agent frameworks. Built on this language, it employs contract-guided synthesis to efficiently generate complex yet well-formed workflows and translates them into equivalent agent applications using the framework under test. To provide a reliable test oracle, we enable differential testing by defining a reference semantics that specifies the expected execution behavior of each workflow: any deviation during the actual execution reveals a framework bug. We evaluate $α$-Smith on seven widely used agent frameworks. Compared with the best baseline, it detects 4.5 times as many bugs within a 24-hour budget per framework, with substantially higher bug detection precision (100% vs. 26%), and achieves 1.7-19.5 times the edge coverage. With further campaigns, $α$-Smith reveals 108 framework bugs in total, none of which are detected by the baselines. Among them, 89 are previously unknown, of which 44 have been confirmed and 27 have been fixed by developers.
