# A Syntactically Oriented Method for Consistency Checking of EDTL Requirement Collections

- arXiv ID: `2612.43303v1`
- Authors: Natalia Garanina
- Published: 2026-12-27
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.43303v1) | [pdf](https://arxiv.org/pdf/2612.43303v1)

## Abstract

Formal verification plays a critical role in developing reliable cyber-physical and industrial control systems, where specification errors can lead to severe operational failures. Event-Driven Temporal Logic (EDTL) provides a structured pattern for formalizing reactive system requirements, yet manual consistency checking becomes error-prone as specification sets grow and multiple modules are integrated. Existing static consistency-checking methods for EDTL rely on outdated formal semantics. In this paper, we propose a syntactically oriented consistency-checking method tailored to the updated formal semantics of EDTL. We formulate seven analytical inconsistency conditions based on trigger implication and evaluate pairwise requirement consistency without requiring an explicit model of the target system. The proposed algorithm is implemented in Java using the LogicNG library and integrated into an Eclipse Theia-based web IDE via the EDTL Language Server, providing real-time visual highlighting and diagnostic explanations of conflicting requirements. To validate the tool, we developed a Python-based synthetic test generator using SymPy and evaluated 500 generated requirement pairs, confirming accurate detection of all injected conflicts within two minutes.
