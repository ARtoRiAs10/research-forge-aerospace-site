# CPS-Aware Robustness Evaluation of Camera Perception in Autonomous Driving

- Paper: [2612.39590](https://arxiv.org/abs/2612.39590v1)
- Authors: Cheng Chen, Xiangwei Zhou, Xugui Zhou
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.3115
- Topics: UAV & Autonomy, Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Camera-based perception in autonomous driving is a cyber-physical interface whose outputs are consumed by downstream planning and control. The relevance of a perception error to these consumers depends on its magnitude, direction, and operating context. Although existing diagnostics characterize errors in specific settings, it remains unclear how consistently defense gains persist across perception tasks, attacks, defenses, and environmental conditions, and where substantial residual errors concentrate within each task. This paper presents an empirical robustness study of camera perception in autonomous driving from a cyber-physical systems (CPS) perspective, organized by reusable principles for selecting error diagnostics, conditioning variables, and baseline comparisons. We apply them to traffic sign detection, lead vehicle distance estimation, and lane line prediction under stochastic, digital, and physical attacks and four defense families, using real driving data and weather-controlled simulation. We report distance error by range bin, signed distance bias, lane error by prediction horizon, and interaction residuals for weather and attacks. Short-range distance MAE under APGD is 3.7 times the overall value, and fog combined with APGD or CAP produces distance errors beyond the additive baseline. Defense gains vary across attacks and operating conditions, while preprocessing and restoration can introduce systematic distance bias. These findings provide an empirical basis for comparing perception defenses by their residual error profiles and prioritizing operating conditions for downstream controller validation.

## Summary (pipeline, original wording)

- **Problem:** Camera-based perception in autonomous driving is a cyber-physical interface whose outputs are consumed by downstream planning and control.
- **Method:** This paper presents an empirical robustness study of camera perception in autonomous driving from a cyber-physical systems (CPS) perspective, organized by reusable principles for selecting error diagnostics, conditioning variables, and baseline comparisons.
- **Key result:** Short-range distance MAE under APGD is 3.7 times the overall value, and fog combined with APGD or CAP produces distance errors beyond the additive baseline.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Although existing diagnostics characterize errors in specific settings, it remains unclear how consistently defense gains persist across perception tasks, attacks, defenses, and environmental conditions, and where substantial residual errors concentrate within each task.
- **Limitations:** Although existing diagnostics characterize errors in specific settings, it remains unclear how consistently defense gains persist across perception tasks, attacks, defenses, and environmental conditions, and where substantial residual errors concentrate within each task.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39590v1
- **Key numbers:**
  - 3.7 reported value — Short-range distance MAE under APGD is 3.7 times the overall value, and fog combined with APGD or CAP produces distance errors beyond the additive baseline. (source: https://arxiv.org/abs/2612.39590v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, prediction, diagnostic
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Camera-based perception in autonomous driving is a cyber-physical interface whose outputs are consumed by downstream planning and control.; This paper presents an empirical robustness study of camera perception in autonomous driving from a cyber-physical systems (CPS) perspective, organized by reusable principles for selecting error diagnostics, conditioning; We apply them to traffic sign detection, lead vehicle distance estimation, and lane line prediction under stochastic, digital, and physical attacks and four defense families, using real driving data and weather-controlle; We report distance error by range bin, signed distance bias, lane error by prediction horizon, and interaction residuals for weather and attacks.; These findings provide an empirical basis for comparing perception defenses by their residual error profiles and prioritizing operating conditions for downstream controller validation.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
