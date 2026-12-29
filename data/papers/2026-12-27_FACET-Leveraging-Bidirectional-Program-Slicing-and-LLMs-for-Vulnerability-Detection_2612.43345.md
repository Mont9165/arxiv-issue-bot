# FACET: Leveraging Bidirectional Program Slicing and LLMs for Vulnerability Detection

- arXiv ID: `2612.43345v1`
- Authors: Het Riteshkumar Shah, Dhruv Sharma, Arun Balaji Buduru, Pankaj Jalote
- Published: 2026-12-27
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.43345v1) | [pdf](https://arxiv.org/pdf/2612.43345v1)

## Abstract

Vulnerability detection in C/C++ code is difficult because vulnerabilities often arise from data-flow and control-flow relationships spanning multiple locations rather than individual statements. While LLMs show promise due to their ability to capture higher-level semantics, existing LLM-based approaches operate on raw function text, forcing models to implicitly infer vulnerability-relevant dependency chains within large, noisy contexts, a limitation that is especially acute on benchmarks like PrimeVul, where vulnerable and patched functions differ by only a few lines. We propose FACET (Forward-And-backward Code Embedding Transformer), a framework that explicitly models dependencies via bidirectional program slicing: backward slices capture the origins and preconditions of program state, while forward slices capture downstream effects and propagation. A fine-tuned LLM encodes both slice types, and cross-attention fuses their representations before CWE classification. We hypothesized that explicit bidirectional dependency modeling would outperform raw-text fine-tuning and retrieval-augmented baselines. We evaluate FACET on PrimeVul across five open-source LLM backbones and find that it consistently outperforms the compared methods, suggesting that the benefits of its slicing-based architecture are not specific to a particular backbone. These results demonstrate that explicit bidirectional program slicing offers a more robust strategy for vulnerability detection than relying on raw code or external retrieval context alone.
