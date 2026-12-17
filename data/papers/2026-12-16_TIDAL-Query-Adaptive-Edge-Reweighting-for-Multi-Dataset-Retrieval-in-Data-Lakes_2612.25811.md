# TIDAL: Query-Adaptive Edge Reweighting for Multi-Dataset Retrieval in Data Lakes

- arXiv ID: `2612.25811v1`
- Authors: Zhengcheng Liu, Yue Zhang, Yingli Zhou, Chenhao Ma
- Published: 2026-12-16
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.25811v1) | [pdf](https://arxiv.org/pdf/2612.25811v1)

## Abstract

The rapid growth of heterogeneous data lakes has made identifying a task-relevant set of datasets for downstream analytical tasks an important data management challenge. Existing dataset search methods primarily rely on keyword matching or embedding similarity, treating datasets as independent objects and overlooking their logical dependencies. Recent structure-aware approaches exploit dataset hierarchies or graph-based connections, but their generic, static structures neither capture data-lake-specific operational and contextual relations nor adapt graph traversal to query intent. Consequently, they may miss complementary datasets or drift into irrelevant neighborhoods during multi-hop retrieval.
  To address these limitations, we present TIDAL (Task-Intent-Driven Adaptive Linking), a query-adaptive framework for multi-dataset retrieval in heterogeneous data lakes. TIDAL constructs a data-discovery-oriented graph index that represents datasets using hierarchy-enriched metadata and connects them through typed operational and contextual relations. It further introduces Query-Adaptive Edge Reweighting (QAER) to assign query-dependent relevance weights to individual typed edges using their relation types and edge-specific rationales. Starting from initially relevant datasets, TIDAL performs query-guided graph expansion to discover complementary datasets and uses both dataset semantics and retrieval provenance to produce a task-relevant final result. Across five data lake benchmarks, TIDAL achieves the best F1 and Exact Match results, with relative F1 gains of 8.6% to 47.7% over the strongest competing baseline on each benchmark.
