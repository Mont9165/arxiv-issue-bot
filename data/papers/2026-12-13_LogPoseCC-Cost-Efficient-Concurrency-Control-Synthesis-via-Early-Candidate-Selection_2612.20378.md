# LogPoseCC: Cost-Efficient Concurrency Control Synthesis via Early Candidate Selection

- arXiv ID: `2612.20378v1`
- Authors: Yusuke Miyazaki, Hideyuki Kawashima
- Published: 2026-12-13
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.20378v1) | [pdf](https://arxiv.org/pdf/2612.20378v1)

## Abstract

Large language models enable automatic synthesis of bespoke concurrency control (CC) protocols tailored to specific workloads. Recent work, HakiCC, pairs multi-agent protocol design and serializability verification (Stage 1) with evolutionary optimization (Stage 2), yet running 1,000 iterations uniformly per candidate causes Stage 2 to consume over 96% of total API cost and nearly 98% of compute time. Analyzing full Stage 2 trajectories, we show that under serializability and invariant checks, localized diff mutations do not alter core protocol paradigms: performance ceilings are largely set by the Stage 1 architecture, while Stage 2 splits into rapid early de-noising of implementation defects followed by diminishing-returns intra-architecture micro-tuning. We therefore propose LogPoseCC, pairing 6-metric full-lifecycle latency profiling with a 50-iteration warm-up to strip implementation noise and focus the remaining budget on the single most promising architecture. On 48-core TPC-C and AuctionMark benchmarks, LogPoseCC cuts HakiCC's Stage 2 API cost and compute time by about 74% while retaining 96% of its throughput, and surpasses it by up to 13% under TPC-C hotspots. On HakiCC's 1,000-iteration Stage 2 trajectories, evolving only the fastest initial candidate finishes 18% below the top candidate on average, whereas at 50 iterations LogPoseCC selects candidates finishing within 0.5%, positioning it as a fast evaluator for Stage 1 exploration. Our interactive demonstration lets attendees explore Stage 2 trajectories and candidate selection, 6-metric bottleneck diagnostics with LLM Java diffs, live 48-thread JVM benchmarks, and precedence-graph serializability verification.
