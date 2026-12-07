# Implementing AUTOSAR OS Schedule Tables in an OSEK-Compatible Real-Time Operating System

- arXiv ID: `2612.07017v1`
- Authors: Apostolos Georgiadis
- Published: 2026-12-04
- Primary category: `cs.OS`
- Categories: `cs.OS`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2612.07017v1) | [pdf](https://arxiv.org/pdf/2612.07017v1)

## Abstract

OSEK/VDX OS, the operating system standard used in many automotive control units, is event-triggered. Tasks run when other tasks, interrupt routines or alarms activate them. Periodic and time-triggered task sequences have to be built from alarms and counters, which becomes hard to follow as the number of alarms grows. AUTOSAR OS keeps the OSEK programming model and adds Schedule Tables: statically configured timetables that activate tasks and set events at fixed offsets on a counter, and that can be synchronised to a global time base. The goal of this report is to show how Schedule Tables bring time-triggered activation into an event-triggered OSEK kernel, and what an implementation has to take care of. The report describes the semantics of AUTOSAR OS Schedule Tables and their integration into DOSEK, an OSEK-compatible real-time operating system developed for teaching at Hochschule Esslingen, University of Applied Sciences. The implementation adds Schedule Tables and the AUTOSAR counter interface to the event-triggered kernel while keeping its priority-based scheduling. It also introduces a static configuration scheme and an AUTOSAR-conformant file structure. Test applications on a Freescale HCS12 microcontroller showed the expected behaviour for starting, stopping and chaining tables. The work was carried out in 2010 as a bachelor thesis and is presented here in condensed form, with a short retrospective.
