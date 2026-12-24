# Farsight: A Database-Native Framework for LLM-Backed Query Processing

- arXiv ID: `2612.38503v1`
- Authors: Ashwin Gerard Colaco, Sarvesh Pandey, Vishal Chakraborty, Sharad Mehrotra
- Published: 2026-12-23
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.38503v1) | [pdf](https://arxiv.org/pdf/2612.38503v1)

## Abstract

Large language and vision models now let analysts pose cross-media queries over relational data such as "list the distinct outcomes across a corpus of dialogues", "join reviews of opposite sentiment", or "flag pricey products whose photo shows a defect". Existing systems contribute two things at once: a language of semantic operators (sem_filter, sem_map, sem_join) for asking such questions, and a custom engine that runs them cheaply. We keep the operators but change the engine. Each operator's output becomes a virtual column, declared in one statement with a domain and an enrichment function; its entries, or cells, are filled on demand by an LLM, an ML model, or an external API, and the analyst's query is plain SQL. Farsight realizes this as middleware over an unmodified SQL engine. For every virtual column a query references, it synthesizes a probe query, ordinary SQL that the database's own optimizer plans and runs, returning the cells whose value can still change the answer; it enriches them in an iterative loop and re-probes until none remain. Relational structure often settles an answer while leaving most cells uncomputed, e.g., a DISTINCT over 361,822 dialogues resolves in 192 model calls. Farsight is lossless: as long as every model output lies in its column's declared domain, the answer is identical to running the model on every cell the query touches, at a fraction of the calls. Enriched cells persist as ordinary data, so later queries reuse them.
