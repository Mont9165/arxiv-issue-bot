# A Tractable Circuit Map For Join Queries

- arXiv ID: `2612.46474v1`
- Authors: A. Tjaden Schoell, Harry Vinall-Smeeth
- Published: 2026-12-29
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.CC`
- Links: [abs](http://arxiv.org/abs/2612.46474v1) | [pdf](https://arxiv.org/pdf/2612.46474v1)

## Abstract

One of the most fundamental tasks in database theory is evaluating join queries. Since the answer set may be exponentially large, it is natural to represent it in a succinct data-structure; this is the framework of factorised databases. But what data-structure should we use for our representation? There are two desirable properties: succinctness and algorithmic tractability. However, these may be in tension with each other. The key aim of this paper is to begin the systematic process of mapping out this trade-off.
  In keeping with the existing literature, we focus on (subclasses of) $\{\cup,\times\}$-circuits (also known as d-representations). The main question studied in previous work is: given a join query $Q$ what is the best guarantee we can give on the size of a $\{\cup,\times\}$-circuit representing $Q(D)$ for a database $D$? We ask the same question for various subclasses of $\{\cup,\times\}$-circuits, in particular those corresponding to f-representations and to (non-deterministic) (ordered) read-once branching programs. We adapt existing upper bounds to this setting and show (often matching) lower bounds. Through this we are able to exactly quantify the trade-off of using different representation formats on different queries. Our (unconditional) lower bounds are all proved in a unified and novel framework which connects circuit size to certain pursuit-evasion games. It turns out this framework allows us to achieve extremely fine-grained lower bounds. As one concrete application we show that $Q(D)$ admits $O(\|D\|)$-sized $\{\cup,\times\}$-circuits iff $Q$ is $α$-acyclic.
