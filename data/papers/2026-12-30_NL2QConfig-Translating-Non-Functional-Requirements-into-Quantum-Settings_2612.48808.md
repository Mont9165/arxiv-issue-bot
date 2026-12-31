# NL2QConfig: Translating Non-Functional Requirements into Quantum Settings

- arXiv ID: `2612.48808v1`
- Authors: Joseph Bronyah, Nasir Eisty
- Published: 2026-12-30
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.48808v1) | [pdf](https://arxiv.org/pdf/2612.48808v1)

## Abstract

Quantum programs can execute successfully yet consume unnecessary resources or deliver insufficient sampling precision. As large language models (LLMs) increasingly assist quantum software development, can they translate human priorities into appropriate execution settings? We introduce NL2QConfig, a framework connecting natural-language non-functional requirements to measurement shots and transpiler optimization levels through semantic scoring and paired circuit evaluation. We evaluate seven LLMs and a keyword heuristic across 540 synthetic and 18 repository-grounded reconstructed stories. Although LLMs achieve semantic pass rates of 58.9\%--69.8\% on synthetic stories, compared with 40.0\% for the heuristic, a configuration that ignores requirements achieves 70.0\% under the primary rubric, exposing the limitations of semantic scoring. Execution-grounded evaluation reveals consequences hidden by these scores: failed speed/cost translations consume a median of 77.4 times the reference modeled QPU time, while failed accuracy-focused translations appear cheaper at the expense of sampling precision. Counterfactual analysis further disentangles the contributions of shot budgets and compiler optimization. Although bounded by curated references and small proxy circuits, our findings demonstrate why trustworthy AI-assisted quantum configuration requires evaluating operational consequences rather than relying on semantic agreement alone.
