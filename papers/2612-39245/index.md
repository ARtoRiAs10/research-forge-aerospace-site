# Continuous bilevel optimization for optimal sensor placement in structural health monitoring via adjoint-based sensitivity analysis

- Paper: [2612.39245](https://arxiv.org/abs/2612.39245v1)
- Authors: Owais Saleem, Tim Suchan, Volker Schulz, Kathrin Welker
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Robust identification of material parameters from vibration measurements is crucial for the structural health monitoring of civil infrastructure such as bridges. The accuracy of this identification critically depends on the spatial placement of a limited number of sensors, which is constrained by economic and practical factors. In this paper, we present a continuous approach for optimal sensor placement that maximizes the information gained for parameter estimation. We formulate the optimal sensor placement problem for a 1D Euler-Bernoulli beam as a bilevel optimization problem. The inner problem identifies the Young's modulus by partial differential equation-constrained optimization from measurements weighted by the sensor density. The outer problem optimizes a sensor density function to minimize the trace of the inverse Fisher information matrix (the A-optimality criterion), which approximates the average variance of the identified parameters; regions where sensors cannot be placed, e.g., because they are inaccessible or occupied by joints or other equipment, are excluded exactly. The key contribution of this paper is the derivation of continuous adjoint-based gradients for both optimization levels and their verification against finite differences. Numerical experiments show how the optimized layouts depend on the location of the damage and on the sensor budget.

## Summary (pipeline, original wording)

_No summary generated._
