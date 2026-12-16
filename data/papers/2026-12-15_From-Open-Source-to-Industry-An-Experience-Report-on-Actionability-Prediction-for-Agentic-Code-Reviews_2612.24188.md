# From Open Source to Industry: An Experience Report on Actionability Prediction for Agentic Code Reviews

- arXiv ID: `2612.24188v1`
- Authors: Xiaoping Yu, Jirat Pasuksmit, Patanamon Thongtanunam, Minwoo Jeong, Ming Wu
- Published: 2026-12-15
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.24188v1) | [pdf](https://arxiv.org/pdf/2612.24188v1)

## Abstract

Agentic code review tools can generate review comments at scale, but it remains unclear how often developers act on these comments and whether such responses can be predicted at review time. Using an LLM-based semantic linkage method, we analyze 10,000 review comments from open-source software (OSS) projects and 12,000 comments from Atlassian internal repositories. We find that 32.8%--52.2% of comments with definitive labels are actioned, with observed responses often extending beyond the reviewed code location. We then evaluate actionability prediction models and find that fine-tuned models achieve performance comparable to strong zero-shot LLMs while generally producing fewer false alarms. Finally, we show that prediction-based quality gateways can retain most actioned comments while filtering a portion of non-actioned comments. On random OSS test splits, the best gateway averages 95.2% actioned retention and 22.3% non-actioned filtering under the 95% validation-recall policy. Our results demonstrate the feasibility of using actionability prediction to support filtering of agentic review comments and provide lessons for transferring models from open-source projects to industrial settings.
