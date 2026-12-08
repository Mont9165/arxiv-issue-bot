# GraphToolBench: Benchmarking LLMs for Sequential Graph Comprehension and Conflict Identification in Tool Learning

- arXiv ID: `2612.10184v1`
- Authors: Feiyang Li, Arijit Khan, Zhan Shi, Peng Fang, Fang Wang, Dan Feng
- Published: 2026-12-07
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.10184v1) | [pdf](https://arxiv.org/pdf/2612.10184v1)

## Abstract

Large language models (LLMs) have advanced rapidly but still exhibit outdated knowledge, unreliable reasoning, and limited real-world interaction. Tool learning addresses these gaps by enabling models to call external tools across four stages: task planning, tool selection, tool calling, and response generation. Current benchmarks mainly focus on final answer accuracy and do not assess intermediate capabilities such as sequential graph comprehension or quantitative conflict detection between tool outputs and model knowledge; they also overlook the significance of one-time generation for LLMs. We introduce GraphToolBench, a comprehensive benchmark that covers all four tool learning stages and reduces practical constraints by providing an offline Model Context Protocol (MCP) Function library of executable Python functions derived from online tools. We develop a sampling procedure, named Conflict Potential Random Sampling (CPRS) to produce tool sets with controllable levels of disagreement between tool results and model knowledge. In view of these tool sets, we integrate the advanced LLM with human expertise to generate data that align with the characteristics of the four phases of tool learning. We further present GraphToolEval, a multi-dimensional evaluation suite that measures sequential graph understanding and conflict identification. Empirical results demonstrate deeper and more granular insights than prior benchmarks.
