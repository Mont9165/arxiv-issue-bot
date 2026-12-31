# Semantic Conflicts in Web Forms: Robustness Testing for Data-Minimizing Web Agents

- arXiv ID: `2612.47558v1`
- Authors: Tao Li, Jiaxing Xu, Chenhui Cui, Xiarun Chen, Rubing Huang, Dave Towey, Zhaoxin Fan, Wenjun Wu, Tsong Yueh Chen
- Published: 2026-12-30
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.47558v1) | [pdf](https://arxiv.org/pdf/2612.47558v1)

## Abstract

Web agents rely on web-form semantics to determine what personal information to disclose. However, whether data minimization remains robust under conflicts between user-facing and machine-readable or accessibility semantics remains underexplored. We evaluate 1,500 candidate semantic conflicts from Common Crawl with matched controls across six agent configurations. Conflicts increased the wrong-attribute disclosure rate (WADR) by 23.3 and 22.1 percentage points for two DOM-based configurations, but had limited effects on the remaining configurations. Accounting for expert-approved alternative attributes attenuated these increases, while bounds across all audited pairs included zero. Experiments across 16 controlled conditions revealed that conflict effects depended on semantic observability, with an ARIA conflict increasing WADR by 97.3 percentage points in an accessibility-tree-based configuration. We introduce SemGuard, a semantic-conflict-aware robustness-testing approach that exposed 887 failed test executions compared with 418 for the strongest baseline under the same test budget, although the baseline exposed greater failure diversity. Fixed mutation assignment showed no significant advantage over random assignment. Prioritizing the task and user-facing field purpose reduced WADR from 9.3% to 1.0% and improved task success from 89.9% to 98.2% in a screenshot-plus-accessibility-tree configuration. Overall, semantic conflict effects were representation-dependent and varied with the conflicting information available to agents.
