# A Workforce Agent for Labor Market Question and Answering

- arXiv ID: `2612.19497v1`
- Authors: Raghav Gupta, Mohan Reddy, Yuri Yerastov
- Published: 2026-12-11
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.CL`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.19497v1) | [pdf](https://arxiv.org/pdf/2612.19497v1)

## Abstract

The global labor market is in constant flux, driven by technological advancement, demographic change, and evolving skill dynamics. These shifts intensify the complexity of workforce analysis, as organizations seek to answer nuanced, multi-step questions concerning hiring bottlenecks, competitive signals, emerging skill needs, and organizational redesign. Yet today's analytics remain dominated by fixed dashboards and coarse supply-demand views; they rarely handle open-ended queries or produce decision-ready answers with reproducible provenance. We introduce Ishara, a novel agentic system for workforce and labor-market question answering. Ishara connects to a large-scale, governed data lake of job postings, resumes, and company metadata, augmented by specialized workforce tools. It interprets natural-language questions, decomposes them into executable analytical plans, invokes labor market tools, generates Text2SQL, and applies structural guardrails through a SQL-to-AST pipeline to ensure consistency across standardized organizational taxonomies and the safe querying of databases. The results are synthesized into dynamic, interactive visualizations and narrative reports grounded in traceable empirical data. We detail the system architecture and key engineering decisions underpinning its design, positioning Ishara to catalyze the next generation of autonomous, data-driven workforce intelligence systems.
