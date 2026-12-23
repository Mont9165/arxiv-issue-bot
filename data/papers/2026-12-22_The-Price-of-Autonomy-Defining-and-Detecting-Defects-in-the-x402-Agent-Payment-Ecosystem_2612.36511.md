# The Price of Autonomy: Defining and Detecting Defects in the x402 Agent Payment Ecosystem

- arXiv ID: `2612.36511v1`
- Authors: Shijian Chen, Zexu Wang, Shuohan Wu, Catherine C. Liu, Jing Cai, Ting Chen, Xiaohu Yang, Jiachi Chen
- Published: 2026-12-22
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.36511v1) | [pdf](https://arxiv.org/pdf/2612.36511v1)

## Abstract

x402 is an emerging payment protocol designed for large language model (LLM)-powered agents. It integrates payments into standard HTTP interactions: an HTTP 402 response asks the agent to pay, and the agent retries the request after completing the payment. Since its launch in 2025, x402 has rapidly developed into an active agent-payment ecosystem, processing over 100 million payments. As x402 is increasingly adopted in paid agent workflows, implementation defects in this payment may directly lead to financial loss. However, the code-level risks associated with x402 remain poorly understood. To address this gap, we conduct the first empirical study of x402 agent-payment defects. Starting from 545 x402-related GitHub repositories and 178,961 development artifacts, we identify 90 unique defect-evidence artifacts from 37 repositories. We then apply open card sorting to classify these artifacts into nine defect categories, revealing recurring problems such as missing payment bindings and settlement inconsistencies. Building on these defect categories, we design PaySem, a detector that combines static program analysis with LLM-assisted semantic review. PaySem extracts code-level facts from x402 implementations, connects them in a payment-flow graph, and slices the graph to expose candidate instances of the nine defects. LLM agents then review each slice for payment-path coherence and category fit, while deterministic checks confirm reportable findings. On the curated dataset, PaySem confirms 82 true positives among 90 known defects, achieving 96.5% precision, 91.1% recall, and a 93.7% F1 score. In a large-scale run over an expanded top-300 repository set, PaySem reports 85 new issues, 77 of which are manually validated by the authors. By the submission date, developers had acknowledged 16 reports and fixed the corresponding code in 11 projects.
