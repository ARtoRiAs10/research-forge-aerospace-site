# GFC: Geometry-First Corruption for Generative Imitation Learning

- Paper: [2612.31145](https://arxiv.org/abs/2612.31145v1)
- Authors: Sheng Liu, Yanhao Huang, Heng Zhang, Fan Ye, Arash Ajoudani, Ding Zhao, Xiaocong Li
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.2853
- Topics: Aerodynamics & CFD, Aeroacoustics, Orbital Mechanics, Guidance, Navigation & Control

## Abstract

Generative policies model expressive action distributions for robotic manipulation, but standard Gaussian corruption does not explicitly account for dependencies across the action horizon. To address this issue, we propose \textbf{G}eometry-\textbf{F}irst \textbf{C}orruption (GFC), which generates noisy trajectories by applying random deformations to a trajectory-level Riemannian metric. The metric captures action geometry and temporal coupling and is further refined using cross-segment predictive responses to structured perturbations. At each forward step, a random self-adjoint field deforms the metric through a matrix exponential, and a metric-gradient flow induces trajectory motion without an additional coordinate-noise draw. This connects demonstration geometry along the action horizon with stochastic corruption across successive noising steps. We derive path-wise bounds on trajectory motion and predictive response, and specify reverse-learning objectives and requirements for the terminal source distribution. Experiments in simulation and on real robots demonstrate improved trajectory quality and policy performance. More broadly, GFC offers a stochastic-geometric approach to generative modeling, allowing learned data structure to shape the corruption process itself.

## Summary (pipeline, original wording)

- **Problem:** Generative policies model expressive action distributions for robotic manipulation, but standard Gaussian corruption does not explicitly account for dependencies across the action horizon.
- **Method:** To address this issue, we propose \textbf{G}eometry-\textbf{F}irst \textbf{C}orruption (GFC), which generates noisy trajectories by applying random deformations to a trajectory-level Riemannian metric.
- **Key result:** Experiments in simulation and on real robots demonstrate improved trajectory quality and policy performance.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31145v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address this issue, we propose \textbf{G}eometry-\textbf{F}irst \textbf{C}orruption (GFC), which generates noisy trajectories by applying random deformations to a trajectory-level Riemannian metric.; At each forward step, a random self-adjoint field deforms the metric through a matrix exponential, and a metric-gradient flow induces trajectory motion without an additional coordinate-noise draw.; This connects demonstration geometry along the action horizon with stochastic corruption across successive noising steps.; We derive path-wise bounds on trajectory motion and predictive response, and specify reverse-learning objectives and requirements for the terminal source distribution.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
