# Scaling Commonsense Test Oracles: Automatically Mining Testing Commonsense from Mobile App Bug Reports

- arXiv ID: `2612.25981v1`
- Authors: Zheng Ding, Bo Liu, Yanjie Jiang, Yuxia Zhang, Hui Liu
- Published: 2026-12-16
- Primary category: `cs.SE`
- Categories: `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.25981v1) | [pdf](https://arxiv.org/pdf/2612.25981v1)

## Abstract

Detecting functional bugs in mobile applications remains challenging because reliable test oracles are often unavailable. Prior studies have shown that testing commonsense, i.e., behavioral expectations that users naturally take for granted, can provide useful oracle knowledge. However, such knowledge is still largely constructed through manual analysis, limiting its scale and behavioral coverage. In this work, we present AutoTestSense, an automated approach for mining reusable testing commonsense from mobile app bug reports. AutoTestSense first extracts structured instance-level commonsense rules that capture the behavioral expectation violated by a reported failure together with its applicable context. It then groups semantically related rules and uses LLM-based generalization and consolidation to derive reusable generalized rules while preserving meaningful context-specific conditions. During testing, relevant rules are retrieved according to the observed execution context and supplied as external behavioral knowledge to existing LLM-based GUI bug-detection techniques. Applying AutoTestSense to 4,634 real-world bug reports from 868 Android applications yields 1,399 generalized commonsense rules.Human evaluation shows that these rules faithfully capture the behavioral expectations underlying their source bugs and are generally judged to represent valid, reusable testing commonsense. Comparison with prior manual analysis further supports the quality of the automatically extracted rules and shows that AutoTestSense can complement manual analysis by identifying additional reusable commonsense.We additionally augment three LLM-based GUI bug-detection techniques under two MLLM backbones with the mined knowledge.Across all evaluated configurations, commonsense augmentation increases true positives while reducing false positives, with F1 improvements of 8--28 percentage points.
