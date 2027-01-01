# STLQ++: Efficient Index Construction and Search with Topological Linkage Vector Quantization

- arXiv ID: `2612.50427v1`
- Authors: Kuizhi Liu, Xindi Ma, Xiangyu Wang, Keyong Hong, Junying Zhang, Qi Jiang, Chen Gong, Jianfeng Ma
- Published: 2026-12-31
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.IR`
- Links: [abs](http://arxiv.org/abs/2612.50427v1) | [pdf](https://arxiv.org/pdf/2612.50427v1)

## Abstract

Multi-codebook quantization (MCQ) is widely used for approximate nearest neighbor search, enabling compact storage and fast asymmetric distance computation (ADC). However, conventional methods encode database vectors independently, ignoring spatial redundancy among nearby vectors and limiting accuracy under constrained bit budgets. Our previous method, Spatio-Topological Linkage Quantization (STLQ), exploits such cross-vector redundancy through a compact directed forest, but incurs heavy construction costs and introduces sequential traversal dependencies during retrieval. To address these limitations, we propose STLQ++, an efficient shallow MCQ method that improves accuracy while accelerating both index construction and retrieval. For index construction, STLQ++ introduces a ranked single-deviation encoder that improves code initialization while reducing costly refinements. An alternating full-replay training pipeline further amortizes the repeated construction overhead of the directed forest. For retrieval, we design a SIMD-accelerated scanning scheme over an optimized memory layout, resolving traversal dependencies by decoupling parallel codeword scoring from sequential parent-score accumulation. Moreover, a lightweight ADC calibration reuses existing norm labels to compensate for norm distortion with no extra per-vector storage. Experiments on million- and billion-scale datasets demonstrate that STLQ++ generally achieves lower reconstruction error and favorable recall-throughput trade-offs than existing methods, while substantially reducing construction cost relative to STLQ.
