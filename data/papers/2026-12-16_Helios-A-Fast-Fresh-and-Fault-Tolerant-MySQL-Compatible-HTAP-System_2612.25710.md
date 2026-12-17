# Helios: A Fast, Fresh, and Fault-Tolerant MySQL-Compatible HTAP System

- arXiv ID: `2612.25710v1`
- Authors: Masahide Fukuyama, Yusuke Miyazaki, Sho Nakazono, Hideyuki Kawashima
- Published: 2026-12-16
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.25710v1) | [pdf](https://arxiv.org/pdf/2612.25710v1)

## Abstract

A hybrid transactional/analytical processing (HTAP) system should scale both transactions and analytics, keep both strictly serializable, make committed updates visible to subsequent analytics, and remain compatible with a widely used DBMS. Single-node systems bound capacity to one server, whereas primary-replica and partitioned systems give up strong consistency, data freshness, or DBMS compatibility. We present Helios, which places unmodified MySQL query nodes over one shared storage server that validates transactions at commit time via epoch-based optimistic concurrency control and resolves statement-level read plans in one RPC to avoid per-row round trips. Analytical queries run on DuckDB over one PAX layout either in place on storage or on analytical query nodes' incrementally updated PAX copies, reading a fresh, consistent view of the data via on-demand epoch images under strict serializability. Eight query nodes reach 158,317 txn/s TPC-C goodput, 5.83x one node, and on TPC-H SF 10 Helios is 2.9x faster than TiDB with TiFlash on an identical single machine. Attendees scale query nodes, toggle read plans, move DuckDB under a freshness probe, and kill the Raft leader. The code is available at https://github.com/Noxy3301/helios.
