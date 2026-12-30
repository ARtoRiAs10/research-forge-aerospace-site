# Optimization on Affine-Transversal Hilbert Submanifolds: Part II -- Applications to Inextensible Elastic Rods

- Paper: [2612.46651](https://arxiv.org/abs/2612.46651v1)
- Authors: Yongcun Song, Luhao Xue, Xiaoming Yuan, Hangrui Yue
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We focus on the large-displacement equilibrium problem of inextensible elastic rods and translate the theoretical foundations established in [37] into a concrete and efficient algorithm for a specific optimization problem on a given affine-transversal Hilbert submanifold. A continuous-discrete-algebraic computational paradigm is proposed, and each task needs meticulous design in collaboration with the theory in [37]. In particular, the affine-transversal properties of the submanifold, the constructed projection and retraction, and the projection-induced metric are carried over consistently from function-space theory to the design of finite-element discretizations and solvers for the resulting numerical algebraic systems in finite-dimensional spaces. We show how to design a matrix-form Riemannian trust-region method, and apply it to cantilever and clamped-clamped rod benchmarks for the torsion-free dead-load problem, as well as to illustrative extensions involving nonconservative loading, dynamical problems, and torsional effects. With the theory in [37], the Riemannian trust-region method preserves feasibility with respect to the discrete constraints, inherits the metric scaling, and implements the associated algebraic operations through explicit matrices. These features make it numerically efficient; fast convergence in millisecond-scale CPU times and robust numerical behavior under mesh refinement are observed in our experiments. Moreover, close agreement with the physically realistic rod configurations is also observed. These encouraging results affirmatively validate the advantages of the theoretical foundations in [37], particularly the discrete feasibility-preserving feature, for optimization problems on affine-transversal Hilbert submanifolds. It also becomes promising to consider truly real-time algorithms for emerging applications of this kind in industry.

## Summary (pipeline, original wording)

_No summary generated._
