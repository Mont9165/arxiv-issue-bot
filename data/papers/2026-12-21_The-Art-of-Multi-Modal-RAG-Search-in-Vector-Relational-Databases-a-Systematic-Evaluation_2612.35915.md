# The Art of Multi-Modal RAG Search in Vector-Relational Databases: a Systematic Evaluation

- arXiv ID: `2612.35915v1`
- Authors: Suchitra Roy, Suprio Ray
- Published: 2026-12-21
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`, `cs.IR`
- Links: [abs](http://arxiv.org/abs/2612.35915v1) | [pdf](https://arxiv.org/pdf/2612.35915v1)

## Abstract

The ever-growing volumes of unstructured data, often associated with different modalities, necessitate efficient management of such data. Traditional relational databases are not well-suited for managing and querying multi-modal unstructured data. Advances in Large Language Model (LLM) have ushered in a new paradigm that enables natural language processing tasks on unstructured text. Since LLMs are susceptible to `hallucination', Retrieval Augmented Generation (RAG) guided by vector indexes has emerged as a key enabler for LLM oriented data analysis. Consequently, several specialized vector database systems have been proposed. However, maintaining different data systems for different data tasks is fraught with challenges. A unified vector-relational database can offer the best of both worlds and hence may be preferable over custom solutions. Although vector-relational databases, based on vector extensions, have been introduced recently, their functionalities and performance vary widely. Recent innovations in LLMs technology have led to Vision-Language Models (VLMs) that can incorporate visual inputs. This has opened up new possibilities for analyzing multimedia data, besides text, through multi-modal retrieval. In this paper, we present a multi-faceted and systematic experimental evaluation of VLM supported multi-modal RAG search with two open-source vector-relational databases. For our experimental analysis, we utilize an AI-assisted personalized nutrition application that we have developed, as well as a synthetic dataset with different data volumes to evaluate the scalability. Our study reveals several interesting findings and a few issues with existing systems, and it points to some future research directions.
