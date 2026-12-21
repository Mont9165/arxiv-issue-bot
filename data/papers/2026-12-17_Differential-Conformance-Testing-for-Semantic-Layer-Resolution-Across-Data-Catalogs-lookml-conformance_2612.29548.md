# Differential Conformance Testing for Semantic Layer Resolution Across Data Catalogs (lookml-conformance)

- arXiv ID: `2612.29548v1`
- Authors: Joseph Axisa
- Published: 2026-12-17
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.29548v1) | [pdf](https://arxiv.org/pdf/2612.29548v1)

## Abstract

Metadata catalogs and orchestrators such as OpenMetadata, DataHub, and Dagster parse Looker's LookML repositories offline to build warehouse-to-dashboard lineage. The three Python tools share a single-file parser, but each re-implements cross-file resolution for model-scoped includes, +view refinements, extends, manifest constants, and SQL_TABLE_NAME view references. When that resolution goes wrong, ingestion usually still succeeds and the catalog records the wrong tables and columns. In 22 public LookML codebases from distinct organizations, selected because their explores use cross-file constructs, OpenMetadata diverged from the reference resolver in all 22 (in 13 only on extends:, which it models as a lineage edge by design), DataHub got views wrong or lost them in 9 to 13 depending on a configuration flag, and Dagster aborted on 9 (on dashboard files, templated or multi-part table names, or a duplicate key). lookml-conformance is an Apache-2.0 Python suite that pins these rules down with 41 minimal multi-file cases in eight categories. Every case cites the Looker documentation (81 quotes, re-checked weekly), and the 11 cases the documentation leaves open were confirmed on Looker 26.24.0. Adapters run each tool's own entry point and fill no gaps. Released versions of four tools pass between 19% and 78% of applicable cases. Five upstream fixes based on the suite have already been merged and released, with additional pull requests under review and further gaps remaining. The fixtures are plain files that any project can vendor into its CI; the code is at https://github.com/looker-open-source/lookml-conformance.
