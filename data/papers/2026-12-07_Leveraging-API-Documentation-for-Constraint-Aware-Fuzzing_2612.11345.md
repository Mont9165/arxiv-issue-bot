# Leveraging API Documentation for Constraint-Aware Fuzzing

- arXiv ID: `2612.11345v1`
- Authors: Facundo Molina, José Antonio Zamudio Amaya, Alessandra Gorla, Andreas Zeller
- Published: 2026-12-07
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.11345v1) | [pdf](https://arxiv.org/pdf/2612.11345v1)

## Abstract

Testing software libraries is challenging because APIs often impose complex, informally documented input constraints that are difficult to encode and maintain. This limits grammar-based and constraint-aware fuzzing, which rely on accurate specifications.
  We present DoGFuzz, a documentation-guided approach that uses large language models (LLMs) to translate API documentation into input constraints for off-the-shelf grammar-based fuzzers. On 1,100 Python APIs from several domains, DoGFuzz generates 11.1% more valid inputs than plain grammar-based fuzzing and explores more of the valid input space than a direct LLM baseline; its constraints reach 69.3% precision and 70.7% recall. On deep-learning libraries, it raises the pass rate from 46.5% (DocTer) to 70.3%, improves the pass rate of ACETest by 11.5 percentage points, and increases code coverage. Compared with the LLM-based fuzzer Centaur, it generates valid inputs for 243-252 of 264 APIs (vs. 163) and ten times more distinct valid inputs.
  On a scalability analysis, across 2,048 APIs, DoGFuzz generates grammars for 99.8% and valid inputs for 1,010 (49.3%) without manual tuning, and exposes crashes in 25 PyTorch and TensorFlow APIs, including a previously unreported uninitialized-memory disclosure in TensorFlow, fixed upstream with our patch. These results show that LLM-based constraint extraction effectively enhances grammar-based fuzzing.
