# Weight-Generative Distillation for Efficient Semantic Filtering

- arXiv ID: `2612.43837v1`
- Authors: Zijie Zhao, Ryan Marcus
- Published: 2026-12-27
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`, `cs.LG`
- Links: [abs](http://arxiv.org/abs/2612.43837v1) | [pdf](https://arxiv.org/pdf/2612.43837v1)

## Abstract

Next-generation DBMSes must have the ability to process natural language semantic predicates. However, existing techniques that either evaluate an LLM on each tuple or distill a proxy model from a subset of labeled data must still pay for expensive LLM inference. We propose Weight-Generative Distillation (WGD): We train a single hypernetwork that maps natural language predicates directly to lightweight classifiers. At query time, a single forward pass of the hypernetwork generates a low-cost classifier that scans the entire collection and outputs the predictions, without requiring labeled examples or parameter updates. We evaluate WGD on 80 predicates across four corpora with an average of 11,772 documents each. WGD achieves classification accuracy comparable to that of the Transformer-based cross-encoder (87.13% vs. 87.93%) while delivering orders of magnitude higher throughput. Specifically, WGD scans 117.84M document tokens/s on an NVIDIA RTX A6000 and 28.90M on an AMD Ryzen 7 9700X, corresponding to 5,716x and 51,384x the throughput of the cross-encoder, respectively.
