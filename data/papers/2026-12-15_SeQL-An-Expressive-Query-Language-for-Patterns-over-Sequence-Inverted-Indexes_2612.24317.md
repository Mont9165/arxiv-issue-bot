# SeQL: An Expressive Query Language for Patterns over Sequence Inverted Indexes

- arXiv ID: `2612.24317v1`
- Authors: Christos Balaktsis, Neron Panagiotopoulos, Anastasios Gounaris
- Published: 2026-12-15
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.24317v1) | [pdf](https://arxiv.org/pdf/2612.24317v1)

## Abstract

Analysing large logs of events grouped into traces, such as process cases, user sessions, or security incidents, often requires retrieving the traces that contain a behavioural pattern. Index-based detectors answer such queries efficiently by pruning traces through an activity inverted-index before validating the rest, but accept only restricted patterns, whereas expressive SQL variants such as MATCH_RECOGNIZE or Complex Event Process- ing (CEP) languages scan the whole log for every query. To that end, we present the Sequence Query Language (SeQL), a compact, regex-like language designed as the front-end of index-based detectors. SeQL supports alternation, Kleene and optional quantifiers, attribute conditions against literals or cross- activity variables with arithmetic offsets, and a position-scoped negation. A pattern compiles into the ordered activity pairs whose order it fixes, each annotated with data conditions and with the activities forbidden in between: the pairs that every match contains prune the traces, auxiliary pairs retrieve the other events that validation needs, and a CEP engine validates the reduced traces. We formalise the grammar, the match semantics, and the compilation, show that index-based pruning and retrieval preserve the answer of every query, implement SeQL as the pattern language of a known pattern query processor that uses OpenCEP validation, and relate it to existing query languages.
