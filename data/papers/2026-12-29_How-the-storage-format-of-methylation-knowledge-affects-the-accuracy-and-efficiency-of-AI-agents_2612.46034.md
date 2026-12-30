# How the storage format of methylation knowledge affects the accuracy and efficiency of AI agents

- arXiv ID: `2612.46034v1`
- Authors: Daanish Aleem Qureshi, Syed Asad Rizvi, Jenel Armstrong, Aakash Patel, Shiyang Zhang, Sizhuang He, Peiwen Li, Albert Higgins-Chen, David van Dijk
- Published: 2026-12-29
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.AI`, `cs.DB`, `q-bio.GN`
- Links: [abs](http://arxiv.org/abs/2612.46034v1) | [pdf](https://arxiv.org/pdf/2612.46034v1)

## Abstract

AI agents answer biological questions by querying databases and knowledge graphs, yet how the storage format of that knowledge affects their accuracy and efficiency has not been measured. In this work, we conduct a controlled study of different data storage formats for DNA methylation data, a domain which requires structured retrieval. We introduce MethylGraph, a multilayer heterogeneous knowledge graph with over 131,000 entities and 766,000 edges covering DNA methylation concepts and literature. Holding the facts fixed, we give the same agent MethylGraph or one of four other storage formats and compare accuracy and token use on MethylForms, a benchmark of 701 questions derived from existing DNA methylation databases. On ordinary questions, MethylGraph with gpt-5.6-luna as the model was as accurate as SQL (97.7% against 98.3%, 95% CI for the difference -1.7 to 0.5) and used 32% fewer tokens. On long-path questions spanning many relation types, MethylGraph was more accurate than SQL by 52.3% (100% against 47.7%, 95% CI 42.4 to 62.1) and used 83% fewer tokens, showing that graph traversal outperforms SQL on these questions. The open-weight Qwen3.8-27B was also more accurate with MethylGraph on these questions. We will release MethylForms and supporting code.
