# Syxplain: A language-model agent system for interpretable equation discovery with symbolic regression

- arXiv ID: `2612.31030v1`
- Authors: Patrik P. Süli, Gergő Szabó, György Eigner, Nándor Fodor, Roland Hollós
- Published: 2026-12-18
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.LG`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.31030v1) | [pdf](https://arxiv.org/pdf/2612.31030v1)

## Abstract

Usually, finding a numerical relationship in tabular data means discovering the structure and the parameters of an equation at the same time, while minimising the misfit between the model and the data. Symbolic regression performs this search, but it needs expert configuration, a low error alone can favour an equation that fits for the wrong reason, and a formula is not interpretable on its own. Syxplain is an open-source web application that finds candidate equations and selects among them using the scientific context. A large language model (LLM) agent configures and steers PySR and sparse identification of nonlinear dynamics (SINDy) searches without access to known equations, and these searches only propose candidates. Numerical code fits each candidate, excludes those that conflict with the context or with the literature (retrieved by an LLM web search or supplied by the user), and ranks the rest by cross-validated error. The recommended equation is scored on a holdout, checked against a noise ceiling and known equations, and explained by an LLM with reference to the literature. The searches run locally or as jobs on a Slurm high-performance computing cluster, and users work through a web interface or a REST API. Through the Model Context Protocol (MCP) endpoint, any MCP-capable assistant or agent system can call Syxplain as a tool. Three use cases, started through this endpoint, on synthetic coating-line data, soil chemistry data and a river-temperature time series, show the Syxplain workflow.
