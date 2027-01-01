# Can We Catch Silent Handoff Failures in Agent Teams Before Code Exists? A Metamorphic Testing Approach

- arXiv ID: `2612.51150v1`
- Authors: Ruiyang Huang, Chenxi Wang, Lei Wei, Fengrui Liu, Haoyu Wang, Junxiang Wu, Tinghe Zhang, Yifan Wu, Ying Li
- Published: 2026-12-31
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.MA`
- Links: [abs](http://arxiv.org/abs/2612.51150v1) | [pdf](https://arxiv.org/pdf/2612.51150v1)

## Abstract

With the rapid development of multi-agent systems (MAS) powered by large language models (LLMs), autonomous agent teams are increasingly deployed for automated software development and data integration, in which specialized agent roles collaborate by handing off intermediate interfaces, schema mappings, and module designs before writing code. However, because downstream stages depend directly on these handoffs, subtle errors can cascade into runnable code that silently corrupts output data or breaks dependent modules. Catching such failures early is therefore essential, yet challenging because intermediate stages lack test oracles, completeness checks miss silent swaps while name checks flag harmless renamings, and retrying a prompt often repeats the same error. To address these challenges, we observe that although internal aliases and item order may vary, a reliable agent should preserve each output's source or reachable modules under equivalent rewrites. Motivated by this insight, we propose GraphMeta, a metamorphic testing framework that queries the same agent on equivalent handoff versions, checks whether every output traces to the same origin, and turns disagreements into prioritized developer examples or safe automatic fixes. Evaluated on GraphMetaBench, GraphMeta predicts 51 of 152 later SQL failures on MaDI-Bench versus eight for repeats, more than triples fixes from 39.90 to 142.75 at 10% inspection, and finds 46 more faulty Python modules than direct link checks. Overall, by extending metamorphic testing to internal agent handoffs, our work successfully catches silent failures before code exists. Our code and benchmark are available at Data Availability.
