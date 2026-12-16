# What Does a Passing Data-Quality Test Establish? A Critical Survey of Validation Oracles in Data Pipelines

- arXiv ID: `2612.23535v1`
- Authors: Ismail Gargouri, Hassan Reza, Tarek Elderini
- Published: 2026-12-15
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.23535v1) | [pdf](https://arxiv.org/pdf/2612.23535v1)

## Abstract

A data pipeline usually ends in a validation step whose result, pass or fail, is read as evidence that the data are fit for use. This article asks what a pass supports. Published incidents show passes next to unfit data, and among the 10 closest reviews, compared on six explicit criteria, none studies what a pass establishes for pipeline data. We report a structured critical review of 250 records on validating pipeline data. Screening and coding were assisted by large language models, with the first author as the single human reviewer and no inter-rater reliability statistic, so counts describe the records read and do not estimate prevalence. A framework separates the consumer requirement, the observation, the acceptance rule and the release policy; two elementary propositions show that a check cannot distinguish datasets that yield the same observation and bound the power of a randomized validator by total variation distance. A two-axis taxonomy, covering the source and authority of expected behavior and the information observed, is applied to the 126 records that could be classified; specified predicates account for 67 of them and structural relations for 10. Eight constructed witnesses in an executable artifact show six conditions under which a pass hides a violation and two under which a check rejects valid data. Of seven studies of generated or inferred validation rules, five name a comparator and two report measured false alarms on valid data.
