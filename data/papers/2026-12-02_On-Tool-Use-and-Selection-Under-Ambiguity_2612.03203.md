# On Tool Use and Selection Under Ambiguity

- arXiv ID: `2612.03203v1`
- Authors: Charles Lovering, Adam Wiemerslage, Etha Tianze Hua, Michael Krumdick, Seth Ebner, Chris Tanner
- Published: 2026-12-02
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.03203v1) | [pdf](https://arxiv.org/pdf/2612.03203v1)

## Abstract

Large Language Models (LLMs) saturate tool-use benchmarks, and everyday use is now commonplace. However, some practical frustrations remain: For tools with sparse documentation or undocumented tacit knowledge, performance lags. We hypothesize that models fully leverage the provided tool documentation, and that gaps in performance, even in difficult environments, correspond exactly to the missing information. Using simple data-retrieval settings, we introduce tool calling tasks where critical information is removed from the tool documentation, allowing us to form expected ceilings of model performance and to quantify when automatic documentation exploration methods successfully recover this information. Supporting our hypothesis, (1) frontier LLMs perform near this ceiling at different levels of ambiguity. Against it, (2) more complex functions impair performance even when documented, and models sometimes ignore documented parameter constraints. The exploration result is mixed: (3) frontier models can recover missing documentation, but only with high reasoning effort.
