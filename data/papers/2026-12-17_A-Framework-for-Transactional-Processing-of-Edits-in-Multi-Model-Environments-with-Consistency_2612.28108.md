# A Framework for Transactional Processing of Edits in Multi-Model Environments with Consistency

- arXiv ID: `2612.28108v1`
- Authors: Benedikt Jutz, Zenon Zacouris, Nathan Hagel, Thomas Weber, Thomas Alexander Voelk, Konstantin Nowak, Erik Burger, Tobias Düser, Maribel Acosta, Ralf Reussner
- Published: 2026-12-17
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.28108v1) | [pdf](https://arxiv.org/pdf/2612.28108v1)

## Abstract

Modern cyber-physical systems are developed using multiple models that cover different aspects and have overlapping semantics. These overlaps give rise to complex consistency relations between models, whose fulfillment is a prerequisite for constructing the modeled systems. When domain experts concurrently edit these models, conflicts between the combined user-made and consistency-preservation-induced changes must be resolved.
  In this work, we employ the concept of transactionality from databases to handle conflicts in multi-model environments with consistency preservation. Specifically, we adapt Two-Phase Locking (2PL) by defining transactions on MOF-like model structures, determining suitable lock types, and defining inverse operations to rollback any consistency-breaking transactions. We implement the deadlock-free variant of Conservative Two-Phase Locking (C2PL), which acquires all locks beforehand, and Strict Two-Phase Locking (S2PL) with deadlock handling, which supports consistency preservation as part of the transaction. We thus guarantee the correctness of applying edits with respect to atomicity, consistency preservation, and isolation.
  We implement variants of 2PL within a transaction manager for an existing framework for multi-model management. To show the feasibility of 2PL, we concurrently execute conflicting changes taken from an automotive case study, and show that they always terminate, leaving the environment in a consistent state.
