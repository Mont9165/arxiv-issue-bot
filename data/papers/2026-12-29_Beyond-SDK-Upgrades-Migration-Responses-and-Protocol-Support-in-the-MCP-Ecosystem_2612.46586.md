# Beyond SDK Upgrades: Migration Responses and Protocol Support in the MCP Ecosystem

- arXiv ID: `2612.46586v1`
- Authors: Daniel Ogenrwot, Woojoong Kim, John Businge
- Published: 2026-12-29
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.46586v1) | [pdf](https://arxiv.org/pdf/2612.46586v1)

## Abstract

The Model Context Protocol (MCP) connects applications built on large language models to external tools and data. Its 2026-07-28 revision shipped with v2 of the official Python and TypeScript SDKs. We mined 32,939 GitHub repositories for v2 adoption signals, v1 ceilings, and source-inferred protocol support. Existing TypeScript server entry points retain legacy behavior after an upgrade. Manual inspection confirmed that at least 8.6% of classifiable TypeScript v2 servers still served only the legacy protocol. Inspected Python ceilings were mostly reported compatibility repairs. At 30 days, the share with v2 adoption signals among repositories that added a ceiling was similar to that of controls matched on the renamed import and recent activity (32.1% versus 31.0%), higher than that of broadly selected v1 controls, and lower than that of matched controls after excluding same-day signals. Assessing protocol migration requires interpreting dependency versions alongside SDK serving policies and repository evidence.
