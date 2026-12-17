# Foundations of State Replication Without a Change Log

- arXiv ID: `2612.25885v1`
- Authors: Andreas Andreakis
- Published: 2026-12-16
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.DC`
- Links: [abs](http://arxiv.org/abs/2612.25885v1) | [pdf](https://arxiv.org/pdf/2612.25885v1)

## Abstract

Applications routinely keep search indexes, caches and analytical replicas synchronized with a live primary data source. Even when a database log exists, a team may prefer classic dual writes without utilizing log-based change data capture (CDC), or the source may not expose a change log at all. Without a change log, initializing new replicas, repairing failed dual writes and continuously syncing from a read-only source all rely on ordinary read queries while concurrent updates continue.
  Because intermediate updates between two reads go unseen, querying current state cannot recover a full event history. Instead of replaying every mutation, we formalize state replication by requiring each replica to catch up once the view or attributes it serves stabilize, either eventually or within a bounded time window. Given a source query budget, we analyze paginated scans that avoid long-lived snapshots during concurrent updates and determine the local memory needed to feed sinks with different write limits without re-querying the source. We also show when choosing which key to read next based on observed values can keep more keys fresh than reading keys in a fixed order.
  Finally, these results yield practical guidelines for implementing replication and reconciliation. They identify the per-sink state needed so partial failures or targeted repairs do not leave a replica permanently stale and the ordering rules that prevent delayed writes from resurrecting deleted records. They also clarify why timestamp polling misses updates and when recording every touched key lets separate reads recover a consistent snapshot.
