# A Semantic Taxonomy of Code-Comment Inconsistencies in Smart Contracts

- arXiv ID: `2612.28332v1`
- Authors: Ermanno Francesco Sannini, Francesco Salzano, Fiorella Zampetti, Simone Scalabrino, Rocco Oliveto, Remo Pareschi, Corrado Aaron Visaggio, Andrea Di Sorbo
- Published: 2026-12-17
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.28332v1) | [pdf](https://arxiv.org/pdf/2612.28332v1)

## Abstract

In immutable blockchain environments, accurate smart contract documentation is as critical as flawless code. Code-Comment Inconsistencies (CCIs) create dangerous blind spots, driving developer misunderstanding and potentially masking hidden vulnerabilities. However, existing CCI taxonomies focus on traditional software, documentation compliance, or self-admitted technical debt, while smart contract detection tools mostly target header comments, leaving semantic mismatches in inline comments largely unexplored. To address this gap, we present an empirical study of Solidity CCIs, \textit{i.e.,} instances where comments induce erroneous mental models of the executable code. Through an open card sorting procedure on a sample of function-comment pairs from active Ethereum contracts, and a further sample used to check theoretical saturation, we derived a domain-specific CCI taxonomy organized into four dimensions, 10 categories, and 14 sub-categories. The taxonomy applies to both header and inline comments, which exhibit different distributions of inconsistencies. We compared the taxonomy against five existing taxonomies, and qualitatively assessed its clarity, usefulness, and expressiveness through a survey with 16 smart contract practitioners and researchers, also collecting the negative effects they associate with each category and analyzing the role of their experience. Our results provide an empirical foundation for semantic-aware CCI detection tools in smart contracts.
