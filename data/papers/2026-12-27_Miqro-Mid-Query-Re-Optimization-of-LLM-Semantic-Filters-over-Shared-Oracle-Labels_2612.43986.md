# Miqro: Mid-Query Re-Optimization of LLM Semantic Filters over Shared Oracle Labels

- arXiv ID: `2612.43986v1`
- Authors: Kyoungmin Kim, Eunjae Jung, Martin Catheland, Elif Balcioglu, Zhengle Wang, Chunwei Liu, Anastasia Ailamaki
- Published: 2026-12-27
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.43986v1) | [pdf](https://arxiv.org/pdf/2612.43986v1)

## Abstract

A semantic filter returns the documents of a corpus that satisfy a natural-language predicate. Calling a large language model (LLM) on every document gives the answer the user wants but is costly. Existing methods therefore answer most documents with a proxy, a cheaper component that answers in the LLM's place -- a vote over document clusters, a pre-built relevance model, or a model trained for the query -- and call the LLM only on the rest, subject to an accuracy target. Each method fixes one kind of proxy before the run and labels its own sample of documents with the LLM for that proxy. We present Miqro, a semantic filter that combines the three kinds of proxy in one plan and rests on two rules. First, a label is bought from the LLM once and serves every proxy that may answer the labeled document, and a score computed for one proxy becomes an input of the next. Second, a step, such as buying more labels or running another proxy, is taken only if its predicted end-to-end cost is lower than the known cost of stopping now. When the plan stops, the cluster proxy answers only the set of clusters that leaves the fewest documents for the LLM. On six corpora of 10K to 100K documents at a 90% accuracy target, Miqro is 1.4-2.4x faster end to end than the best baseline on each corpus and faster than the fastest baseline on 14 to 16 of the 20 queries of each corpus. It meets the target on 118 of 120 queries, against 117 to 120 for the baselines, one of which has a statistical guarantee (117).
