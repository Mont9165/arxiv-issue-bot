# Uncovering Device-Effect Authorization Inconsistencies in MCP-Based IoT Systems

- arXiv ID: `2612.05686v1`
- Authors: Boyang Ma, Jinku Li, Ming Li, Jiasi Weng, Yue Zhang
- Published: 2026-12-03
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.CR`
- Links: [abs](http://arxiv.org/abs/2612.05686v1) | [pdf](https://arxiv.org/pdf/2612.05686v1)

## Abstract

The Model Context Protocol (MCP) enables large language model (LLM) agents to interact with Internet of Things (IoT) devices through standardized tools. However, authorizing tool invocations does not necessarily authorize their resulting device effects. Discrepancies in execution paths, operation semantics, and authorization states may produce unauthorized effects, a problem we term device-effect authorization inconsistency. We present MICE, an automated detection framework that recovers tool-to-device execution paths, constructs policy-driven stateful test scenarios, and independently validates observed device effects against authorization policies. Evaluated on 98 benchmark specimens spanning eight authorization issue families, MICE detects all 48 constructed defects without false positives. We further investigate 1,616 candidate GitHub repositories, successfully process 1,524, identify 349 potentially vulnerable repositories, and conduct case studies of real-world BLE and MQTT implementations. Our MQTT experiments reveal that device data may remain accessible beyond requested collection windows and retained commands may reach subsequently connected devices.
