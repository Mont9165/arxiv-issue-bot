# Are We Testing the Target or the Stub? A Study of LLM-Generated Fuzz Harnesses for Autonomous Driving Software Stack

- arXiv ID: `2612.19864v1`
- Authors: Md Wasiul Haque, Sagar Dasgupta, Mizanur Rahman, Md Rayhanur Rahman
- Published: 2026-12-12
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.19864v1) | [pdf](https://arxiv.org/pdf/2612.19864v1)

## Abstract

Fuzz testing relies on harnesses that connect generated inputs to the software under test. Large language models (LLMs) increasingly automate harness generation and compiler-guided repair, but successful compilation does not guarantee that the resulting harness exercises its intended target. Repairs may satisfy build requirements while introducing incomplete artifacts or substituting locally defined code for the original implementation. These failures raise a question about target fidelity: whether generated harnesses preserve and exercise the software they are intended to test. We introduce FIDAGENT, a target-fidelity-centered framework for evaluating agentic fuzz-testing workflows. The framework combines harness generation and repair with an independent, multi-level assessment that traces artifacts from source code through compilation, binary provenance, runtime execution, and crash attribution. We demonstrate FIDAGENT on Autoware, an integrated autonomous-driving software stack, evaluating 2,960 harnesses generated for 740 prioritized code sites using two open-weight LLMs with and without static-analysis context. Although compiler-guided repair substantially improves compilation success, our analysis reveals recurring failures where compilation accepts artifacts unsuitable for fuzzing, and repairs increasingly introduce local substitutes for target implementations. Binary and runtime assessment further exposes the gap between build success and actual target execution, with only one of 652 fuzzed harnesses reaching its designated target-file code under the evaluated linking configuration. These findings demonstrate the need to evaluate target fidelity independently of conventional build and fuzzing metrics. FIDAGENT provides a systematic basis for identifying misleading testing outcomes and developing stronger acceptance criteria for agentic software testing workflows.
