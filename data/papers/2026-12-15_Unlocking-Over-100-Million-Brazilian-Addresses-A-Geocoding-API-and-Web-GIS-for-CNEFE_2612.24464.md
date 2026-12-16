# Unlocking Over 100 Million Brazilian Addresses: A Geocoding API and Web GIS for CNEFE

- arXiv ID: `2612.24464v1`
- Authors: André M. Perez, Eduardo L. T. Baptista, Fernando R. G. Soares
- Published: 2026-12-15
- Primary category: `cs.DB`
- Categories: `cs.DB`, `cs.CY`
- Links: [abs](http://arxiv.org/abs/2612.24464v1) | [pdf](https://arxiv.org/pdf/2612.24464v1)

## Abstract

The Cadastro Nacional de Endereços para Fins Estatísticos (CNEFE) provides nationwide address data, but its distribution as bulk files requires additional infrastructure for interactive use. This paper presents a geocoding API and web GIS combining CNEFE-specific textual matching with PostgreSQL/PostGIS spatial queries. A shared GeoJSON interface supports forward geocoding, reverse geocoding and area search. Sequential tests using São Paulo address samples against the national database of 107 million records yielded 95th-percentile server-side response times of 25-31 ms for reverse geocoding, 439 ms for area search and 666-673 ms for forward geocoding, considering successful requests. Retrieval correctness was 100% for reverse geocoding and area search, 99.26% for canonical forward geocoding and 81.74% for forward queries with street-name perturbations. A household address query illustrates research-oriented spatial exploration. The platform provides a reusable access layer for integrating official address records into research and external applications.
