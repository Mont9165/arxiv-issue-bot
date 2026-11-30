# RoboFACTS: A Declarative Experiment Design Framework for Multi-Robot Trials in Simulation and on Hardware

- arXiv ID: `2611.35798v1`
- Authors: Alejandro Lorite-Mora
- Published: 2026-11-26
- Primary category: `cs.RO`
- Categories: `cs.RO`, `cs.SE`
- Links: [abs](http://arxiv.org/abs/2611.35798v1) | [pdf](https://arxiv.org/pdf/2611.35798v1)

## Abstract

Results in multi-robot research come from trials, in simulation and with physical robots. The conditions of each trial are often tracked by hand, so a trial that did not run as declared can still count as evidence and change the reported result without anyone noticing. We present RoboFACTS (Factors, A Contract, and checked Trials in Simulation and on hardware), a declarative experiment design framework. The researcher declares the factors of an experiment, their levels, and the fields that every trial must record. The framework plans the trials that are still missing, checks the setup before each trial and the recording after it, and counts only the trials that pass, in simulation and on hardware. We evaluated it with ROS 2 in four studies, in our laboratory with a quadruped robot and small drones and in simulation. In the laboratory, the checks rejected trials whose software had exited normally, and counting them would have raised the measured error of one condition by 7%. With faults injected on real robots and in simulated teams of up to 20 robots, the checks refused every faulty attempt, and in the teams the record named the faulty robot in almost every case. Faults that no working check covered were counted and changed the result. The share of laboratory recordings with a complete record rose from 6.3% to 86.2%, in part because no contract existed before. Large language models (LLMs) matched the requested design in every declaration but not in every free-form script, and an LLM coding agent declared and ran a new experiment from the documentation alone. A counted trial can be wrong only in a factor that no working check covers, and every failure we observe becomes a new check. The framework is open source, and its core fits any experiment that software runs, because it needs only a command that starts the experiment, a recorder, and a script for each check.
