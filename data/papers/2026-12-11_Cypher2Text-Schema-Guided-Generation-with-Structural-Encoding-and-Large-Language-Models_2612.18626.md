# Cypher2Text: Schema-Guided Generation with Structural Encoding and Large Language Models

- arXiv ID: `2612.18626v1`
- Authors: Sriom Chakrabarti, Arijit Khan, Borun Shi, Makbule Gulcin Ozsoy
- Published: 2026-12-11
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.18626v1) | [pdf](https://arxiv.org/pdf/2612.18626v1)

## Abstract

Cypher, Neo4j's graph query language, represents directed paths, variable-length traversals, and topological constraints that differ fundamentally from SQL. Although Text2Cypher generation has received growing attention, the reverse task, Cypher2Text, translating Cypher queries into faithful natural language explanations, remains largely unexplored. We propose CSEncoder, a schema-aware retrieval-augmented framework that models Cypher's structural and directional properties. It integrates semantic embeddings, AST-based shortest-path features, Magnetic Laplacian positional encodings, and an IDF-based rarity-aware bias, combined with structure-aware contrastive fine-tuning, to retrieve structurally aligned Cypher-text exemplars. These examples are used with schema-conditioned chain-of-thought prompting under full, pruned, and no-schema settings. Using a Round-Trip evaluation protocol (Cypher $\rightarrow$ Text $\rightarrow$ Cypher), CSEncoder improves Execution Accuracy and Exact Match across benchmark datasets, demonstrating the importance of structure-aware retrieval and schema context for reliable Cypher2Text generation. Our code and data are available at https://github.com/iamsriom/KDD2027_Cypher2Text.
