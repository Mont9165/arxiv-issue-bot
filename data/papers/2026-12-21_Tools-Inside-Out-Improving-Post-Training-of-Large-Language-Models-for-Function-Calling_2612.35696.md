# Tools Inside-Out: Improving Post-Training of Large Language Models for Function Calling

- arXiv ID: `2612.35696v1`
- Authors: Kaisheng Liang
- Published: 2026-12-21
- Primary category: `cs.CL`
- Categories: `cs.CL`, `cs.LG`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.35696v1) | [pdf](https://arxiv.org/pdf/2612.35696v1)

## Abstract

Function calling is a core capability of large language model (LLM) agents, enabling them to interact with external tools. A key challenge is deciding whether any available tool can fulfill the user request, especially when a tool looks relevant but cannot fulfill it. We investigate post-training for direct function calling and find that supervised fine-tuning (SFT) substantially improves accuracy, with limited further gains from DPO or GRPO. After SFT, the model may still call a tool that looks relevant but cannot fulfill the request. We propose Tools Inside-Out (TIO), a two-stage post-training framework that selects examples from the existing training data through Reason-Filtered Replay and adds new refusal examples through Hard-Negative Refusals. To reinforce correct tool use, we prompt the model to reason through training requests, and we replay only the call outputs from correct responses. To reduce erroneous calls, we replace usable tools with look-alikes that cannot fulfill the same requests and train the model to make no call. Experiments on Llama and Qwen models show that TIO improves single-turn accuracy on BFCL under both LoRA and full-parameter fine-tuning. For example, on Llama-3.2-3B-Instruct, our two-stage training improves accuracy from 62.6% on the original model to 75.0%, the highest score among the methods compared.
