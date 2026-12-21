# Tracing Semantic Table Annotations at Scale with MammoTab 2026

- arXiv ID: `2612.31350v1`
- Authors: Marco Cremaschi
- Published: 2026-12-18
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.31350v1) | [pdf](https://arxiv.org/pdf/2612.31350v1)

## Abstract

We present MammoTab 2026 (v3.0 alpha), a dataset of 1,640,075 English Wikipedia tables for semantic table interpretation. Its annotations link 43,244,466 cells to Wikidata entities, assign classes to 1,903,853 columns and specify Wikidata properties for 524,932 ordered pairs of columns. The dataset contains 1.67 times as many tables as the 2022 edition and 1.95 times as many as the 2025 edition. Earlier editions relied on Wikipedia links spanning entire cells to identify entities. The 2026 edition also uses repeated mentions and column context to resolve unlinked or ambiguous names. Each table record includes the cell text, retained links, entity resolution decisions and direct type information. We used these records to examine whether agreement with Wikipedia and Wikidata is sufficient to establish semantic correctness. In a retrospective experiment, we masked Wikipedia links on validation pages. Using other occurrences of the same name, we predicted entities for 34.83% of eligible repeated mentions. Of these predictions, 99.94% matched the hidden entities and all coincided with direct title lookup. In a separate AI-assisted review, we judged 46 of 301 previously flagged property assignments incompatible with the roles of the columns, even though Wikidata supported each property for a majority of eligible entity pairs. MammoTab thus enables researchers to examine where annotations agree with the source data yet misrepresent the table's meaning. Estimating accuracy across the dataset requires independent human assessment.
