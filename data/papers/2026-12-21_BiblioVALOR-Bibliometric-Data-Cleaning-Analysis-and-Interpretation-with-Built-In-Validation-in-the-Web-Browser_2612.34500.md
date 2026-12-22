# BiblioVALOR: Bibliometric Data Cleaning, Analysis, and Interpretation with Built-In Validation in the Web Browser

- arXiv ID: `2612.34500v1`
- Authors: Anh-Duc Hoang
- Published: 2026-12-21
- Primary category: `cs.DL`
- Categories: `cs.DL`, `cs.DB`, `cs.SI`, `stat.AP`
- Links: [abs](http://arxiv.org/abs/2612.34500v1) | [pdf](https://arxiv.org/pdf/2612.34500v1)

## Abstract

Bibliometric reviews rest on many analytic choices, such as how records from several databases are merged, which keywords enter a map, and which clustering resolution and random start are used. However, the software that produces the maps and rankings rarely reports whether a result would survive a different choice. BiblioVALOR is open-source software, written in JavaScript, that runs entirely in the web browser and covers the usual workflow of science mapping: import and merging of Web of Science, Scopus, OpenAlex and other exports, performance analysis, and conceptual, intellectual and social structure. Its distinctive part is a validation module that reruns the main analyses under other random seeds, resolutions, link normalizations, occurrence thresholds, bootstrap samples and databases, measures agreement with the adjusted Rand index, normalized mutual information and Kendall rank correlation coefficient, lists contradictions between indicators, and summarizes each check with a plain flag. The software also implements a staged keyword-analysis workflow with reporting items and a weighted composite indicator for actors with a three-part sensitivity test. The analysis code has no third-party dependencies, runs unchanged in Node.js, and is covered by 152 automated tests. We describe the design and the statistical procedures, illustrate them on an open sample of 1,834 OpenAlex records, and compare the results with bibliometrix and VOSviewer.
