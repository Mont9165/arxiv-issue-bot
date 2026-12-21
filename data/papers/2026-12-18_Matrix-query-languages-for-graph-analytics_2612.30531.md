# Matrix query languages for graph analytics

- arXiv ID: `2612.30531v1`
- Authors: Ashkey Elizabeth Bince, Robert Brijder
- Published: 2026-12-18
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.30531v1) | [pdf](https://arxiv.org/pdf/2612.30531v1)

## Abstract

Data scientists often rely on operations from linear algebra to analyze large graphs. In order to provide scalable and principled data management systems that natively support linear algebra, a theory is needed that does the heavy lifting under the hood, akin to what relational algebra does for SQL in relational databases. The formal language for-MATLANG, which is an extension of a basic formal language MATLANG has been proposed as a candidate for such a theory. The expressive power of for-MATLANG is significant, mainly because the order of the rows and columns of matrices is exposed. For graph analytics, however, this order is irrelevant since queries should not depend on the ordering of the vertices used in constructing the adjacency matrix.
  We instead extend MATLANG with an order-independent looping construct that is directly inspired by Chandra's looping, and show that this language can express matrix inversion, determinant, and rank---resolving in this way a question from the literature. We next carry over the nondeterministic witness operator introduced by Vianu and Abiteboul in first-order logic to the setting of matrices. We show that this further increases the expressive power while still being both order-independent and less expressive than for-MATLANG. Finally, we provide empirical evidence that this gap in expressive power can be leveraged for query optimization, supporting in this way another conjecture from the literature.
