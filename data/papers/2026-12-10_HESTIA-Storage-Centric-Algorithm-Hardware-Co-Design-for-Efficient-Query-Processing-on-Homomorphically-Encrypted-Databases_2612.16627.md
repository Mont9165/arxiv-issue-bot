# HESTIA: Storage-Centric Algorithm-Hardware Co-Design for Efficient Query Processing on Homomorphically Encrypted Databases

- arXiv ID: `2612.16627v1`
- Authors: Mayank Kabra, Harshita Gupta, Phillip Widdowson, Eirini Tzermpou, Rakesh Nadig, Ataberk Olgun, Rakesh Kumar, Onur Mutlu
- Published: 2026-12-10
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.AR`, `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.16627v1) | [pdf](https://arxiv.org/pdf/2612.16627v1)

## Abstract

Homomorphic encryption (HE) enables relational queries to run directly on an encrypted database without decryption, providing strong privacy for analytics over sensitive data. However, query processing on HE databases suffers from two key limitations. First, prior encrypted database systems fix the operand width of every column at encryption time, which forces a tradeoff between equality and range comparisons: 16-bit operands keep equality cheap but make range comparisons deep and slow, whereas small sliced digits do the opposite. Second, HE increases the database size by 100-1000x, so storage I/O dominates execution time for large encrypted scans. Processing inside a solid-state drive (SSD) avoids this transfer, but existing in-storage HE designs either cannot evaluate relational predicates or leave much of their logic idle.
  We propose HESTIA, a storage-centric algorithm-hardware co-designed system for high-performance and energy-efficient relational analytics on encrypted databases. First, HESTIA lays out each wide column as small fixed-width digits before encryption, replacing one deep homomorphic comparison with several shallow ones, and merges multiple equality tests at runtime into a single test whenever its cost model predicts a gain. Second, because shallow predicates keep ciphertexts and evaluation keys small, HESTIA fits its accelerator inside the power and thermal budget of a NAND-flash-based SSD, streaming ciphertexts directly from flash and holding the active evaluation keys in on-chip SRAM.
  On nine TPC-H and TPC-DS filter-aggregate queries, our software-only implementation outperforms state-of-the-art exact software by 5.9x on a CPU and 5.8x on a GPU (up to 28.7x and 57.5x). Our modeled in-SSD accelerator further outperforms the GPU by 152x and the best-performing prior ASIC with a 15.6 GB/s storage link by 1.5x on average, and reduces energy consumption by 23.6x.
