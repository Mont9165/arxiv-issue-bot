# Efficient Datalog Processing in Recursive SQL

- arXiv ID: `2612.37274v1`
- Authors: Amir Shaikhha, Anna Herlihy, Hung Ngo
- Published: 2026-12-22
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.PL`
- Links: [abs](http://arxiv.org/abs/2612.37274v1) | [pdf](https://arxiv.org/pdf/2612.37274v1)

## Abstract

Datalog's concise, rule-based syntax makes it a natural fit for fixed-point problems such as graph analytics and static program analysis. SQL also offers fixed-point evaluation, without the concise syntax but with the advantage of decades of query optimization that make evaluation efficient in practice. Yet advanced analyses require advanced forms of recursion: points-to analysis, context-free language reachability, and ontology reasoning rely on non-linear recursion, where a recursive relation is joined with itself, and on mutual recursion, where several relations are defined in terms of each other. Most SQL engines reject mutually-recursive queries and evaluate the recursive step against a working table with only the delta, tuples derived in the previous iteration, which fails for non-linear queries because they require the accumulated relation that contains every tuple derived so far. Existing Datalog-to-SQL compilers therefore either stop at the linear fragment, restricting the set of analyses that can be executed, or drive the fixed point from outside the engine, hiding the full fixed-point computation from the query optimizer.
  This paper proposes SNaQL, a compiler that unlocks non-linear and mutually-recursive queries on unmodified engines by compiling Datalog with stratified negation into a single SQL query. SNaQL expands each rule into its semi-naive variant, fuses each mutually recursive group into one relation, and provides three encodings that make the accumulated relation available alongside the delta. On eight workloads of four non-linear programs, SNaQL on Umbra outperforms the state-of-the-art Datalog engine Soufflé on every workload, by geometric means of 3.83x over its default schedule, with speedups up to 18.35x. Its portable encodings run on Hyper and PostgreSQL. SNaQL thus makes relational engines competitive with dedicated Datalog engines.
