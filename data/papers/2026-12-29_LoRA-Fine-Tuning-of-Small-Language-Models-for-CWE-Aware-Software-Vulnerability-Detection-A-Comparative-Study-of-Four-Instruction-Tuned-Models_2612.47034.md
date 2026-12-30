# LoRA Fine-Tuning of Small Language Models for CWE-Aware Software Vulnerability Detection: A Comparative Study of Four Instruction-Tuned Models

- arXiv ID: `2612.47034v1`
- Authors: Chamara Vishwajith, Viranga Weerabandara, Kavindu Rathnayaka, Dheera Warnakulasuriya
- Published: 2026-12-29
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.47034v1) | [pdf](https://arxiv.org/pdf/2612.47034v1)

## Abstract

Software vulnerability detection at function level remains a high-value but unreliable target for deep learning, and large language models that improve accuracy are often too costly or too slow for CI/CD pipelines, on-premise audits, or regulated environments. We fine-tune four general-purpose instruction-tuned small language models (SLMs), Qwen2.5-1.5B-Instruct, Gemma-2-2B-it, Llama-3.2-1B-Instruct, and SmolLM2-1.7B-Instruct, with one LoRA adapter each on a CWE-enriched C/C++ corpus derived from DiverseVul, and evaluate every model before and after fine-tuning on the same fixed 200-sample held-out test set. We report a label-based view (vulnerable/safe verdict and CWE exact match) and a semantic-similarity view (Sentence-BERT cosine similarity and BERTScore F1). Averaged across the four models, fine-tuning raises classification accuracy by 15.4 percentage points over the parseable subsets (from 6.8% to 63.6% when all 200 items are scored and unparseable outputs count as wrong), mean cosine similarity from 0.523 to 0.785, and mean BERTScore F1 from 0.816 to 0.937. CWE exact-match accuracy rises from 0.0% to an average of 25.75%, with a best of 40.0% for Gemma-2-2B-it. No fine-tuned model exceeds the F1 of a trivial always-vulnerable predictor (0.697), although three of four clearly exceed its accuracy and precision. GPT-4o-mini, evaluated without fine-tuning as an external reference, attains the highest coarse F1 (0.7229) among the fine-tuned and reference conditions but a CWE exact-match accuracy of only 8.5%. Much of the gain reflects learning the output format, and the results describe relative responsiveness to a shared fine-tuning recipe rather than deployment-grade detection accuracy.
