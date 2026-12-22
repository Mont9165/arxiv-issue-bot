# Broken Promises: Agent Abuse in the ERC-8004 Ecosystem

- arXiv ID: `2612.34920v1`
- Authors: Chong Chen, Shuohan Wu, Yuhan Jin, Yi Sun, Xiaohu Yang, Jiachi Chen
- Published: 2026-12-21
- Primary category: `cs.MA`
- Categories: `cs.MA`, `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.34920v1) | [pdf](https://arxiv.org/pdf/2612.34920v1)

## Abstract

Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed ERC-8004 protocol allows agents to publish on-chain identities and reputation records. However, ERC-8004 also introduces new security risks when registry information does not match actual agent behavior. Registered agents may be unavailable, misleading, or inconsistent with their advertised capabilities, thereby undermining trustworthy agent discovery and delegation. To better understand these risks, we characterize the lifecycle of ERC-8004 agents, spanning identity, descriptor, declaration, endpoint, and evolution. Using this model, we identify five classes of abuse and examine how ERC-8004 agents behave in real-world interactions. We implement AgentVet, an automated auditing tool that identifies abuse by analyzing agent registrations, metadata, endpoints, and historical changes. It also interacts with deployed agents to detect service failures. AgentVet achieves an overall precision of 97.95%. We apply AgentVet to 143,013 ERC-8004 agents on Ethereum, BNB Smart Chain, and Base. We find that 135,580 agents (94.80%) cannot provide any meaningful service, indicating that most registered agents are not usable in practice. Many of the remaining agents further exhibit forms of abuse such as metadata poisoning or shadow endpoints. Overall, 141,247 agents (98.77%) exhibit at least one form of abuse. We further evaluate agents that advertise A2A or MCP services. The judge marked only 5.51% of the 1,616 interaction traces as passing all four layers. These findings reveal a large gap between agent registration and real-world service availability in the ERC-8004 ecosystem.
