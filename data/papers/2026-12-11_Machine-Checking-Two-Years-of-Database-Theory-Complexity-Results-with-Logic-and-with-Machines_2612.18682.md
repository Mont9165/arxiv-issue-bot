# Machine-Checking Two Years of Database Theory Complexity Results, with Logic and with Machines

- arXiv ID: `2612.18682v1`
- Authors: Pierre Senellart, Anton Gnatenko
- Published: 2026-12-11
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.LO`
- Links: [abs](http://arxiv.org/abs/2612.18682v1) | [pdf](https://arxiv.org/pdf/2612.18682v1)

## Abstract

Hardness and completeness results are among the most common contributions of database theory papers, and their proofs are almost never machine-checked. We report an experimental study of these foundations of the field: whether such results can be machine-checked, and at what cost, for every result of two years of PODS and ICDT stated for a class that both libraries of the study define, 134 results from 36 papers. A language model formalizes each result in Lean from the published text, on its own, with no statement assumed and no human help with the proofs, in two settings: one based on descriptive complexity, where complexity classes are defined by logics and hardness by first-order reductions, and one based on Turing machines. Of these, 115 are proved in at least one setting, at a median cost of 21.42 US dollars with logic and 9.43 US dollars with machines; only 9 are out of reach in both, and 7 after a second attempt. For 10 results, the claim or its proof does not hold as published, one of them because the main theorem of its paper fails in one direction; among proved results, 11 require a correction to the published proof. Each of the 99 results proved with logic is obtained through first-order reductions, which strengthens most of the published results, stated with polynomial-time or logarithmic-space reductions. Two contributions make the study possible. The first is a Lean library for descriptive complexity, with a catalog of problems complete under first-order reductions that covers Karp's 21 problems and, for #P, counting problems under parsimonious and one-call reductions. The second is a protocol under which the formal statement remains trustworthy: a problem definition common to both settings and reviewed against the paper, a claim fixed in advance, and a proof, each checked mechanically.
