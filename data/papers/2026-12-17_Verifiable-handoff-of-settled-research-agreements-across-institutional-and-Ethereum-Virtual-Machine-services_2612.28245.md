# Verifiable handoff of settled research agreements across institutional and Ethereum Virtual Machine services

- arXiv ID: `2612.28245v1`
- Authors: Lukas Weidener, Kevin Noessler, Phillip Lee
- Published: 2026-12-17
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.28245v1) | [pdf](https://arxiv.org/pdf/2612.28245v1)

## Abstract

When a research funding service shuts down, how can the next sponsor verify what work was agreed, whether it was completed and who was paid? We tested whether the Scientific Funding and Verification Protocol (SFVP) could preserve that evidence. Our simulated agreement paid for comparing two ways to predict Adélie penguin body mass from public measurements, even if the comparison was inconclusive. The paying service saved the signed records before shutdown. After shutdown, our test software assembled the evidence package, signed a checkpoint and saved a copy of the checkpoint in a separate trust file. We tested transfers between two SQLite databases and in both directions between SQLite and a local Ethereum Virtual Machine. We verified all nine original payments without querying the source. In six of the nine prespecified cases the receiving parties funded a follow-up, including three cases in which the source recommended stopping. Each follow-up required fresh signatures and synthetic funds and settled once. Two verification programs agreed on the tested packages after we clarified how to sort filenames. Both rejected all 1,897 applicable invalid inputs in a schedule of 2,200 cases. None of ten interruption tests produced a duplicate payment, although a lost response could leave the event history incomplete. In a separate test, a token-bound smart account (Onchain Labs) requested a follow-up. We also tested that account and a reference account as executors. For both, a former owner's earlier approval remained invalid even after that owner regained control. Fresh approval led to one payment per case. Verifying a past payment gave the receiver no authority to spend new funds.
