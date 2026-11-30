# Reliable Agentic Data Systems: Challenges, Principles, and a Research Agenda

- arXiv ID: `2611.36738v1`
- Authors: Xiaofei Zhang
- Published: 2026-11-27
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2611.36738v1) | [pdf](https://arxiv.org/pdf/2611.36738v1)

## Abstract

Large language model (LLM) agents increasingly query, transform, remember, and act on data. Their failures are often silent: an operation executes, its output looks plausible, and the resulting claim or action is still unsupported. We argue that reliability in an agentic data system is therefore an end-to-end systems property, not merely a property of the model. Many facts needed to judge an agent's output-which state was read, whether a result is complete, what evidence supports it, and whether its inputs have changed-originate inside the data system and should not be reconstructed by the model after the fact.
  We develop a reliability framework around obligations carried by agent answers and actions, identify root causes that explain why those obligations fail, and derive system guardrails that place checks where the relevant information exists. The resulting design principle is simple: record the conditions under which a result is valid, enforce what can be checked deterministically, preserve lineage and time for state that outlives a request, and expose uncertainty that cannot be discharged mechanically.
  This perspective leads to a research agenda around intent, composable evidence, checkable claims, freshness of derived artifacts, transactional agent actions, and independent assurance. The goal is not an infallible agent, but a data system in which unsupported claims are difficult to release silently and the remaining uncertainty is visible to whoever must act on it.
