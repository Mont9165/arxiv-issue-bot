# VISTA: Verifiable Index Synthesis for Trusted ANN

- arXiv ID: `2612.03847v1`
- Authors: Zipeng Qiu, Chenyue Li, Fengmei Jin, Binhang Yuan
- Published: 2026-12-02
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.03847v1) | [pdf](https://arxiv.org/pdf/2612.03847v1)

## Abstract

Zero-knowledge (ZK) proofs can be used by a vector-search service to verify approximate nearest-neighbor (ANN) search over a committed index without revealing private vectors. However, these query proofs do not verify how the index was constructed: a provider can omit records and still pass every subsequent query proof. To address this gap, we present VISTA, Verifiable Index Synthesis for Trusted ANN, which enables a client to verify that a random projection forest (RPF) was faithfully constructed from a committed raw database without accessing the data or rebuilding the index. Rather than verifying construction step by step, VISTA directly verifies the resulting index by organizing the RPF into fixed-capacity buckets: bucket proofs verify each record's splitting constraints, while order-independent record summaries verify that each tree holds exactly the committed records. For subsequent queries, VISTA reuses the resulting construction certificate to verify routing and candidate reranking, linking search results back to the committed database. On SIFT1M and GIST1M, our Plonky2 prototype keeps per-proof memory within server RAM, scales parallel proving by up to 6.8x, and keeps query proofs under 10 MiB with 0.13-2.7 s verification. Routing via public PCA further lifts GIST recall, while folding its linear map into the record summary cuts construction proving work by up to 57%.
