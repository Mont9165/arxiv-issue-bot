# How declarative is your query language?

- arXiv ID: `2612.50641v1`
- Authors: Wolfgang Gatterbauer
- Published: 2026-12-31
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.50641v1) | [pdf](https://arxiv.org/pdf/2612.50641v1)

## Abstract

Is relational algebra declarative? A standard database textbook calls it conceptually procedural and essentially declarative in the same paragraph. What changes from one sentence to the next is the question.
  We define three meanings of declarativity and trace it through the database literature. (1) Answer declarativity concerns whether a query directly characterizes each candidate answer. (2) Evaluation declarativity concerns how much freedom the implementation has in obtaining the result. (3) The level of abstraction determines how much detail the query author can leave implicit.
  The distinction matters for a recent claim that bag semantics cannot be declarative. An optimizer may choose among many plans that produce exactly the same bag (2). But can a query specify how often a tuple qualifies as directly as classical relational calculus specifies whether it qualifies (1)? We show that it can. For the logical fragment of Abstract Relational Calculus, we extend Tarski's recursive definition of satisfaction to count how often a formula holds under an assignment. We prove that the count is positive exactly when the formula holds under the same assignment on the database with duplicates removed. Thus, at every step, the answer to how often also tells us whether.
