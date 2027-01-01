# ZeroCDC: One-to-Many Database Replication Without a Change Log

- arXiv ID: `2612.49671v1`
- Authors: Andreas Andreakis
- Published: 2026-12-31
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.DC`
- Links: [abs](http://arxiv.org/abs/2612.49671v1) | [pdf](https://arxiv.org/pdf/2612.49671v1)

## Abstract

Keeping derived copies in sinks such as a search index or data warehouse synchronized with a primary database is a common problem in data infrastructure. With log access, change data capture (CDC) tails the transaction log to propagate live changes. Because logs have limited retention, tailing captures only recent changes, so populating a new sink or repairing a drifted one also requires copying existing rows.
  Some primaries withhold log access and allow only read-only queries. Other sources expose no change log at all. Querying the source observes current state rather than intermediate changes, which suffices when sinks serve the latest values. Still, two problems arise. If live writes and separate backfill or repair jobs update a sink independently, they can race and overwrite newer data. If an overdue retry or direct edit modifies a sink while the source stays unchanged, inspecting only the source sees no change and leaves that sink stale.
  ZeroCDC replicates current state from one source to many sinks using read-only primary-key queries. One local hub reads the source in chunks and shares scans across sinks to populate new and update existing ones. The hub can also receive optional key-only hints from applications and read those rows back from the source. To prevent write races, the hub is the sole writer per sink, routing backfills, updates and repairs in one durable queue. To catch drift that source queries miss, a read-only audit compares primary rows, the hub's per-sink fingerprints and live sink rows. In-place repair then rewrites only rows that disagree and can also remove orphan rows.
  We implement ZeroCDC in Rust, formally verify safety and convergence in Lean 4 and TLA+ and evaluate primary read load and drift repair in local containers.
