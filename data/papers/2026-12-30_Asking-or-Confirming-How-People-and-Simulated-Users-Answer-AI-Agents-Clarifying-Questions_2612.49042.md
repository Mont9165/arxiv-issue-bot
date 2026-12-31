# Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions

- arXiv ID: `2612.49042v1`
- Authors: Zihan Chen, Di Zhu, Zixuan Li, Lei Nico Zheng
- Published: 2026-12-30
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.AI`, `cs.HC`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.49042v1) | [pdf](https://arxiv.org/pdf/2612.49042v1)

## Abstract

AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended. So is the agent asking or confirming? We study the answers to 21,289 such questions that agents put to more than 3,000 people in two public logs, SWE-chat and Agent Arena. Developers working with coding agents take the agent's first option in 59% of the questions. They answer something else in 31% and leave 10% open. For general users, the three shares are 33%, 46% and 21%. We then give a sample of the same questions to LLM-based user simulators. People often leave the menu: they type their own answer or give none. Developers do so in 17% of the sampled questions and general users in 34%. Three Claude models acting as the user do so in at most 4%, even when told how often people do. This accounts for most of their surplus of first options. Once on the menu, Claude Opus 5.6 takes the first option about as often as people. The assistant bias of simulated users looks like siding with the agent, but it is mostly a user who never walks away. Asked for probabilities instead of an answer, Opus predicts which option a person will take better than fixed answer rates do. When an agent asks several questions at once, people mostly leave or keep the menu for all of them. A user simulator should therefore decide about the menu first, mostly once for all questions asked together, and only then choose options. The probabilities also rank an agent's interruptions by how likely a different answer is. Skipping the lowest-ranked quarter keeps 91% (developers) and 85% (general users) of those with a different answer. Evaluations with simulated users should report two baselines that need no model: the first-option rule and fixed answer rates.
