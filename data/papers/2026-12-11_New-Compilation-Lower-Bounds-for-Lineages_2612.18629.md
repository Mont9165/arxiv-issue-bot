# New Compilation Lower Bounds for Lineages

- arXiv ID: `2612.18629v1`
- Authors: Stefan Mengel, Harry Vinall-Smeeth
- Published: 2026-12-11
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.CC`
- Links: [abs](http://arxiv.org/abs/2612.18629v1) | [pdf](https://arxiv.org/pdf/2612.18629v1)

## Abstract

An important object in database theory is the lineage of a query over a database, which intuitively encodes information about why a query result is non-empty. In this paper we ask: for which conjunctive queries does this lineage have a polynomial sized representation as a d-DNNF circuit? One reason for studying this is that we can perform probabilistic query evaluation via weighted model counting on the lineage. Since the lineage is a DNF, for which weighted model counting is hard, a natural approach -- known as grounded inference -- transforms the lineage into a tractable circuit where weighted model counting can be done efficiently. The class d-DNNF is a very general such circuit class and includes classes such as OBDD and dec-DNNF, which have been previously studied in this setting. Thus, d-DNNF lower bounds show the limits of grounded inference.
  It is known from previous work that if a query is hierarchical then its lineage always admits polynomial sized circuit representations and that, assuming FP $\ne$ #P, no other query has this property. Our main result is to make the lower bound unconditional, by proving a circuit lower bound against d-DNNF. A major barrier to proving this result, was that no separation of DNF and d-DNNF was known. Indeed this has been an open question for over 25 years. Our main technical contribution is to break through this barrier by demonstrating a lineage which has a quadratic-sized DNF but such that any equivalent d-DNNF has exponential size.
