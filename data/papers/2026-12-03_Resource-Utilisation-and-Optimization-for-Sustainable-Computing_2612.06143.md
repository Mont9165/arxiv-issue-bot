# Resource Utilisation and Optimization for Sustainable Computing

- arXiv ID: `2612.06143v1`
- Authors: Mayank Patel, Minal Bhise
- Published: 2026-12-03
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.06143v1) | [pdf](https://arxiv.org/pdf/2612.06143v1)

## Abstract

Scientific, smart city, and modern IoT applications continuously generate enormous amounts of heterogeneous data at high velocity. For most scientific experiments, the dataset schema is not known in advance. Traditional database management systems cannot handle real-time data loading to keep up with data generation speeds unless provided with more resources. Therefore, the data is initially stored in raw formats to reduce the storage time. The in-situ engines process queries directly on the raw data, eliminating the need to load data. However, in-situ engines suffer from high query execution time (QET) due to the necessity of parsing raw data each time increasing CPU resource utilization & energy requirements. A comprehensive study of the problems faced during raw data query processing like reparsing, heterogeneous data, high QET for online analytical processing (OLAP) queries are presented here. It discusses raw data processing flow & architecture, which explains the operations that must be performed on raw data to increase data maturity, reduce QET, and redundant resource utilization. The techniques and tools developed by researchers to resolve classified raw data processing challenges are presented in this work. After analyzing each problem category, the open issues related to raw data query processing have been identified and discussed. The efficient utilization of available resources is the core idea of most techniques. Cloud based data processing also requires optimal allocation of resources to reduce application running costs. Therefore, identifying resources needed by a query for Cloud based systems is crucial. A focused literature survey on resource utilization techniques has been done to understand how to monitor resource utilization by employing available tools to optimize required resources or maximize the utilization of existing resources for raw data query processing.
