# LLM Refactoring for Pythonic Code: The Case of List Comprehension

- arXiv ID: `2612.09369v1`
- Authors: Nanthit Temkulkiat, Olivier Nourry, Chaiyong Ragkhitwetsagul, Morakot Choetkiertikul, Raula Gaikovina Kula, Yoshiki Higo
- Published: 2026-12-06
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.09369v1) | [pdf](https://arxiv.org/pdf/2612.09369v1)

## Abstract

Recent advances in Generative AI (GenAI) technologies, such as Large Language Models (LLMs), have greatly improved automated code refactoring, offering the potential to refactor non-idiomatic Python code into more concise and readable forms. In the Python community, writing "Pythonic" code (i.e., code that follows idiomatic patterns such as list comprehensions) is a widely accepted convention that emphasizes clarity and conciseness. Leveraging ChatGPT helps developers reduce the manual effort for code writing, but it is unknown how well it can properly implement idiomatic code. This study presents early results from a qualitative exploration of how effectively ChatGPT (GPT-4o) can refactor non-Pythonic code into idiomatic Python, with a particular focus on idiomatic list comprehensions. Our results show that ChatGPT is highly consistent and largely correct in applying list comprehensions, and it always grounds its explanations in the specific code elements it changes. However, our manual analysis reveals a more surprising gap: in 60% of the files, ChatGPT's explanation never connects the refactoring to a higher-level rationale such as readability, performance, or maintainability, meaning the model can consistently perform a correct idiomatic transformation without ever articulating why it matters. This disconnect between correct action and articulated intent, rather than the refactoring accuracy itself, is the central finding of this early-results study, and it motivates a research agenda with six research questions to outline future research directions on improving the explainability of GenAI-driven refactoring. As GenAI technologies become more intertwined with developer workflows, understanding how to evaluate generated idiomatic refactoring will be key to quality AI-assisted software evolution.
