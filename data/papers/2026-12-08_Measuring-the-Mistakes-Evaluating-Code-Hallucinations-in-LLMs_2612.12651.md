# Measuring the Mistakes: Evaluating Code Hallucinations in LLMs

- arXiv ID: `2612.12651v1`
- Authors: Ishan Kavathekar, Sriharini Margapuri, Kritin Maddireddy, Adithya Addepalli Casichetty, Ponnurangam Kumaraguru, Karthik Vaidhyanathan
- Published: 2026-12-08
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.AI`
- Links: [abs](http://arxiv.org/abs/2612.12651v1) | [pdf](https://arxiv.org/pdf/2612.12651v1)

## Abstract

Large Language Models (LLMs) have shown strong capabilities in generating code from natural language, leading to their widespread adoption in modern software development through tools such as GitHub Copilot, Cursor, and Codex. However, these models are prone to generating code that often appears functional but deviates from the user's intended requirement, a phenomenon known as code hallucination. Previous works on code hallucination have primarily examined code generation tasks, leaving other coding tasks underexplored. In this work, we conduct a systematic study of code hallucinations across four coding tasks, including code generation, debugging, refactoring, and editing. Furthermore, to analyze model behavior across programming languages, we study hallucinations in three widely adopted languages used in real-world systems: Python, C++, and Java. Finally, we introduce the Code Reliability Index (CRI), a task-agnostic and language-agnostic metric designed to quantify hallucination severity and code quality to assist practitioners in assessing the reliability of LLMs. Our results reveal that logic hallucinations constitute the majority of failures across tasks, reaching rates as high as 76.4%, while other hallucination types occur at rates of at most 20%. These findings suggest that, despite the widespread integration of LLMs into software development workflows, they remain insufficiently reliable for critical coding tasks, highlighting the need for robust mitigation strategies.
