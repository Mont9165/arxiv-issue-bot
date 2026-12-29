# Mostly Stable: On the Health and Evolution of the 28 Year Old R Ecosystem

- arXiv ID: `2612.45205v1`
- Authors: Florian Sihler, Oliver Gerstl, Thomas Schöller, Julian Schubert, Ben Hermann, Matthias Tichy
- Published: 2026-12-28
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.45205v1) | [pdf](https://arxiv.org/pdf/2612.45205v1)

## Abstract

Data analysis is an important part of modern research, supported by growing ecosystems of languages, tools, and libraries that enable researchers of all backgrounds to analyze and derive insights from data. Among these, the R ecosystem, with its Comprehensive R Archive Network (CRAN) in particular, has emerged as an integral and frequently used system for data analysis, with a unique culture of package development and curation including human review and strict quality gates. Yet, R itself is often criticized for its idiosyncratic, dynamic design that makes it difficult to analyze, while potentially endangering the reproducibility, security, and validity of the research depending on it. In this paper, we present the first large-scale semantic analysis of the evolution of all R packages on CRAN from January 1998 to April 2026 using their data-, call-, and control-flow graphs together with metadata to assess its health in terms of sustainability, quality, evolvability, and discoverability. We find R to be an ecosystem that is mostly stable, policy-driven, and unusually well-curated, growing in breadth while median package size, complexity, and call-graph depth remain flat, and feature adoption stays slow. However, there is a structural debt accumulating with dependency graphs deepening while fewer releases constrain dependencies. Breaking API changes appear undisclosed in minor and patch versions, about 53% of the packages with such a change ship no test suite, and packages cluster around a few central dependencies. The packages by just 14 maintainers account for half of all downloads, and the ecosystem is backed by only a couple of infrastructure volunteers. This leaves the ecosystem fragile, aggravated by a persistent use of security-sensitive and deprecated functions. From these results, we derive five actionable takeaways for package authors, ecosystem maintainers, and researchers.
