# LeanDB: Verifying Synthesized Query Engines With Lean

- arXiv ID: `2612.44661v1`
- Authors: Alexandru Oltean, Mihail Stoian, Cristian Rusu, Andreas Kipf
- Published: 2026-12-28
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.LO`
- Links: [abs](http://arxiv.org/abs/2612.44661v1) | [pdf](https://arxiv.org/pdf/2612.44661v1)

## Abstract

Recent work uses LLMs to synthesize query engines for SQL workloads, with substantial speedups over general-purpose query engines like DuckDB and Umbra. The question of their correctness with respect to a formal semantics of relational calculus has been less explored. We present ongoing work to formally verify the correctness of LLM-generated database query engines in Lean. We formalize a relational calculus as a first-order query language over finite domains and use its semantics as a declarative specification of SQL query behavior. Our generated engine code is written in Rust, and we make use of Aeneas to perform functional extraction of Rust into monadic Lean programs. By introducing an abstraction relation between Rust's representation of the database and first-order models, we are able to employ Aeneas' WP-style calculus to prove refinement between (i) the extracted Rust code and (ii) its first-order declarative spec. Preliminary results indicate that agentic tools make the automation of these Lean proofs feasible. The resulting pipeline amounts to a form of translation-validation of Rust: for the fragment of SQL that we target, we obtain Rust-level proofs of functional correctness, which further imply termination and panic freedom.
