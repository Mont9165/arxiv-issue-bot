# Post-Quantum Encrypted Databases: The Case for Horizon-Partitioned Secure Data Management

- arXiv ID: `2612.09285v1`
- Authors: Shufan Zhang, Vishal Chakraborty, Xi He, Ashish Kundu, Ramana Kompella, Sharad Mehrotra, Nalini Venkatasubramanian
- Published: 2026-12-06
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.CR`
- Links: [abs](http://arxiv.org/abs/2612.09285v1) | [pdf](https://arxiv.org/pdf/2612.09285v1)

## Abstract

Quantum computers threaten encrypted databases long before they exist. Ciphertexts, transcripts, and backups harvested today become readable once factoring and discrete logarithms fall, and databases keep them for decades. Attacking a deployed private join-and-aggregate protocol designed to reveal one number, with the quantum steps simulated, we recover every record one hospital contributed. Measuring what post-quantum protection costs, we find that symmetric systems change little, that systems in which one party holds every key can compute faster but move more bytes, and that per-item public-key operations cost far more, while Diffie-Hellman private joins must be redesigned. Databases will therefore run mixed deployments for years, in which classically protected data reveals, across attributes and versions, what post-quantum schemes protect. We argue that databases must start migrating now. Owners declare how long each item must stay secret, and the system carries that horizon through derived data and versions and migrates protection at least cost. We formulate this as horizon-partitioned secure data management, define horizon security and cross-version security, and lay out the open questions of migration.
