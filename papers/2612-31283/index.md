# Bernstein Shape Maps for Smooth Soft-Robot Planning with Continuous Clearance Bounds

- Paper: [2612.31283](https://arxiv.org/abs/2612.31283v1)
- Authors: Jahan Zeb Gul
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.2745
- Topics: Guidance, Navigation & Control

## Abstract

Discrete collision checks can miss contact during a soft robot's motion. We couple a fitted tensor Bernstein shape map with smooth activation planning and an interval bound over continuous time and every segment of its predicted polygonal body. Coefficient differences bound shape derivatives; temporal control hulls and subdivision bound swept motion. The independently fitted map predicts 100 centerline nodes from three activations. A degree-11 temporal polynomial imposes zero endpoint velocity and acceleration, giving commands that join constant holds with C^2 continuity. On 20,000 held-out archive configurations, coordinate RMSE is 0.0112 mm. Across 96 generated evaluation scenes, refinement reduces median paired jerk by 49.66% relative to the same unrefined polynomial (95% bootstrap interval 47.70-51.76%) and removes 28 sampled collisions. A waypoint-preserving C^2 spline has no sampled collisions but misses the 0.5 mm clearance target in five scenes. The interval rule accepts all 96 refined candidates. Margin/depth tests distinguish candidate clearance from bound conservatism. A separate 96-query bank tests held-out endpoint connections. Median end-to-end sequential planning takes 2.00 s (p95 2.13 s), placing the method in the offline or quasi-static planning regime. The condition covers the learned static polygon. Physical safety requires additional bounds on geometry, radius and tracking error.

## Summary (pipeline, original wording)

- **Problem:** Discrete collision checks can miss contact during a soft robot's motion.
- **Method:** We couple a fitted tensor Bernstein shape map with smooth activation planning and an interval bound over continuous time and every segment of its predicted polygonal body.
- **Key result:** The independently fitted map predicts 100 centerline nodes from three activations.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31283v1
- **Key numbers:**
  - 100 reported value — The independently fitted map predicts 100 centerline nodes from three activations. (source: https://arxiv.org/abs/2612.31283v1)
  - 11 reported value — A degree-11 temporal polynomial imposes zero endpoint velocity and acceleration, giving commands that join constant holds with C^2 continuity. (source: https://arxiv.org/abs/2612.31283v1)
  - 20 reported value — On 20,000 held-out archive configurations, coordinate RMSE is 0.0112 mm. (source: https://arxiv.org/abs/2612.31283v1)
  - 000 reported value — On 20,000 held-out archive configurations, coordinate RMSE is 0.0112 mm. (source: https://arxiv.org/abs/2612.31283v1)
  - 0.0112 reported value — On 20,000 held-out archive configurations, coordinate RMSE is 0.0112 mm. (source: https://arxiv.org/abs/2612.31283v1)
  - 96 reported value — Across 96 generated evaluation scenes, refinement reduces median paired jerk by 49.66% relative to the same unrefined polynomial (95% bootstrap interval 47.70-51.76%) and removes 28 sampled collisions (source: https://arxiv.org/abs/2612.31283v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: efficient, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We couple a fitted tensor Bernstein shape map with smooth activation planning and an interval bound over continuous time and every segment of its predicted polygonal body.; Across 96 generated evaluation scenes, refinement reduces median paired jerk by 49.66% relative to the same unrefined polynomial (95% bootstrap interval 47.70-51.76%) and removes 28 sampled collisions.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
