# GlassVM: Negotiated and Bounded Experimental Evidence for Heterogeneous Virtual Machines

- arXiv ID: `2612.20952v1`
- Authors: Simone Cirillo
- Published: 2026-12-13
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.20952v1) | [pdf](https://arxiv.org/pdf/2612.20952v1)

## Abstract

Experiments studying executable programs require evidence of behavior under specified machine, configuration, and input conditions. Across many runs, retaining every event or frame can be costly, while missing evidence is ambiguous without an account of what was requested and delivered. GlassVM does not standardize the machines; it standardizes how experiments ask questions of them. It provides a machine-independent evidence interface with pluggable bundles that retain machine-specific semantics. Callers negotiate observations before execution, consume selected evidence incrementally, and inspect fulfillment afterward. We evaluate GlassVM on CHIP-8, PICO-8, and TIC-80 implementations. Across 90 programs, selected events and frame fingerprints produced 0.221 GiB of logical evidence, compared with 27.57 GiB for all normalized events and full frames. Over a 1,000-fold increase in run length, online reduction used about 5 to 6 MiB peak process memory, while retaining emissions reached the 1 GiB memory ceiling on each machine. Across 165 fault and conformance checks, GlassVM distinguished unavailable and incomplete evidence, machine faults, and delivery and recording failures; externally terminated runs remained unpublished. Python and Rust consumers agreed on the compared evidence in 90 shared-execution trials. A shared input-response protocol distinguished reference programs from delayed and stuck controls on all three machines. GlassVM enables experiments to reuse observation and consumer interfaces across machines while accounting for evidence fulfillment.
