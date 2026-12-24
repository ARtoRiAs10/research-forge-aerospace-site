# DashFORL: Stabilizing and Accelerating Contact-Rich First-Order Reinforcement Learning

- Paper: [2612.39249](https://arxiv.org/abs/2612.39249v1)
- Authors: Derek Fan, Ben Gu, Thomas Chun Fai Lee, David Ologan, Aaron M. Johnson
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #53 · Score: 0.2929
- Topics: Guidance, Navigation & Control, ML for Flight Dynamics, UAV & Autonomy

## Abstract

Zeroth-order reinforcement learning (ZORL) algorithms such as Proximal Policy Optimization (PPO) treat simulators as black boxes. First-order reinforcement learning (FORL) methods instead backpropagate through differentiable simulators to obtain low-variance analytic policy gradients. However, FORL has historically struggled with stability, scalability, and training speed, especially on contact-rich tasks. We first analyze common pitfalls in differentiating through collision detection and contact solvers. Next, to address these issues, we propose DashFORL, a training framework spanning simulator, learning algorithm, and network architecture improvements. Its accompanying algorithm, BatchSHAC, extends Short-Horizon Actor-Critic (SHAC) with truncated batching, to improve its state coverage, and includes modern reinforcement learning architectures and training practices that stabilize its networks. Finally, DashFORL is ablated and benchmarked on standard locomotion and manipulation tasks in MuJoCo Playground, demonstrating a severalfold reduction in training time relative to previous ZORL and FORL algorithms.

## Summary (pipeline, original wording)

- **Problem:** However, FORL has historically struggled with stability, scalability, and training speed, especially on contact-rich tasks.
- **Method:** Next, to address these issues, we propose DashFORL, a training framework spanning simulator, learning algorithm, and network architecture improvements.
- **Key result:** Next, to address these issues, we propose DashFORL, a training framework spanning simulator, learning algorithm, and network architecture improvements.
- **Claimed novelty:** First-order reinforcement learning (FORL) methods instead backpropagate through differentiable simulators to obtain low-variance analytic policy gradients.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, FORL has historically struggled with stability, scalability, and training speed, especially on contact-rich tasks.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39249v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: First-order reinforcement learning (FORL) methods instead backpropagate through differentiable simulators to obtain low-variance analytic policy gradients.; We first analyze common pitfalls in differentiating through collision detection and contact solvers.; Next, to address these issues, we propose DashFORL, a training framework spanning simulator, learning algorithm, and network architecture improvements.; Finally, DashFORL is ablated and benchmarked on standard locomotion and manipulation tasks in MuJoCo Playground, demonstrating a severalfold reduction in training time relative to previous ZORL and FORL algorithms.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
