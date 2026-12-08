# Practical Binary 1-day Vulnerability Discovery via Binary-to-Source Code Matching

- arXiv ID: `2612.10160v1`
- Authors: Zhipeng Xue, Zhijie Liu, Zhipeng Gao, Yutian Tang, Ling Jiang, Sen Nie, Shi Wu
- Published: 2026-12-07
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.CR`
- Links: [abs](http://arxiv.org/abs/2612.10160v1) | [pdf](https://arxiv.org/pdf/2612.10160v1)

## Abstract

Detecting vulnerabilities in binary code, such as third-party library packages, is an important task, because many software applications are distributed without source code and only release stripped binary packages. Previous studies achieved promising performance on this task by employing the \textit{binary-to-binary} matching techniques. However, \textit{binary-to-binary} matching heavily relies on the availability of a binary vulnerability database, which is hard to obtain and update. For example, the newest binary vulnerability database was constructed in 2025 and only contains around 600 CVEs, severely limiting its practical usage. To address the shortcomings of \textit{binary-to-binary} matching methods, in this study, we propose a \textit{binary-to-source} vulnerability detection approach, \tool, to detect binary vulnerabilities by directly matching binary functions to the CVE-related source code. Specifically, \tool first trains a binary-to-source alignment model to retrieve possible vulnerabilities for the binary functions. Following that, it uses a context-aware vulnerability filter to alleviate the false positive problem and uses an LLM-based validator to further distinguish patched and unpatched cases. The evaluation results demonstrate that \tool outperforms the state-of-the-art baseline, BinaryAI, by 25.0\%, 9.5\%, and 18.0\% in Precision, Recall, and F1 score, respectively. Our practical case study shows that \tool successfully detects two newly exploited vulnerabilities, highlighting its practicality and effectiveness in real-world applications.
