# Facts, Guidance, Execution: What an LLM Needs to Find Behavioral Inconsistencies in State Machine

- arXiv ID: `2612.21953v1`
- Authors: Shaoang Zhang, Ji Wu, Jiuhui Ding
- Published: 2026-12-14
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.21953v1) | [pdf](https://arxiv.org/pdf/2612.21953v1)

## Abstract

Engineers construct state machine models from textual business descriptions. Unclear descriptions or misunderstandings may cause inconsistencies between a model and its description. Some inconsistencies involve cross-transition behavior and are therefore difficult for a large language model (LLM) to detect by directly comparing the model with its description. We propose iFAGE (inconsistency uncovering with FActs, Guidance, and Execution), an agent harness that supports LLMs in discovering behavioral inconsistencies in state machines through facts, guidance, and execution. Through model analysis, iFAGE provides the LLM with explicit facts about states, transitions, and path relations. It then guides the LLM with rules for generating structural and behavioral candidates separately and uses the results of applicable checks to support semantic review and report selection. Based on the publicly available data set, we evaluate iFAGE using four LLMs on 54 description-state machine pairs. Compared with the baseline of direct discovery by the same LLM, iFAGE increases the overall recall by 19.08-21.15% on all four LLMs, the L2 recall by 24.79-42.74%, and precision by 7.02-25.55% on three of them. The ablation experiments show that facts enable LLMs to propose candidates involving cross-transition relations, guidance keeps local-relation issues from being lost and intercepts incorrect statements about the model, and execution feedback filters out reports with a higher error rate.
