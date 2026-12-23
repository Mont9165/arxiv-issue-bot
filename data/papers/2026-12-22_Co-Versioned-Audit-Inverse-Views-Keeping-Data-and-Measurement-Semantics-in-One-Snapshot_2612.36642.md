# Co-Versioned Audit Inverse Views: Keeping Data and Measurement Semantics in One Snapshot

- arXiv ID: `2612.36642v1`
- Authors: Yusen Wu, Xiaotie Deng
- Published: 2026-12-22
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.36642v1) | [pdf](https://arxiv.org/pdf/2612.36642v1)

## Abstract

A historical analytic answer can preserve yesterday's records yet silently reinterpret them with today's measurement model. We call this requirement the \emph{semantic snapshot invariant}: data and the operator giving them meaning must resolve at one system-time cutoff. We instantiate this principle as a \emph{co-versioned audit inverse view} (\VAIV) for latent measurements. Anchors compile measurement semantics into a versioned catalog; typed data and structured catalog changes compile to exact physical deltas, with rebuild as fallback. For any fixed cutoff, replay is deterministic; live histories converge after receiving the same revisions. Across 2,400 controlled orders, \VAIV has zero violations and maximum discrepancy $2.22\times10^{-16}$. At 64 coordinates, validated-catalog numerical migration kernels are $19.42\times$ and $2.58\times$ faster than rebuild for parameter and rank-one changes. Stress tests remain certified through condition number $10^7$; at $10^9$ the certificate rejects explicit-inverse service while Cholesky remains accurate. An injected lifecycle over BPI Challenge 2018 values verifies all evidence transitions without presenting injected revisions as source events.
