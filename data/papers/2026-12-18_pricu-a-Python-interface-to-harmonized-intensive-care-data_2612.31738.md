# pricu: a Python interface to harmonized intensive care data

- arXiv ID: `2612.31738v1`
- Authors: Manuel Burger, Gunnar Rätsch
- Published: 2026-12-18
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.LG`, `q-bio.QM`
- Links: [abs](http://arxiv.org/abs/2612.31738v1) | [pdf](https://arxiv.org/pdf/2612.31738v1)

## Abstract

pricu is an independent Python implementation of the concept engine of the R package ricu on the Polars data frame library. It ports the concept definitions of ricu and extends them from 121 to 208 harmonized clinical concepts for six intensive care unit databases and three openly available demo datasets, with data import, cohort filtering, per-stay time series and event export. We validated pricu against ricu 0.6.3 on the same raw data. The validation revealed defects in ricu, which we corrected in the reference. Against the corrected reference, 1,878 of 1,882 pairs of concept and data source met the predefined agreement criteria, with the remaining differences explained. With eight threads, pricu ran 1.9 to 20 times faster.
  pricu is written in Python (version 3.11 or later) and released under the GNU General Public License, version 3. Source code: https://github.com/ratschlab/pricu; archived release: https://doi.org/10.5281/zenodo.24970393; installation: pip install pricu; documentation: https://pricu.readthedocs.io.
