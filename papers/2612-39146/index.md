# Learning Multi-Style and Terrain-Aware Humanoid Locomotion via Adaptive Imitated Motion Primitives

- Paper: [2612.39146](https://arxiv.org/abs/2612.39146v1)
- Authors: Irfan Tito Kurniawan, Guanda Li, Wei Zhu, Mitsuhiro Hayashibe
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #28 · Score: 0.3201
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, UAV & Autonomy, ML for Flight Dynamics

## Abstract

Diverse locomotion styles help humanoid robots communicate intent and gain social acceptance. With deep reinforcement learning (DRL), making each style controllable and terrain-adaptive typically requires dedicated rewards, motion data across speeds and terrains, or extra networks and training stages. We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s). The policy adapts each clip to velocity commands and terrain by adjusting its playback rate and adding joint-angle residuals. In simulation, AI-MP reaches 1.89 times each style's nominal speed on average (vs. DeepMimic's 1.42) and 99.8% stair success, with lower imitation error in both cases. Without a reward prescribing the playback rate, the policy learns to raise it both to speed up and to take short, quick steps that fit stair treads. AI-MP shows humanlike energetics, with matched-speed cost of transport 42-50% (flat) and 18-33% (stairs) below end-to-end DRL. Deployed zero-shot on a Unitree G1, AI-MP completes 41 of 42 outdoor stair crossings across seven styles while keeping them distinct.

## Summary (pipeline, original wording)

- **Problem:** Diverse locomotion styles help humanoid robots communicate intent and gain social acceptance.
- **Method:** We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s).
- **Key result:** We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39146v1
- **Key numbers:**
  - 12 reported value — We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s). (source: https://arxiv.org/abs/2612.39146v1)
  - 0.9 reported value — We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s). (source: https://arxiv.org/abs/2612.39146v1)
  - 8.4 reported value (s) — We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s). (source: https://arxiv.org/abs/2612.39146v1)
  - 1.89 reported value — In simulation, AI-MP reaches 1.89 times each style's nominal speed on average (vs. (source: https://arxiv.org/abs/2612.39146v1)
  - 1.42 reported value — DeepMimic's 1.42) and 99.8% stair success, with lower imitation error in both cases. (source: https://arxiv.org/abs/2612.39146v1)
  - 99.8 reported value (%) — DeepMimic's 1.42) and 99.8% stair success, with lower imitation error in both cases. (source: https://arxiv.org/abs/2612.39146v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s).; The policy adapts each clip to velocity commands and terrain by adjusting its playback rate and adding joint-angle residuals.; Without a reward prescribing the playback rate, the policy learns to raise it both to speed up and to take short, quick steps that fit stair treads.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
