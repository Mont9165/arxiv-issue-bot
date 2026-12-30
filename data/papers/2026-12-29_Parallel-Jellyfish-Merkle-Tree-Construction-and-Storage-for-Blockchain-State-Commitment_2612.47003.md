# Parallel Jellyfish Merkle Tree Construction and Storage for Blockchain State Commitment

- arXiv ID: `2612.47003v1`
- Authors: Parwat Singh Anjana, Rohit Kapoor
- Published: 2026-12-29
- Primary category: `cs.DC`
- Categories: `cs.DC`, `cs.CR`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.47003v1) | [pdf](https://arxiv.org/pdf/2612.47003v1)

## Abstract

Work on blockchain throughput has mostly targeted execution and consensus, with parallel transaction execution, DAG-based ordering, and faster virtual machines. However, every block's state changes must also be Merkleized: its write set is applied to an authenticated tree whose root must be included in the block, a step that lies on the critical path of block production. We show that, when mainnet blocks are replayed, this step can cost more than execution. We replay 25k consecutive Ethereum mainnet blocks on REVM and measure the processing time of each block, from executing its transactions to persisting its tree. With the Merkle Patricia trie (MPT) of Reth, computed by its sequential StateRoot, root construction takes 65% of this time on average and transaction execution only 19%. With a sequential Jellyfish Merkle tree (JMT), construction takes 36% and execution 32%. In our replay, even a much faster executor would therefore shorten a block by at most 19% with the MPT. In this paper, we present a parallel JMT (pJMT), a root-construction engine that parallelizes the standard batched update of the JMT up to a configurable cutoff depth d, yields up to 16^d independent subtrees, and produces exactly the same output as the sequential algorithm for every d. It records the nodes replaced by each version in a single stale list and stores the tree on 16 shard databases. On the same 25k blocks, pJMT builds the root, on average, 41.1x faster than Reth's sequential MPT, 13.8x faster than the sequential JMT, and 6.6x faster than a parallel MPT (pMPT) built from Reth's components. Root construction falls to 5% of the block time, and the end-to-end (e2e) block time is 3.18x shorter than with Reth's MPT. Against the production sharded JMT of Aptos v1.34, pJMT builds the root 1.39x faster and persists it 1.47x faster.
