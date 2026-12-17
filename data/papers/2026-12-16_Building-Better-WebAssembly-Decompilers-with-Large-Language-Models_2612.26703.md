# Building Better WebAssembly Decompilers with Large Language Models

- arXiv ID: `2612.26703v1`
- Authors: Emmanuele Massidda, Davide Balzarotti, Giorgio Giacinto
- Published: 2026-12-16
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.26703v1) | [pdf](https://arxiv.org/pdf/2612.26703v1)

## Abstract

WebAssembly is becoming widely used beyond the browser, but the tools available to decompile and understand it, and therefore to recognize malicious or vulnerable modules, remain far less mature than those for native code. Recent work has explored the use of Large Language Models (LLMs) for decompilation tasks, as they can infer information such as variable names and types from context, yet they are also prone to hallucinations. In this work, we study how LLMs can contribute to WebAssembly decompilation by employing them in different stages of our pipeline. First, we use a coding agent to extend Ghidra's WebAssembly plugin and develop a tool that converts its output into standard C, obtaining a deterministic static stage that runs without any model. On top of the static stage, we compare three uses of an LLM: a single refinement pass, a loop with compiler feedback, and a loop with test feedback. We evaluate them on 1,131 C functions, each compiled at four optimization levels. The static stage alone raises the share of samples that pass their tests from 13.8% with the original Ghidra plugin to 88.1%. A single refinement pass improves readability but lowers this share to 84.7%, compiler feedback brings it to 88.8%, and test feedback raises it to 97.1%. Overall, the LLM contributes most to correctness when used to build the static stage, whereas at runtime it primarily improves readability and requires a signal of failure to avoid introducing errors.
