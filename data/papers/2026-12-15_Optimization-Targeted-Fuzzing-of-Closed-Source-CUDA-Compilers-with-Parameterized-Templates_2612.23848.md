# Optimization-Targeted Fuzzing of Closed-Source CUDA Compilers with Parameterized Templates

- arXiv ID: `2612.23848v1`
- Authors: Xingzhi Zhang, Wai Kin Wong, Dongwei Xiao, Yiteng Peng, Kunpeng Zhang, Shuai Wang
- Published: 2026-12-15
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.23848v1) | [pdf](https://arxiv.org/pdf/2612.23848v1)

## Abstract

NVIDIA's CUDA compiler is foundational system software in modern GPU-accelerated infrastructure. To achieve high performance, the CUDA compiler applies aggressive optimizations when lowering parallel kernels into GPU machine code. However, faulty optimizations can silently corrupt kernel results without crashing, threatening the reliability of downstream GPU workloads. Existing GPU compiler fuzzers prioritize general program diversity and rarely preserve the structural conditions required to trigger deep optimizations. Meanwhile, the closed-source nature of the CUDA compiler limits existing optimization-guided fuzzers that require compiler source code.
  We present a framework for systematically testing the correctness of optimizations in closed-source CUDA compilers. Our framework uses semantic-guided binary analysis to recover optimization conditions and automatically constructs parameterized program templates. Each template locks triggering structures into a fixed skeleton while exposing value and fragment holes. A local typed-IR generator then instantiates these holes to rapidly explore optimization decision spaces. Over a two-month campaign, our framework uncovered 69 distinct bugs in production CUDA compilers, all confirmed or fixed by NVIDIA. The oldest bug dates back to CUDA 7 and has persisted for over 11 years.
