# EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG

- arXiv ID: `2612.07423v1`
- Authors: Jigyansha Jeevan Rout, Amlan Anurag
- Published: 2026-12-04
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`, `cs.IR`
- Links: [abs](http://arxiv.org/abs/2612.07423v1) | [pdf](https://arxiv.org/pdf/2612.07423v1)

## Abstract

Retrieval-augmented generation is moving onto phones and other edge devices, where the retrieval layer must fit in a small binary, run without a server, and perform well on mobile processors. We present EdgeVDB, an open-source embedded vector database written in C++17 with a single C interface used by Kotlin, Swift and Python bindings. Around an HNSW index it packages lexical (BM25) and structural ranking signals, a rule-based entity graph, an object and relation store, and device-to-device replication, in a 324 KB library. We evaluate the index on real sentence embeddings on four Android devices with processors from two vendors: a flagship (Snapdragon 8 Gen 3) and three mid-range chips. On all four, EdgeVDB is the fastest engine we tested at high recall. Over 57,638 vectors it reaches 0.994 recall@10 at a median of 0.48 ms per query on the flagship and 0.61 to 0.72 ms on the mid-range devices, which is 1.7 to 2.3 times faster than hnswlib and zvec at the same recall, 6 to 12 times faster than an exhaustive scan, and roughly two orders of magnitude faster than sqlite-vec. Two things make this possible. First, we document and quantify a pitfall in HNSW construction that mature libraries avoid but that is easy to introduce: when over-full neighbour lists are trimmed by distance alone, the long-range links kept by diversity-based selection are lost, and on tightly clustered data recall plateaus regardless of search effort. Second, we describe a low-memory incremental way to keep neighbour lists diverse, which costs one byte per node and brings build time back to that of distance-only trimming. We close with design lessons from building for mobile processors, including why quantised (int8) graph traversal does not yet pay off there.
