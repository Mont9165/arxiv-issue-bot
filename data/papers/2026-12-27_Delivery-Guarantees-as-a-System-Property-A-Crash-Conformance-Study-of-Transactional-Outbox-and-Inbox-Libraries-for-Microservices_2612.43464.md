# Delivery Guarantees as a System Property: A Crash-Conformance Study of Transactional Outbox and Inbox Libraries for Microservices

- arXiv ID: `2612.43464v1`
- Authors: Serhat Har, Amar Amouri, İsmail Bütün
- Published: 2026-12-27
- Primary category: `cs.SE`
- Categories: `cs.SE`, `cs.DC`
- Links: [abs](http://arxiv.org/abs/2612.43464v1) | [pdf](https://arxiv.org/pdf/2612.43464v1)

## Abstract

Microservices that change a database and notify other services through a message broker often rely on transactional outbox and inbox libraries. These libraries document at-least-once or exactly-once delivery, but the guarantee must hold across the application, library, database and broker. This paper presents an experimental conformance study of thirteen such libraries on five platforms; twelve received verdicts. A harness kills processes at random times and at selected wire-protocol steps and kills brokers, databases and relays. An oracle outside the libraries compares committed orders with consumer effects. It detected the seeded violation in all 155 valid control runs, and all observed effects belonged to committed orders. Losses occurred where a library assumed that the broker held a message it lacked, and in consumer error handling. With CAP's publisher confirms enabled, a publish returned before the confirm, and 45 of 50 messages whose frames did not reach the broker were lost. Under their defaults, Brighter and CAP lost messages although their documentation promises delivery. NServiceBus lost none in the tested cells. In six of seven follow-up cells, error-queue depth overstated the loss. A delivery guarantee is thus a property of the configured system and has to be retested when a component changes.
