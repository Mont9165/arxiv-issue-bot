# Falcon: Fast, Lightweight, and Robust Cascade for Oracle-Efficient Semantic Filtering

- arXiv ID: `2611.36385v1`
- Authors: Zepeng Liu, Hai Lan, Yiming Shi, Sheng Wang, Zhifeng Bao
- Published: 2026-11-26
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2611.36385v1) | [pdf](https://arxiv.org/pdf/2611.36385v1)

## Abstract

Natural-language predicates allow users to filter documents using complex semantic criteria rather than rigid rules in structured queries, making them increasingly vital for modern data analytics. However, evaluating these predicates with a large language model on every document is prohibitively expensive. A proxy cascade reduces this cost by resolving confident documents with a cheap proxy and routing only uncertain ones to the LLM oracle. Yet, existing proxies score documents by predicate-agnostic content, waste labels under extreme selectivity, and select conservative thresholds that result in unnecessary oracle calls. We present Falcon, a semantic filter that minimizes oracle calls while certifying a target quality with high probability. Falcon transforms generic embeddings into predicate-aware semantic vectors using LLM-derived priors and a small oracle-labeled sample. This sample is drawn via an information-guided sampling that remains effective even when positives are rare. Falcon then scores each document with a lightweight multi-view proxy and selects the most aggressive cascade thresholds, whose quality is certified through an additive F1 budget. Experiments on six datasets show that Falcon reduces end-to-end latency and token cost by up to 7.3 times over existing methods while meeting the target F1.
