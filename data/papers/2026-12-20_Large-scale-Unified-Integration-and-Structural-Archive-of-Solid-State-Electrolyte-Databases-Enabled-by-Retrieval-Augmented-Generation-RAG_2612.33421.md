# Large-scale Unified Integration and Structural Archive of Solid-State Electrolyte Databases Enabled by Retrieval-Augmented Generation (RAG)

- arXiv ID: `2612.33421v1`
- Authors: Igor Gabriel Ito Iwakiri, Luana P. Queiroz, Rafael Bessa Loureiro, Nuno M. Delgado, Amaro G. Barreto, Erick Giovani Sperandio Nascimento, Idelfonso B. R. Nogueira
- Published: 2026-12-20
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cond-mat.mtrl-sci`, `cs.IR`, `cs.LG`
- Links: [abs](http://arxiv.org/abs/2612.33421v1) | [pdf](https://arxiv.org/pdf/2612.33421v1)

## Abstract

The development of solid-state electrolytes (SSEs) is increasingly driven by data-centric screening and machine-learning approaches, yet the experimental conductivity record remains difficult to reuse at scale because it is fragmented and often not machine-linkable to a specific crystal structure. Generalist databases such as the Materials Project (MP) provide curated structures and computed descriptors, but typically lack experimentally measured ionic conductivities. Conversely, specialist SSE datasets curate conductivity measurements but frequently provide only coarse or inconsistent structural descriptors (e.g. family labels, space group), leaving it ambiguous which polymorph a reported conductivity pertains to.
  We address this bottleneck by harmonizing three open experimental SSE conductivity datasets against MP, creating a merged corpus in which each retained conductivity measurement is linked to a unique MP identifier and annotated with a tiered, transparent confidence label. The resulting dataset comprises 3106 measurements mapped onto 303 distinct MP entries. Of these, 554 entries fall into high-confidence tiers (T1-T3), while a broader set of lower-confidence matches (T4) is retained to preserve chemical coverage.
  A statistical analysis shows that the structure-assigned subset is dominated by oxide and sulfide families central to contemporary SSE research, reproduces expected conductivity trends across structural families, and quantifies key limitations. Finally, we demonstrate a retrieval-augmented query interface combining semantic search with deterministic ranking to explore the conductivity landscape in a numerically grounded manner. Overall, we deliver a reusable, structure-anchored SSE conductivity dataset and a generalizable blueprint for converting experimentally reported properties into interoperable, machine-readable links to large-scale materials repositories.
