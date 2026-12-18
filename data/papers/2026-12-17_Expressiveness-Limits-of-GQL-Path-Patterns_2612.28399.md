# Expressiveness Limits of GQL Path Patterns

- arXiv ID: `2612.28399v1`
- Authors: Itay Schechner, Liat Peterfreund
- Published: 2026-12-17
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.28399v1) | [pdf](https://arxiv.org/pdf/2612.28399v1)

## Abstract

Path patterns are the basic building blocks of GQL, the new ISO standard for querying property graphs. As the standard evolves, it is important to understand which path properties its patterns can express and which language-design choices dictate their limits. Earlier inexpressibility results use a pumping argument for one-way patterns that traverse edges only forward and share no variables across concatenation. We extend these results to all path patterns of Core GQL over graphs with one data value per node and edge, including those with backward traversals and shared variables. We translate patterns into symbolic register automata whose registers are their variables. This yields a memory lower bound: the values that every accepting run must retain lower-bound the registers of an automaton, and hence the variables of a normal-form pattern. We also analyze what iterations can communicate through a seam. We compare concatenation that shares nothing, the boundary node as in GQL, or a node, an edge, or nothing. Every sufficiently long match splits into pieces whose shared information is limited to what their seams supply, ruling out properties that require consecutive iterations to share more than their seam. Hence, no Core GQL path pattern matches exactly the paths whose node or edge values are pairwise distinct, or whose edge values are all equal or increase. Allowing an edge at a seam expresses the latter two properties and, with equality and order tests, makes the three semantics strictly ordered; it still does not express alternating node or edge values, despite their memory being only 2. The memory lower bound applies to every extension of GQL whose patterns compile into such automata.
