# Agentic Parsing: Reading CSV Files the Way Humans Do

- arXiv ID: `2612.13274v1`
- Authors: Luisa Neubauer, Robin Sternberg, Jan Kossmann, Mihail Stoian, Andreas Zimmerer, Dominik Horn, Pascal Pfeil, Varun Pandey, Johannes Thürauf, Alexander van Renen, Andreas Kipf
- Published: 2026-12-08
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.13274v1) | [pdf](https://arxiv.org/pdf/2612.13274v1)

## Abstract

CSV parsing typically works as follows: infer a dialect, identify a header, and decode records. However, real-world CSV files routinely violate the structural assumptions underlying this abstraction. Metadata blocks, hierarchical headers, schema drift, footnotes, and combinations of these errors break the CSV structure and lead to semantically incorrect tables. We therefore re-envision CSV parsing as a semantic reconstruction task: recovering the relational table implied by the evidence contained within a file. To this end, we introduce CSVStorm, a benchmark comprising 68 CSV files with realistic errors and one unpolluted control file. Unlike existing benchmarks that emphasize parser survival or partial cell overlap, CSVStorm measures exact, whole-table reconstruction against human-verified ground truths. We further explore agentic parsing with three architectures: full LLM reconstruction, file-specific parser generation, and a hybrid system that combines dialect inference and deterministic parsing with targeted LLM inspection and validation. On CSVStorm, the best hybrid parser reconstructs 84.1% of benchmark files perfectly, compared with 55.1% for the strongest conventional baseline (CleverCSV). In contrast, end-to-end generation remains prone to truncation, hallucination, and unintended modification.
