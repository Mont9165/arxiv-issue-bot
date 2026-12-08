# DecompilAI: Training LLM Decompilers on Behaviour, Not Tests

- arXiv ID: `2612.11061v1`
- Authors: Shreyas Avadhoot Gosavi
- Published: 2026-12-07
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.CR`, `cs.LG`
- Links: [abs](http://arxiv.org/abs/2612.11061v1) | [pdf](https://arxiv.org/pdf/2612.11061v1)

## Abstract

Large language models (LLMs) now rewrite decompiler output into readable C, and they are trained and evaluated by whether that C compiles and passes a function's shipped tests. We show that this signal is weak: on HumanEval-Decompile, 8-33% of the outputs of five open models that pass every shipped test still behave differently from the original function on other inputs. We present DecompilAI, a test-free behaviour checker that uses no predefined or human-written test cases. It runs the original and the candidate side by side on seeded, type-aware inputs and a coverage-guided corpus, under sanitizers, and compares return values, written memory, reachable heap objects and printed output. Finding no divergence is evidence of agreement on the inputs tried, not a proof of equivalence. Comparing each of 164 functions with itself raises no false alarm, and the checker finds 41% of the injected bugs that the shipped tests miss. A cheap setting of the same checker is fast enough to serve as a reinforcement learning reward; of the outputs it accepts, 0.86-2.2% are rejected by the full setting. Using it as the only reward, six hours of GRPO with LoRA on a single L4 GPU raise Decaf-Gen-1.3B from 27.1% to 41.2% of the 656 HumanEval-Decompile prompts with no divergence found (+14.1 points; +13.6 after removing six evaluation functions found copied into the training data). The share of test-passing outputs that diverge falls from 33% to 11%. A second run with a different seed and prompt order reaches 41.8%. On FreshCode, a new set of 227 C functions (908 prompts) from repositories created after the evaluated models were released, the trained model goes from 13.4% to 25.8%. With options for structs and callees, added after these experiments, the checker can check 67% of 5,000 real functions from AnghaBench (65% against their gcc -O2 binaries), up from 2.8%. We release the checker under Apache-2.0.
