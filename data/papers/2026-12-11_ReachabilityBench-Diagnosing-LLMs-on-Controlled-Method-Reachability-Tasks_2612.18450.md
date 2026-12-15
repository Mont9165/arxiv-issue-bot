# ReachabilityBench: Diagnosing LLMs on Controlled Method-Reachability Tasks

- arXiv ID: `2612.18450v1`
- Authors: Nolan Bizon, Romain Robbes, Thomas Degueule
- Published: 2026-12-11
- Primary category: `cs.AI`
- Categories: `cs.AI`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.18450v1) | [pdf](https://arxiv.org/pdf/2612.18450v1)

## Abstract

Large language models have been used for a variety of software engineering tasks. Existing benchmarks assess these models mostly based on the correctness of their answers.  However, such an assessment provides little information about why models produce correct or incorrect answers. In this paper, we present ReachabilityBench, a benchmark for investigating method reachability in Java programs. The benchmark consists of 1,232 Java classes and 46,656 method-reachability questions.  We construct the Java programs from call graphs produced by a configurable generation algorithm. The algorithm controls the structure of the programs, as well as the values used to evaluate conditions that govern method calls. We consider both the correctness of reachability answers and the validity of reported traces. Our results show that models achieve higher accuracy in answering reachability questions than in generating valid traces. We find that models struggle with more complex scenarios, involving conditionals, long distances, and larger context sizes.
