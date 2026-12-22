# Diophantus Strikes Back: Undecidability of Bag Containment

- arXiv ID: `2612.33121v1`
- Authors: George Konstantinidis, Xinzhuo Li, Fabio Mogavero
- Published: 2026-12-20
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.33121v1) | [pdf](https://arxiv.org/pdf/2612.33121v1)

## Abstract

Under bag semantics, a conjunctive query (CQ) is contained in another if, on every finite database instance, each answer occurs at least as many times in the containing query as in the containee. We prove that bag containment of CQs is undecidable under both bag-set and bag-bag semantics. In fact, it is complete for the co-computably enumerable sets even for acyclic Boolean CQs without constants. If cycles are allowed, a single binary relation suffices.
  While several decidable cases reduce to comparing a monomial with a polynomial, we show how undecidability can arise even when both sides are monomials. Our construction starts from a conjunction of one atom on distinct variables and further atoms on subsets of these variables. The containee takes variable-disjoint copies of the conjunction, whereas the containing query joins the copies in a star on chosen sets of variables and adds one occurrence of each further atom on fresh variables. By taking direct powers we show that containment for these pairs holds exactly when one product of projection sizes is at least another on every non-empty finite relation in which the tuples of each projection have equal degree, i.e., equally many extensions to full rows. Although fractional edge covers decide this comparison in polynomial time over arbitrary relations, the restriction to equal degrees makes the problem undecidable. Taking logarithms of the two monomials yields a single unconditional linear inequality in the joint entropies of a uniformly chosen row. Every such inequality with integer coefficients arises from a choice of projections and joins, and validity on relations with equal degrees suffices for validity on all finite joint distributions. We thus also settle the information inequality problem (IIP), proving it complete for the co-computably enumerable sets.
