# Fractal: Navigating the LABS Trade-off in Branchable Databases with CXL Shared Memory

- arXiv ID: `2612.21227v1`
- Authors: Jiyu Hu, Kiran Hombal, Shreesha G. Bhat, Ramnatthan Alagappan, Aishwarya Ganesan
- Published: 2026-12-13
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.21227v1) | [pdf](https://arxiv.org/pdf/2612.21227v1)

## Abstract

AI agents increasingly explore by creating many short-lived branches of a database. Such workloads demand scalability, low access latency, and low branching latency from a branchable database. We identify the LABS trade-off among these properties and show that existing branchable databases optimize two of them and heavily sacrifice the third. We observe that CXL shared memory enables a better point in the LABS space because data in CXL memory is shared by many hosts and yet is close to every one of them. Based on this insight, we build Fractal, the first branchable database to share the data of all branches in CXL memory. Fractal addresses CXL's lack of cache coherence across hosts with branch-point coherence, a novel approach that exploits how branches share data to enforce coherence only when a branch is created, so accesses incur no coherence overhead. Fractal further uses many novel design techniques to achieve a better point in the LABS space than existing branchable databases.
