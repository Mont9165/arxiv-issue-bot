# From OWL to Wikibase: Remodelling, Migration and Rule-Based Validation of a Knowledge Graph for Mathematical Models

- arXiv ID: `2612.21995v1`
- Authors: Aurela Shehu, Eloi Ferrer, Thomas Koprucki, Daniel Mietchen, Björn Schembera, Burkhard Schmidt, Karsten Tabelow
- Published: 2026-12-14
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.AI`, `cs.DL`
- Links: [abs](http://arxiv.org/abs/2612.21995v1) | [pdf](https://arxiv.org/pdf/2612.21995v1)

## Abstract

Migrating a formally modelled OWL ontology into Wikidata or another Wikibase instance is often treated as a structural mapping problem: finding Wikibase items and properties, ideally aligned with Wikidata, that correspond to OWL classes and properties. This view overlooks harder challenges that determine whether the migration succeeds: deciding when a relation should become a qualifier rather than a separate statement, remodelling boolean properties as instances of specialized items, and preserving the ontology's semantic rigor once it is no longer enforced by OWL but maintained within an open, community-editable knowledge graph. We present a case study of such a migration for MathModDB, a research knowledge graph of mathematical models, into the MaRDI portal, a Wikibase instance for mathematical research data. We describe a general three-pass import strategy that reuses existing Wikidata items and properties wherever possible: first, creating one Wikibase item per OWL individual; second, attaching statements, reconstructing role-bearing relations via qualifiers; and third, normalizing inverse relations. Since Wikibase imposes no ontological constraints by default, and its standard property constraints apply to all uses of a property rather than to a class within a subgraph, we first expressed the constraints of the original ontology as ShEx-based EntitySchemas, then translated them into SPARQL-based validation rules, and extended these with rules mined from the knowledge graph, each effective only after approval by a domain expert. Applied to MathModDB, this raised the share of statements checked by at least one rule from 54% to 84%, and all reported violations were confirmed as errors in the data. The import strategy and validation framework are general and apply to any domain-specific ontology to be integrated into Wikidata or another Wikibase instance.
