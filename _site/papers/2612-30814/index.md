# Equipment-Aware Whole-Body Learning for Humanoid Maneuvering of Nonholonomic Wheeled Equipment

- Paper: [2612.30814](https://arxiv.org/abs/2612.30814v1)
- Authors: Mingyu Wu, Xueyan Oh, U-Xuan Tan
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #56 · Score: 0.2666
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, Hypersonics

## Abstract

Hospitals and industrial facilities use manually operated wheeled equipment to move people and supplies. A humanoid could use existing handles for transport if it can guide the equipment accurately through confined spaces. Steering around a fixed axle requires the robot to apply a turning moment while stepping with the handle. We propose equipment-aware whole-body learning, in which the robot interacts physically with simulated equipment and receives rewards for tracking its motion. The deployed policy follows equipment commands using robot-side observations and grasp inputs, without equipment-motion feedback. The training model combines a single ground contact per wheel with load-proportional rolling resistance. Across 48 simulation conditions, the policy raised success at the primary threshold from 7.0% for the best-performing external baseline to 70.0%. On a physical wheelchair, mean absolute heading change was about 92% lower than for the external baseline. Wheel-model ablations showed improved turn tracking with the combined model. The turn-tracking benefit carried over to an industrial trolley using the wheelchair policies without fine-tuning.

## Summary (pipeline, original wording)

- **Problem:** Hospitals and industrial facilities use manually operated wheeled equipment to move people and supplies.
- **Method:** We propose equipment-aware whole-body learning, in which the robot interacts physically with simulated equipment and receives rewards for tracking its motion.
- **Key result:** Across 48 simulation conditions, the policy raised success at the primary threshold from 7.0% for the best-performing external baseline to 70.0%.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30814v1
- **Key numbers:**
  - 48 reported value — Across 48 simulation conditions, the policy raised success at the primary threshold from 7.0% for the best-performing external baseline to 70.0%. (source: https://arxiv.org/abs/2612.30814v1)
  - 7.0 reported value (%) — Across 48 simulation conditions, the policy raised success at the primary threshold from 7.0% for the best-performing external baseline to 70.0%. (source: https://arxiv.org/abs/2612.30814v1)
  - 70.0 reported value (%) — Across 48 simulation conditions, the policy raised success at the primary threshold from 7.0% for the best-performing external baseline to 70.0%. (source: https://arxiv.org/abs/2612.30814v1)
  - 92 reported value (%) — On a physical wheelchair, mean absolute heading change was about 92% lower than for the external baseline. (source: https://arxiv.org/abs/2612.30814v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Steering around a fixed axle requires the robot to apply a turning moment while stepping with the handle.; We propose equipment-aware whole-body learning, in which the robot interacts physically with simulated equipment and receives rewards for tracking its motion.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
