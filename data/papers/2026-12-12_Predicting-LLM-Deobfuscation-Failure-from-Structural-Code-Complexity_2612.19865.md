# Predicting LLM Deobfuscation Failure from Structural Code Complexity

- arXiv ID: `2612.19865v1`
- Authors: Sebastian Raubitzek, Ammara Zamir, David Schmidt, Philip König, Paolo Falcarin, Claudio Lucchese, Kevin Mallinger, Sebastian Schrittwieser
- Published: 2026-12-12
- Primary category: `cs.CR`
- Categories: `cs.CR`, `cs.LG`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.19865v1) | [pdf](https://arxiv.org/pdf/2612.19865v1)

## Abstract

Large language models (LLMs) are increasingly used for reverse engineering native binaries, raising concerns about the effectiveness of code obfuscation against automated analysis. Existing studies have evaluated how successfully LLMs reconstruct obfuscated programs, but provide limited insight into the structural properties associated with deobfuscation failure. In this work, we investigate whether structural code-complexity measurements can help predict when LLM-based deobfuscation fails, before a reverse-engineering attempt is performed. We reuse a benchmark of C programs protected with single and layered Tigress transformations and combine the recorded deobfuscation outcomes with complexity measurements derived from the corresponding code samples. We formulate deobfuscation failure prediction as a binary classification problem using 56 structural features and train a CatBoost classifier using the deobfuscation outcomes obtained with Binary Ninja (Binja). For the Binary Ninja setting, the dataset contains 12,372 samples, of which 27.06% correspond to failed deobfuscation attempts. The classifier achieves a mean balanced accuracy of 0.8660, failure recall of 0.8215, and failure PR-AUC of 0.8786. We further use SHAP analysis to identify the structural features and value ranges associated with successful and failed deobfuscation. Our findings show that, within the evaluated benchmark, structural code complexity provides useful information for predicting LLM deobfuscation outcomes, allowing us to study resistance at the level of individual protected programs rather than relying only on the obfuscation techniques applied. Failed deobfuscation, and thus higher resistance, is associated with code and decision logic concentrated in single large functions, many conditional statements and compound conditions, few explicit loops, and few parameters per function.
