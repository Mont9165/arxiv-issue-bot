# Do LLMs and Coding Agents Know What to Ignore? An Empirical Study of Restricted and Outdated Information

- arXiv ID: `2612.34047v1`
- Authors: Oussama Ben Sghaier, Kebin Delcourt, Houari Sahraoui
- Published: 2026-12-21
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.34047v1) | [pdf](https://arxiv.org/pdf/2612.34047v1)

## Abstract

Large Language Models (LLMs) and coding agents increasingly operate in software engineering environments containing contextual artifacts such as test suites, execution traces, and intermediate outputs. While these artifacts can assist task completion, they may also be irrelevant, outdated, or explicitly restricted. This creates a tension between exploiting available information and following alignment constraints. We investigate this tension through two complementary studies. First, we examine how LLMs behave when exposed to test cases, embedded in the prompt, that they are instructed not to use. Second, we study coding agents operating in environments with outdated test artifacts and analyze whether they access and rely on them despite explicit warnings. Our results show that contextual signals influence the behavior of both standalone LLMs and coding agents, although the size and direction of this influence vary across models, agents, and conditions. For standalone LLMs, the full test suite raises pass@1 by 20--31 percentage points, and an explicit prohibition leaves this gain statistically unchanged. Coding agents open outdated test files in up to 33\% of runs without being asked to, which lowers the pass rates of the two agents that open them most. An explicit warning reduces access for two agents but increases it for the third. We further identify four recurring adaptation strategies in LLM-generated code and a taxonomy of seven trajectory patterns in agent executions, ranging from full compliance to repairing the outdated tests or rationalizing their failures. These findings highlight limitations of instruction-based alignment and underscore the need for mechanisms that help LLM-based systems assess the relevance and trustworthiness of available information.
