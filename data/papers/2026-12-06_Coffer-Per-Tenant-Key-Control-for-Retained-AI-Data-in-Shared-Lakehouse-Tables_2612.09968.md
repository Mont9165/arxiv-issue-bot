# Coffer: Per-Tenant Key Control for Retained AI Data in Shared Lakehouse Tables

- arXiv ID: `2612.09968v1`
- Authors: Weihan Jiang, Ye Guo, Christopher M. de Vries
- Published: 2026-12-06
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.CR`
- Links: [abs](http://arxiv.org/abs/2612.09968v1) | [pdf](https://arxiv.org/pdf/2612.09968v1)

## Abstract

Services built on large language models retain prompts, chats and model outputs so customers can view and continue past sessions. Services also use these records for quality control and, with approval, model improvement. Enterprises require the records to be secure and private. Encrypting each tenant's data under its own key permits independent cryptographic control. Shared lakehouse tables suit large datasets read by many jobs. Customer-managed keys in lakehouses and data services generally cover a table or a larger unit such as a cluster. Tenants sharing a table then share its key. We present Coffer, a lakehouse that gives each tenant independent key control in a single shared table. Tenants share the table, but each file holds one tenant's data, encrypted under that tenant's key. The default mode uses customer-managed encryption keys (CMEK) in the cloud's key service and supports the most features. Customers can also use keys in their own Vault. The key dependency model is central to Coffer. Table metadata records each file's tenant and exact key version. These records identify the files a key-state change affects. A protocol defines how each path that touches the data, such as writes, reads, and external SQL queries, responds when it observes the change. Coffer's tables are append-only during ingestion and designed for retained sensitive data. Coffer uses Apache Beam for data processing. A pipeline written once runs on supported engines. Coffer's engine-agnostic canonical data layer uses open-format Parquet files. We therefore expect to support other engines. Like other lakehouses, Coffer implements core table facilities in its own metadata format. These include schema evolution, atomic commits of table metadata, catalogs, retention and maintenance. We evaluated Coffer on Google Cloud. All experiments used synthetic data.
