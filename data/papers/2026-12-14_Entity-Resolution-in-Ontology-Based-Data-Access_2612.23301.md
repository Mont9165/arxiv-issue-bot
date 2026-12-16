# Entity Resolution in Ontology-Based Data Access

- arXiv ID: `2612.23301v1`
- Authors: Federico Scafoglieri
- Published: 2026-12-14
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.23301v1) | [pdf](https://arxiv.org/pdf/2612.23301v1)

## Abstract

In Ontology-Based Data Access (OBDA), queries over an ontology are rewritten, through mappings, into queries over the sources. The mappings also build the entities of the ontology from source values, and distinct values yield distinct entities. Hence, entity resolution (ER), the task of recognizing records that describe the same real-world individual, is limited to exact matching. In this paper, we go beyond exact matching by introducing matching mappings, which state that two entities built from the sources denote the same real-world individual, possibly based on similarity. Matched entities, however, often have conflicting values, violating functionality assertions under the classical semantics. We therefore adopt the semantics of Fagin et al. for ontologies of tgds and egds, where merged entities form equivalence classes and conflicting values are collected into sets, so that inconsistency never arises. We first show that conjunctive query answering is no longer first-order rewritable as soon as matching mappings are present, even with an empty ontology. Our main result asserts that, for linear tgds that do not interact with merges, if merges propagate acyclically, then query answering is rewritable in first-order logic with symmetric transitive closure. Thus, it is in L in data complexity, and entities can be resolved at query time in recursive SQL, without materializing the merged data. In contrast, cyclic propagation of merges can make query answering PTime-complete, even with two role functionalities. Finally, we compare matching mappings with matching rules in the ontology. In the acyclic case, pairwise rules, which depend only on the sources, can be compiled into matching mappings, whereas collective rules, which depend on other merges, in general cannot. Conversely, matching mappings can express policies that no ontology can, such as matching only records of different sources.
