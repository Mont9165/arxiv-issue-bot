# From Next Steps to Destinations: Anticipating Analytical Interest in Exploratory Data Analysis

- arXiv ID: `2612.47733v1`
- Authors: David Adams, Nir Lipovetzky, Renata Borovica-Gajic
- Published: 2026-12-30
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.47733v1) | [pdf](https://arxiv.org/pdf/2612.47733v1)

## Abstract

Exploratory data analysis (EDA) is rarely aimless. Analysts usually have a goal in mind, even when they do not know exactly what it is. Yet the systems that assist EDA mostly predict an analyst's next step: the next query, action, or chart. Alternatively, they ask the analyst to label what they want. We argue that database systems should instead anticipate where an investigation is heading: its destination, the pattern, exception, or set of entities the exploration is converging on. Anticipating destinations requires four shifts in how systems support EDA. Interest should be inferred implicitly from exploration rather than elicited through feedback. Inference should be conditioned on the whole trajectory rather than the current step. Systems should recognise that analytical interest takes several forms. Finally, they should be evaluated with reproducible benchmarks that plant destinations of known kinds and measure how early each is recovered. We describe such a benchmark and use it to examine Multi-Dimensional Interestingness (MDI), a scorer that is agnostic to the query language, alongside simple history-based baselines. On controlled trajectories, history-conditioned scorers recognise a destination's context as soon as a query reveals it. They recover structural and distributional patterns within about a step of the evidence that distinguishes them. The benchmark also exposes what remains hard: compositional patterns, destinations that share a context with a competitor, and detours. We close with a research agenda on interfaces that act on predicted destinations and on studies that test whether doing so accelerates EDA.
