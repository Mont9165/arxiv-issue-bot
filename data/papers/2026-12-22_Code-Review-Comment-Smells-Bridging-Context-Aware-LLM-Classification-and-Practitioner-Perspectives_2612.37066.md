# Code Review Comment Smells: Bridging Context-Aware LLM Classification and Practitioner Perspectives

- arXiv ID: `2612.37066v1`
- Authors: Şükrü Eren Gökırmak, Semih Çağlar, Eray Tüzün
- Published: 2026-12-22
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.37066v1) | [pdf](https://arxiv.org/pdf/2612.37066v1)

## Abstract

Context: Code review comment smells are recurring patterns of low-quality feedback. Detecting them may require the surrounding discussion. Objective: We investigate how review context, exemplar selection, and retrieval-augmented generation (RAG) affect smell detection and how practitioners perceive our taxonomy. Method: We evaluated three large language models on 448 manually labeled OpenStack Nova comments, reporting median macro-F1 across five runs per configuration. We surveyed 43 practitioners about our taxonomy of six smells and three useful intents. Results: Adding replies to the diff-only baseline raised macro-F1 for GPT-5-mini (0.4244 to 0.4521) and LLaMA-3.3 (0.3908 to 0.4221), but not for DeepSeek-V4-Pro. Including other pull request threads unconditionally reduced performance. Limiting them to 15 comments with referential keywords outperformed replies alone in seven of twelve comparisons. Neither manual nor BM25-based exemplar selection reliably outperformed zero-shot prompting. RAG did not improve macro-F1 in our configuration. In our survey, 86.0% endorsed the taxonomy for human comments and 72.1% for automated comments. Asked to select one or both proposed tools, 83.7% chose real-time feedback on draft comments. Conclusions: Review tools should prioritize detecting Incorrect and Vague comments. These were the most common smells that a majority rated negatively, yet our best classifier typically labeled them as useful.
