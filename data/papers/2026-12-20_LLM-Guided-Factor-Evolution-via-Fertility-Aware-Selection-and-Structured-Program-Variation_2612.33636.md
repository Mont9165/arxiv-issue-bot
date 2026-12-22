# LLM-Guided Factor Evolution via Fertility-Aware Selection and Structured Program Variation

- arXiv ID: `2612.33636v1`
- Authors: Ruitao Feng, Qinhong Lin, Hongwei Mo, Yukun Chen, Zhongliang Yang, Linna Zhou, Binjie Fei, Jiaqi Liu, Yu Li
- Published: 2026-12-20
- Primary category: `cs.LG`
- Categories: `cs.LG`, `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.33636v1) | [pdf](https://arxiv.org/pdf/2612.33636v1)

## Abstract

Large language models can discover alpha factors by translating financial hypotheses into executable programs and revising them under evaluation feedback. However, two fundamental limitations constrain this evolution: fitness-based parent selection ignores lineage stagnation, concentrating effort on parents whose offspring plateau, and single-implementation proposals force enumeration of alternatives that joint search could resolve. We address them with two components. Fertility-aware lineage selection combines a lineage-trajectory prior with Beta--Bernoulli estimates of offspring improvement and a recoverable reuse discount, allocating evolution to parents whose offspring improve. Joint VariantTree Search lets the language model declare code alternatives that a local optimizer resolves jointly with numerical parameters, and later generations inherit the winning program. Across 40 seed factors, the mean best IC-based score rises from 0.1377 to 0.4593, every endpoint improves, and removing either component lowers performance. In out-of-sample backtests over 2017--2024, our method attains 21.02\% annualized return on CSI300 and 6.44\% on CSI500, exceeding the strongest compared method by 3.83 and 0.88 percentage points.
