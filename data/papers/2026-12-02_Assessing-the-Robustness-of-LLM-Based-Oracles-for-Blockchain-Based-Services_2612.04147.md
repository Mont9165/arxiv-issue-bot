# Assessing the Robustness of LLM-Based Oracles for Blockchain-Based Services

- arXiv ID: `2612.04147v1`
- Authors: Gianluca Di Paola, Alessandro Vitobello, Elisabetta Di Nitto, Giovanni Quattrocchi
- Published: 2026-12-02
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.04147v1) | [pdf](https://arxiv.org/pdf/2612.04147v1)

## Abstract

Blockchain-based services rely on oracles to incorporate external information into on-chain execution. While the literature has mainly studied human-based decentralized oracles based on voting, reputation, and truth discovery, a recent research line explores LLM-based oracles for answering complex natural-language queries. The resulting systems aggregate textual responses from different LLM-enabled nodes through semantic similarity. However, their robustness against coordinated minority attacks remains largely unexplored.
  In this paper, we evaluate C-LLM, a representative LLM-based oracle, under scenarios in which malicious nodes generate factually incorrect but semantically consistent responses. Since semantic aggregation rewards agreement rather than truth, coordinated responses may gain credibility over diverse honest outputs. Across LLM families, decoding settings, node ratios, and request types, our results show that coordinated malicious nodes can reduce service robustness and gain persistent credibility dominance. Comparison with state-of-the-art human-based oracles highlights the need for controls over response generation and verifiable inference.
