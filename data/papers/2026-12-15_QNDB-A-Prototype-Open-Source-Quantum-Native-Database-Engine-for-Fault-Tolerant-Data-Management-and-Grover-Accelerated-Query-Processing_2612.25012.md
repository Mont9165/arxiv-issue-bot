# QNDB: A Prototype Open-Source Quantum-Native Database Engine for Fault-Tolerant Data Management and Grover-Accelerated Query Processing

- arXiv ID: `2612.25012v1`
- Authors: Abhishek Panthee, Rajad Shakya
- Published: 2026-12-15
- Primary category: `cs.DB`
- Categories: `cs.DB`, `quant-ph`
- Links: [abs](http://arxiv.org/abs/2612.25012v1) | [pdf](https://arxiv.org/pdf/2612.25012v1)

## Abstract

Quantum algorithms such as Grover search and HHL offer provable asymptotic speedups over classical counterparts, yet few systems attempt to integrate these algorithms with data encoding, fault-tolerant storage, and distributed consensus into a unified database architecture. We explore this design space with QNDB, a proof-of-concept quantum-native database engine built on Google Cirq. Running entirely on a classical state-vector simulator, QNDB does not demonstrate quantum advantage but investigates whether theoretical speedups are preserved when quantum subroutines are composed end-to-end. The prototype contributes three design ideas: (1) a multi-strategy encoding layer that maps relational data to amplitude, basis-state, or QRAM representations depending on access patterns; (2) a fault-tolerant storage layer based on rotated surface codes with configurable code distances, magic state distillation, and lattice surgery; and (3) an end-to-end query pipeline in which a predicate AST is compiled directly into a Grover oracle, enabling $O(\sqrt{N})$ unstructured search. Empirical evaluation on Cirq's state-vector simulator shows that Grover search scales as $O(N^{0.63\pm0.04})$, closely tracking the theoretical $\sqrt{N}$ bound, while the classical Python linear-scan baseline scales linearly. Surface code syndrome extraction completes in 0.074 ms at code distance $d=3$, growing to 0.218 ms at $d=5$, consistent with the expected $d^2$ qubit overhead. The system passes all 591 unit tests and is released under the MIT license.
