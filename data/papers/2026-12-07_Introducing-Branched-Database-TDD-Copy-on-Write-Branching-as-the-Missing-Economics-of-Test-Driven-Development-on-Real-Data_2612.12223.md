# Introducing Branched-Database TDD: Copy-on-Write Branching as the Missing Economics of Test-Driven Development on Real Data

- arXiv ID: `2612.12223v1`
- Authors: Kevin Hartman, Pramod Sadalage, Surya Sai Turaga
- Published: 2026-12-07
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.12223v1) | [pdf](https://arxiv.org/pdf/2612.12223v1)

## Abstract

For more than two decades, test-driven development has kept the real database out of its fast feedback loop: the red/green/refactor cycle runs against mocks, in-memory fakes, or synthetic seed data, trading data fidelity for speed and treating that tradeoff as unavoidable. Copy-on-write (CoW) database branching removes the constraint, making an isolated, disposable branch of a real, production-shaped database available for every cycle at near-zero cost, independent of data size. We introduce Branched-Database TDD (BDTDD): running the entire cycle against such a branch, shifting data-dependent testing left into the fast inner loop. We characterize it by four defining elements, distinguish it from two decades of prior art (none of which unifies all four), and support the claim of improvement with two lines of evidence: a benchmark of per-cycle setup cost, and a taxonomy of data-dependent defects that mocks and synthetic seeds cannot catch. Developer productivity we leave to a pre-registered experiment. The scope is the operational (online transaction processing, OLTP) database of a transactional application.
