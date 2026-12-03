# TimeVault: A B+ Tree with RCU-based Multi-Versioning

- arXiv ID: `2611.41404v1`
- Authors: Constantin Pestka, Marcus Paradies
- Published: 2026-11-30
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2611.41404v1) | [pdf](https://arxiv.org/pdf/2611.41404v1)

## Abstract

As CPU core counts grow, concurrent indexes require synchronization that scales efficiently. In pursuit of scalability, some indexes have adopted Read-Copy-Update (RCU). And while RCU is indeed highly scalable, especially in read-heavy scenarios, RCU's potential extends beyond efficient synchronization. RCU implementations internally create and manage multiple versions of the protected data for synchronization purposes, but do not expose access to older versions to the user. At the same time, MVCC requires multi-version capabilities, such as access to older versions, which DBMSs typically implement separately on top of the used indexes. We present TimeVault, an RCU-based B+ tree that fuses both multi-versioning systems into one dual-purpose system. To this end, we extend traditional QSBR-RCU to Multi-Version RCU, which enables support for atomic range queries and time-travel queries. We further devise Speculative Traversal Locking, a novel, highly efficient locking scheme based on the existence guarantees provided by RCU. In workloads including writes or range queries, TimeVault achieves on average 2-4x and up to 160x higher throughput and up to three orders of magnitude lower tail latency than state-of-the-art indexes.
