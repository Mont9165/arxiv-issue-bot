# OPAQUE-Nets: Optimizing Prescriptive Analytics Queries with Constrained Neural Networks

- arXiv ID: `2612.26405v1`
- Authors: Martin Moesmann, Matthias Boehm, Torben Bach Pedersen
- Published: 2026-12-16
- Primary category: `cs.DB`
- Categories: `cs.DB`
- Links: [abs](http://arxiv.org/abs/2612.26405v1) | [pdf](https://arxiv.org/pdf/2612.26405v1)

## Abstract

Prescriptive analytics turns data into decisions by solving large and complex constrained optimization problems. Systems for in-database prescriptive analytics compile declarative optimization queries into Mixed-Integer Linear Programs (MILPs), whose solving often dominates query cost. Yet MILP solvers and recent Machine Learning (ML) heuristics struggle with large-scale problems and low-latency optimization requests. We introduce OPAQUE-Nets as a general framework for learned parametric query optimization of Prescriptive Analytics Queries (PAQs). A PAQ is an optimization query template whose instantiations generate a recurring workload of similar MILPs across data inputs and parameters. Our framework encodes MILPs as bipartite graphs and trains a constrained neural network: a graph neural network with a self-supervised loss and a novel polytope projection layer, scaled via incremental, distributed computation. At inference, each prediction yields a plan for an iterative search algorithm that finds close-to-optimal solutions early, with an eventual optimality guarantee. Compared to state-of-the-art ML heuristics, OPAQUE-Nets models are easier to train and handle over an order of magnitude more variables and constraints than previously shown, while achieving a ~2.4x to ~51x smaller optimality gap over time than the Gurobi solver.
