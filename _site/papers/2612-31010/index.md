# Learning-Based Cost Functions for Improved Autonomous Navigation in Confined Terrains

- Paper: [2612.31010](https://arxiv.org/abs/2612.31010v1)
- Authors: Anton Pollak, Fabio Hübel, Pascal Roth, Jonas Frey, Cesar Cadena, Marco Hutter
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.2750
- Topics: Guidance, Navigation & Control, UAV & Autonomy, ML for Flight Dynamics

## Abstract

Navigation through confined terrains, such as narrow corridors or cluttered environments, poses a significant challenge for trajectory planners. Both gradient- and sampling-based planners depend on carefully tuned, terrain-aware cost functions to avoid local minima. However, designing such terms manually is brittle, environment-specific, and hard to scale. In this work, we present a gradient-based planner that backpropagates through a learned, differentiable Forward Dynamics Model (FDM) to optimize finite-horizon action sequences for a legged robot. To reduce sensitivity to local minima without manual cost design, we introduce an Iterations-to-go (I2G) model, a small neural network that predicts the number of solver iterations remaining until successful convergence, given the initial trajectory, a height scan, and the goal. We use I2G as an auxiliary objective and differentiate it with respect to the action sequence, providing a geometry-conditioned optimization signal. I2G is trained without manual labels, but rather, they are automatically derived from the planner's optimization traces. On simulation and real-world datasets, our method improves open-loop success on hard-to-reach goals by up to 54% over Model Predictive Path Integral Control (MPPI) and up to 26% over the improved Cross Entropy Method (iCEM) at a 250-iteration budget. In closed-loop simulation deployment in confined scenarios, the GradPlanner with I2G outperforms MPPI. We additionally verify this behavior on a real robot in two example scenarios. Our results suggest that optimizer-derived self-supervision is a viable and principled alternative to hand-crafted cost engineering in confined terrain navigation. Project page: https://acpoll.github.io/research/learning-based-cost-functions/

## Summary (pipeline, original wording)

- **Problem:** Navigation through confined terrains, such as narrow corridors or cluttered environments, poses a significant challenge for trajectory planners.
- **Method:** In this work, we present a gradient-based planner that backpropagates through a learned, differentiable Forward Dynamics Model (FDM) to optimize finite-horizon action sequences for a legged robot.
- **Key result:** To reduce sensitivity to local minima without manual cost design, we introduce an Iterations-to-go (I2G) model, a small neural network that predicts the number of solver iterations remaining until successful convergence, given the initial trajectory, a height scan, and the goal.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, designing such terms manually is brittle, environment-specific, and hard to scale.; To reduce sensitivity to local minima without manual cost design, we introduce an Iterations-to-go (I2G) model, a small neural network that predicts the number of solver iterations remaining until successful convergence, given the initial trajectory, a height scan, and the goal.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31010v1
- **Key numbers:**
  - 54 reported value (%) — On simulation and real-world datasets, our method improves open-loop success on hard-to-reach goals by up to 54% over Model Predictive Path Integral Control (MPPI) and up to 26% over the improved Cros (source: https://arxiv.org/abs/2612.31010v1)
  - 26 reported value (%) — On simulation and real-world datasets, our method improves open-loop success on hard-to-reach goals by up to 54% over Model Predictive Path Integral Control (MPPI) and up to 26% over the improved Cros (source: https://arxiv.org/abs/2612.31010v1)
  - 250 reported value — On simulation and real-world datasets, our method improves open-loop success on hard-to-reach goals by up to 54% over Model Predictive Path Integral Control (MPPI) and up to 26% over the improved Cros (source: https://arxiv.org/abs/2612.31010v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: design, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we present a gradient-based planner that backpropagates through a learned, differentiable Forward Dynamics Model (FDM) to optimize finite-horizon action sequences for a legged robot.; To reduce sensitivity to local minima without manual cost design, we introduce an Iterations-to-go (I2G) model, a small neural network that predicts the number of solver iterations remaining until successful convergence,; We use I2G as an auxiliary objective and differentiate it with respect to the action sequence, providing a geometry-conditioned optimization signal.; On simulation and real-world datasets, our method improves open-loop success on hard-to-reach goals by up to 54% over Model Predictive Path Integral Control (MPPI) and up to 26% over the improved Cross Entropy Method (iC; We additionally verify this behavior on a real robot in two example scenarios.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
