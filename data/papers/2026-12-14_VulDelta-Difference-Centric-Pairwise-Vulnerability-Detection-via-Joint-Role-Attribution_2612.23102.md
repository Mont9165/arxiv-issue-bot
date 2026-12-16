# VulDelta: Difference-Centric Pairwise Vulnerability Detection via Joint Role Attribution

- arXiv ID: `2612.23102v1`
- Authors: Wenjing Cai, Jiayu Meng, Weisong Sun, Peizhuo Lv, Jiawei He, Xiaoyuan Xie, Lipeng Gao
- Published: 2026-12-14
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.23102v1) | [pdf](https://arxiv.org/pdf/2612.23102v1)

## Abstract

Paired vulnerability detection asks which of two highly similar code snippets is vulnerable andwhich ispatched.Existing detectors fail for three reasons:independent scoring causes label collapse on near-identical code, identical code bulk dilutes the few decisive lines, and knowledge retrieval often serves asalabel shortcut rather than directional evidence. We present Vul Delta, a difference-centric framework that formulates paired detection as joint role attribution. Vul Delta resolves these issues via one decision structure and two support-ing representations:a symmetric four-way hypothesis space for joint role attribution, a difference-centric profile (diff, bilateral behaviors, and shared context), and a two-layer knowledge graph for symmetric evidence retrieval. On the Prime Vul benchmark, Vul Delta achieves 84.60% pair accuracy: +12.9 pp over a single joint-prompt baseline (C1: 71.72%) and +64.4pp over retrieval-and debate-basedpaired detectors (Vul-RAGand Vul Trial: 20.23%each), at 6.7x token cost. Ablations confirm joint attribution as the dominant, sta-tistically significant gain. Error analysis reveals that 97.0% of remaining errors are direction reversals, pinpointing directional security semantics as the next frontier.
