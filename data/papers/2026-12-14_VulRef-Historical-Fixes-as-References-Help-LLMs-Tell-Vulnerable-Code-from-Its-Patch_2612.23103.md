# VulRef: Historical Fixes as References Help LLMs Tell Vulnerable Code from Its Patch

- arXiv ID: `2612.23103v1`
- Authors: Wenjing Cai, Hao Han, Weisong Sun, Peizhuo Lv, Jiawei He, Xiaoyuan Xie, Lipeng Gao
- Published: 2026-12-14
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.23103v1) | [pdf](https://arxiv.org/pdf/2612.23103v1)

## Abstract

Large language models (LLMs)often fail to dis-tinguish vulnerable functions from their patched versions. On 435 Prime Vul test pairs, Qwen3.8-Max with chain-of-thought prompting fags both versions in 329 pairs (76%). We present Vu LREF, a two-stage vulnerability detector that uses historical fixes as references. An LLM-free index built from code property graphs retrieves three training fixes by matching patch-modified operations to operations in the target function. Each retrieved fix islinked to the matching target operation and I presented to the LLM as a code diff. The LLM audits the target using these fixes,and a second-stage protection check re-examines each flagged function. In a preregistered same-model evaluation, Vu LREF cor-rectly distinguishes 96 of 435 Prime Vul pairs (22.1%), compared with 55 (12.6%) for chain-of-thought prompting (95% CI for the 9.4-point difference:5.7-13.2; significant in all three runs). It raises MCC from 0.122 to 0.204 with 1.81 LLM calls per function,thehighest MCC among the compared detectors; the multi-agent and retrieval-augmented baselines need 2.2andabout12 times as many calls. On Pair Vul, Vu LREF correctly distinguishes 183of 586 pairs (31.2%), compared with 107 (18.3%), a statistically significant improvement.
