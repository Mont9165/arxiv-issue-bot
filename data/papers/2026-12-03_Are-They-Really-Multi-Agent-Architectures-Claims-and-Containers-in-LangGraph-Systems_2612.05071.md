# Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems

- arXiv ID: `2612.05071v1`
- Authors: Meriem Mastouri, Emna Ksontini, Amine Barrak
- Published: 2026-12-03
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.05071v1) | [pdf](https://arxiv.org/pdf/2612.05071v1)

## Abstract

Large language model (LLM) agents are increasingly shaping software frameworks, benchmarks, and deployment platforms. However, the distinction between workflows and agents remains inconsistent, and little is known about how multi-agent systems are actually implemented, described, and deployed. In this paper, we conduct an empirical study of 443 open-source LangGraph systems that ship deployment artifacts. We examine their source-level architectures, compare implemented architectures with repository claims, and investigate how logical agents map to container deployments. Our findings reveal substantial gaps between claims and implementations. We find that 67.3% of systems are fixed workflows or single-agent applications, while 40.7% of systems making architectural claims overstate their agent multiplicity. Two-thirds of fixed-roster multi-agent systems hide agents beyond the outer graph, and only three systems assign an agent role its own container. Moreover, multi-agent systems are substantially more likely to execute model-generated code, often without isolation. These findings help researchers develop more representative benchmarks and datasets, practitioners assess agent architectures beyond advertised claims, and tool and platform developers design analysis and deployment solutions that better reflect real-world agentic systems.
