# RYA: Doubly Oblivious Distributed Data Analytics

- arXiv ID: `2612.29679v1`
- Authors: Xiaoqi Liu, Xiaoguang Wang, Anrin Chakraborti
- Published: 2026-12-17
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.DB`, `cs.DC`
- Links: [abs](http://arxiv.org/abs/2612.29679v1) | [pdf](https://arxiv.org/pdf/2612.29679v1)

## Abstract

Distributed data analytics over large databases is often outsourced to cloud services for scalability. When the cloud provider is untrusted, data analytics tasks are typically executed within trusted execution environments (TEEs) to preserve confidentiality. However, TEEs do not eliminate side-channel leakage, and sensitive information can still be inferred from observable network communication, memory access patterns, and timing behavior.
  We present RYA, a framework for oblivious distributed data analytics on TEE-enabled platforms. RYA is built on novel doubly oblivious algorithms that preserve confidentiality against an adversary observing memory access patterns, network communication, and timing behavior. These algorithms are asymptotically optimal, cache efficient, and support thread-level parallelism. We integrate RYA with Apache Spark and evaluate it on a standard TEE platform. RYA scales gracefully to large datasets containing up to 1 billion records and only incurs a 1.3-2.6x overhead compared to an insecure baseline that leaks information through memory access patterns and timing behavior. RYA outperforms the state-of-the-art designs with similar security guarantees with faster computation times and lower communication volumes, while also supporting a richer set of functionalities for non-associative workloads.
