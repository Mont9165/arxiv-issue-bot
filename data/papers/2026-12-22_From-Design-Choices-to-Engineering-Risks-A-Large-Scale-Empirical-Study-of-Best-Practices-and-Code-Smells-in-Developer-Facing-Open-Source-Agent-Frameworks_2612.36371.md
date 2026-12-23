# From Design Choices to Engineering Risks: A Large-Scale Empirical Study of Best Practices and Code Smells in Developer-Facing Open-Source Agent Frameworks

- arXiv ID: `2612.36371v1`
- Authors: Yibo Zhai, Shenao Wang, Junjun Si, Yanjie Zhao, Weiguo Lin, Haoyu Wang
- Published: 2026-12-22
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.36371v1) | [pdf](https://arxiv.org/pdf/2612.36371v1)

## Abstract

The rapid development of Large Language Models (LLMs) has accelerated the adoption of LLM agents in software engineering, data analysis, information retrieval, and autonomous tasks. Popular open-source frameworks such as LangChain have become important development kits for building LLM agents. However, existing research has mainly examined LLM agents from the perspectives of safety, security, and performance, leaving limited empirical evidence on how the underlying frameworks shape agent construction practices, downstream adoption, and quality risks. To address this gap, we present a large-scale empirical study of practices and code smells in open-source LLM agent projects. We collected 116 candidate agent frameworks, identified 10 popular frameworks, and characterized them through popularity analysis, repository maintenance, and lifecycle analysis. We synthesize 14 agent-construction best practices from official documentation, API references, and public guidance, and operationalize seven into 10 observable code smell patterns. We then compare framework support and analyze 15,042 framework-project observations from 73,014 repositories, corresponding to 13,002 deduplicated reported downstream projects. Results show uneven framework support, with LangGraph achieving the highest aggregate score, followed by LangChain and CrewAI. Downstream code smells are widespread: 96.79% of reported projects contain at least one code smell, 75.33% contain at least two, and 4.38% contain four or more.
