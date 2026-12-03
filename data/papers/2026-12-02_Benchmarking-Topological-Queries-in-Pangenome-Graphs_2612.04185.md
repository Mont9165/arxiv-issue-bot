# Benchmarking Topological Queries in Pangenome Graphs

- arXiv ID: `2612.04185v1`
- Authors: Rémi Morvan, Iovka Boneva, Charles Paperman, Camille Marchet
- Published: 2026-12-02
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.04185v1) | [pdf](https://arxiv.org/pdf/2612.04185v1)

## Abstract

Pangenome graphs represent the complete genomes of multiple individuals as annotated graphs. Their nodes represent nucleotide (A, C, G, T) sequences originating from the genomes. Biological variations (e.g. substitutions, insertions, or deletions of nucleotides) manifest in these graphs as topological patterns, many of which involve paths with unbounded length. The large size of pangenome graphs calls for the use of database technology to process them, while the nature of the patterns requires expressive query languages.
  This work studies how database engines can be used to query these graphs. We identify biologically relevant patterns and express them in the most common query languages of relational and graph database engines (recursive SQL, SQL/PGQ, SPARQL, Cypher and Datalog). Additionally, we consider hybrid approaches that run graph algorithms on data stored in a database. For each technology, we discuss the schema choices that make the best use of it. Finally, we benchmark the performance of selected engines on real pangenomes of up to 40 million nodes and 2 billion nucleotides.
  While this work pinpoints the limitations of some query languages and engines we tested, our primary goal is to give the database community insight into the specific expressiveness and performance needed by the bioinformatics community.
