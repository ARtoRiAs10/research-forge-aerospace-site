# Dynamic Programming Principle and Viscosity Solutions of Hamilton-Jacobi-Bellman Equations for Sub-Diffusions

- Paper: [2612.47124](https://arxiv.org/abs/2612.47124v1)
- Authors: Shuaiqi Zhang, Zhen-Qing Chen
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #60 · Score: 0.3144
- Topics: Aeroacoustics, Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

We study optimal control of stochastic differential equations driven by the sub-diffusion $B_{L_t}$, where $B$ is a Brownian motion in ${\mathbb R}^m$ and $L$ is the inverse of an independent subordinator $S$ that is not a compound Poisson process. Such a system has two clocks: the physical clock $\mathrm dt$ and the operational clock $\mathrm dL_t$. The latter is singular with respect to the Lebesgue measure if $S$ is driftless. The noise evolves on the operational clock, while the drift of the state process and the running cost may involve both clocks. The sub-diffusion $B_{L_t}$ is not Markov, but it becomes Markov when it is adjoined with the overshoot process $S_{L_t}-t$, which is the time remaining until the sub-diffusion moves again. We establish the dynamic programming principle and the regularity of the value function. The overshoot takes values in $[0,\infty)$, and the associated Hamilton-Jacobi-Bellman equation consists of an interior equation and a boundary equation. The interior equation, where the overshoot is positive, is of first order. The boundary equation, where the overshoot is zero, is of second order and contains a nonlocal operator in the overshoot variable. Motivated by the work of Barles and Imbert, we propose a viscosity solution formulation for the Hamilton--Jacobi--Bellman equation, and we prove that the value function is its unique viscosity solution among all continuous functions having at most linear growth. To illustrate the different roles of the interior equation and the boundary equation, we solve explicitly an example with a driftless subordinator, in which reducing the volatility has a positive cost rate in physical time. An optimal control reduces the volatility only when the sub-diffusion is active, and the total cost of this reduction is zero.

## Summary (pipeline, original wording)

- **Problem:** We study optimal control of stochastic differential equations driven by the sub-diffusion $B_{L_t}$, where $B$ is a Brownian motion in ${\mathbb R}^m$ and $L$ is the inverse of an independent subordinator $S$ that is not a compound Poisson process.
- **Method:** Motivated by the work of Barles and Imbert, we propose a viscosity solution formulation for the Hamilton--Jacobi--Bellman equation, and we prove that the value function is its unique viscosity solution among all continuous functions having at most linear growth.
- **Key result:** The overshoot takes values in $[0,\infty)$, and the associated Hamilton-Jacobi-Bellman equation consists of an interior equation and a boundary equation.
- **Claimed novelty:** The interior equation, where the overshoot is positive, is of first order.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The sub-diffusion $B_{L_t}$ is not Markov, but it becomes Markov when it is adjoined with the overshoot process $S_{L_t}-t$, which is the time remaining until the sub-diffusion moves again.
- **Datasets:** MATH
- **Equations (LaTeX):** $B_{L_t}$; $is a Brownian motion in$; $and$
- **Source:** https://arxiv.org/abs/2612.47124v1

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: control
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We study optimal control of stochastic differential equations driven by the sub-diffusion $B_{L_t}$, where $B$ is a Brownian motion in ${\mathbb R}^m$ and $L$ is the inverse of an independent subordinator $S$ that is not; We establish the dynamic programming principle and the regularity of the value function.; The interior equation, where the overshoot is positive, is of first order.; Motivated by the work of Barles and Imbert, we propose a viscosity solution formulation for the Hamilton--Jacobi--Bellman equation, and we prove that the value function is its unique viscosity solution among all continuo; To illustrate the different roles of the interior equation and the boundary equation, we solve explicitly an example with a driftless subordinator, in which reducing the volatility has a positive cost rate in physical ti
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
