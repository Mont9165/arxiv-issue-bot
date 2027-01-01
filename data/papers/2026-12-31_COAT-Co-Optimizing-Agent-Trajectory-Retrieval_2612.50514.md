# COAT: Co-Optimizing Agent Trajectory Retrieval

- arXiv ID: `2612.50514v1`
- Authors: Haikai Zhao, Haisheng Fu, Zhen Zhang, Zhengjie Miao, Zhenman Fang
- Published: 2026-12-31
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.50514v1) | [pdf](https://arxiv.org/pdf/2612.50514v1)

## Abstract

LLM agents retrieve past execution trajectories across vector, graph, and relational stores as episodic memory to guide multi-step rea- soning and avoid repeating earlier mistakes on new agent tasks. Unlike relational query optimization, where equivalent plans return the same answer, changing the query plan structure or parame- ters of a trajectory retrieval plan alters the retrieved memory and changes agent task quality, token consumption, and latency. Op- timizing these plans is challenging because evaluating candidates without an analytical cost model requires costly full-episode agent rollout, plan structures and operator parameters exhibit strong inter-dependencies across a large design space, and heterogeneous workloads favor different retrieval plans.
  We present COAT, to our knowledge, the first multi-objective optimizer that jointly searches query plans and configurations for cross-storage agent trajectory retrieval. COAT embeds diverse query plans and configurations into a continuous latent space for joint exploration and discovers quality, token, and latency Pareto frontiers under limited budgets via design-space pruning and structure-space Gaussian processes. At runtime, COAT reuses the exploration history with no extra profiling runs to select the optimal retrieval plan for each query. Across three long-horizon agent benchmarks, COAT reaches 1.37x to 5.09x the quality of a no-memory agent. It outperforms six experience-based memory baselines in mean quality with up to 64.2% fewer tokens and 60.3% lower latency. Under the same evaluation budget, COAT discovers Pareto frontiers with up to 113.6% higher normalized hypervolume than competing design-space search methods.
