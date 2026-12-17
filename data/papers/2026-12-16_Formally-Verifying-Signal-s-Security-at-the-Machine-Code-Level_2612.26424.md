# Formally Verifying Signal's Security at the Machine-Code Level

- arXiv ID: `2612.26424v1`
- Authors: Swarat Chaudhuri, Andrew Ferraiuolo, Anton Kovsharov, Tej Chajed, Sam Schlesinger, Karn Seth, Jonathan Katz, Charles Sutton, Pushmeet Kohli
- Published: 2026-12-16
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.26424v1) | [pdf](https://arxiv.org/pdf/2612.26424v1)

## Abstract

Formal verification is an approach to software correctness in which one mathematically proves that a program satisfies a logical specification. While the method provides rigorous guarantees, it has historically been difficult to scale to real-world software. Here we show that advances in AI-based mathematical reasoning can help overcome this barrier. We introduce AlphaProof Code, a framework in which humans and AI agents collaborate on writing mathematical specifications in the Lean proof assistant, and autonomous agents write machine-checked proofs. We used AlphaProof Code to verify key security properties of the compiled machine code of libsignal, the reference implementation of the Signal messaging protocol. The proofs comprise about 4.0 million lines of Lean and rest on about 15,000 lines of human-vetted, Signal-specific specifications, alongside a reusable 15,000-line formalization of Arm machine-code semantics. These are the first security proofs for the unmodified compiled code of a widely deployed cryptographic implementation, and show that contemporary AI agents can verify real-world software down to machine code.
