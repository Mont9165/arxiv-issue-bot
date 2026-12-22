# QuickQuery: A Distributed SQL Engine on Serverless Functions

- arXiv ID: `2612.34652v1`
- Authors: Dmitry Kuznetsov, Assaf Natanzon
- Published: 2026-12-21
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.34652v1) | [pdf](https://arxiv.org/pdf/2612.34652v1)

## Abstract

Analytical SQL over cloud object storage runs on a cluster of virtual machines, billed even when idle, or on Amazon Athena, billed for the bytes that each query reads. Serverless functions, such as AWS Lambda, bill only while running, but each stops after 15 minutes and is killed when it exceeds its memory. Published engines on functions run only some of the 22 TPC-H queries at 1 TB and above. We present QuickQuery, a SQL engine on AWS Lambda that runs all 22 queries at 1 TB and at 10 TB. Among the published engines on functions that we surveyed, it is the first to report this. A coordinator function splits each query into tasks for worker functions. Workers exchange data through Amazon S3, which charges per request, so each task writes its output as one object. A task that runs out of memory fails alone and is retried on a larger function. The coordinator records its progress in S3, so a new coordinator can take over before the time limit. At 1 TB, QuickQuery ran all 22 queries at 44% of Athena's cost, in 29% of its time. Athena was faster on most queries that took it under 30 seconds, and QuickQuery was faster on 8 of the 9 longer ones. At 10 TB, QuickQuery ran all 22 queries at 45% of Athena's price for the same workload, in 13% of its time. QuickQuery is deployed at Eon (eon.io), a cloud backup company, where it runs SQL over database backups and over a managed data lake.
