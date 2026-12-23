# Discovering Recurring Tasks in Language Model Agent Logs by Clustering Execution Traces

- arXiv ID: `2612.36633v1`
- Authors: Jorge García-Carrasco, Alejandro Maté, Juan Trujillo
- Published: 2026-12-22
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.LG`
- Links: [abs](http://arxiv.org/abs/2612.36633v1) | [pdf](https://arxiv.org/pdf/2612.36633v1)

## Abstract

Agents based on large language models can carry out requests across software applications. When similar requests recur, however, the agent may repeatedly plan the same sequence of operations. Previous work has shown that compiling past executions into reusable programs can reduce cost and latency. This requires identifying which executions share a procedure in a log that also contains one-off tasks and failed attempts.
  This study examines how to identify recurring tasks and how accurately the resulting programs execute new requests. Using AppWorld, we compare 15 ways to represent execution traces and six clustering algorithms. Among 30 recurring task families, requests from the same template often share much of their wording. Weighting instruction terms by term frequency-inverse document frequency (TF-IDF) gave the highest mean grouping score. With average linkage, it achieved a family-averaged B-cubed F1 of 0.954 at all three proportions of one-off tasks.
  In a separate experiment with 40% one-off requests, average linkage over instruction embeddings covered 24 of the 30 families. Compiled programs passed 86.9% of held-out runs on these families, compared with 90.0% for traces grouped by their known family labels. Grouping quality and execution accuracy were positively correlated (Spearman 0.359). Yet in six of fourteen comparisons, choosing the method that best recovered the task families would have selected the less accurate programs.
