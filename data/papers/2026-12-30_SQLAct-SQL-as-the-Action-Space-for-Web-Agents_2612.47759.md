# SQLAct: SQL as the Action Space for Web Agents

- arXiv ID: `2612.47759v1`
- Authors: Renjie Liu, Jinkun Lin, Ding Ding, Zhuohan Gu, Jinyang Li, Michael Cafarella, Samuel Madden
- Published: 2026-12-30
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.47759v1) | [pdf](https://arxiv.org/pdf/2612.47759v1)

## Abstract

LLM-based web agents carry out user tasks on websites through UI actions, code, site-specific tools, or compiled programs. However, none of these action spaces is both expressive, i.e., able to express almost any task that a website supports, and succinct, i.e., the intent of a task easily maps onto a short sequence of actions. As a result, existing agents either yield long trajectories or fail to express unseen tasks, leading to low success rates, high latency, and high cost. Our key insight is that many websites are backed by databases, so the tasks on them are representable as SQL statements. Based on this insight, we present SQLAct, a web agent paradigm whose action space is SQL. SQLAct models a website as virtual web tables through a table spec, which binds SQL operations to the actions of the website and is generated automatically by a builder agent, once for each website. At run time, the agent works in a loop whose only action is a SQL statement, and a web SQL engine executes each statement on the live website with query optimizations such as predicate pushdown, order pushdown, and incremental replay. On all 1,344 tasks of WebArena and WebChoreArena with 5 LLMs, SQLAct forms a new Pareto frontier of success rate, cost, and latency. With each model, it achieves the highest success rate on both benchmarks. Overall, SQLAct beats the strongest baselines in success rate by up to 5.2 percentage points while running 2.5x to 3x faster at as little as 1/5 of the cost. The source code is available at https://github.com/Liu-rj/SQLAct.
