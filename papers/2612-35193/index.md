# DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision

- Paper: [2612.35193](https://arxiv.org/abs/2612.35193v1)
- Authors: Yonghao Wang, Yunpeng Zhang, Dalong Du, Shuai Shen, Yang Li
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2822
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

JEPA world models learn to predict the consequences of actions in a compact latent space. However, most existing methods focus on short-horizon visual goal reaching. Recent methods combine JEPA with behavior cloning to solve more complex tasks, making it difficult to isolate the contribution of the world model itself. Moreover, the predictive ability of JEPA remains underused during execution, which still relies heavily on the latest observation. We propose DR-JEPA, a lightweight JEPA world model that jointly learns forward and inverse dynamics to build a shared latent space for prediction and control. In this space, DR-JEPA decomposes long-horizon language-conditioned tasks into subgoals and reaches them through inverse dynamics, without imitating expert actions or performing online search. During execution, the forward predictor estimates the robot's current state from executed actions, as in dead reckoning. This estimate, which we call the belief state, is corrected by new observations and guides both subgoal prediction and action generation. The robot can thus continue acting when frames are missing, delayed, or corrupted. With only 30M parameters, a single DR-JEPA model handles all 40 tasks across four LIBERO suites and is further validated on OGBench and Push-T. Even with one image every 50 steps, twice the subgoal horizon, it still achieves 75.7% average success on LIBERO. Under stale camera streams in LIBERO-VPro, it achieves the highest success rate (58.9%) among vision-language-action models and world action models, using only a single camera. Code is available at https://anonymous.4open.science/r/DR-JEPA.

## Summary (pipeline, original wording)

- **Problem:** However, most existing methods focus on short-horizon visual goal reaching.
- **Method:** We propose DR-JEPA, a lightweight JEPA world model that jointly learns forward and inverse dynamics to build a shared latent space for prediction and control.
- **Key result:** With only 30M parameters, a single DR-JEPA model handles all 40 tasks across four LIBERO suites and is further validated on OGBench and Push-T.
- **Claimed novelty:** This estimate, which we call the belief state, is corrected by new observations and guides both subgoal prediction and action generation.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, most existing methods focus on short-horizon visual goal reaching.; Moreover, the predictive ability of JEPA remains underused during execution, which still relies heavily on the latest observation.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35193v1
- **Key numbers:**
  - 30 reported value (M) — With only 30M parameters, a single DR-JEPA model handles all 40 tasks across four LIBERO suites and is further validated on OGBench and Push-T. (source: https://arxiv.org/abs/2612.35193v1)
  - 40 reported value — With only 30M parameters, a single DR-JEPA model handles all 40 tasks across four LIBERO suites and is further validated on OGBench and Push-T. (source: https://arxiv.org/abs/2612.35193v1)
  - 50 reported value — Even with one image every 50 steps, twice the subgoal horizon, it still achieves 75.7% average success on LIBERO. (source: https://arxiv.org/abs/2612.35193v1)
  - 75.7 reported value (%) — Even with one image every 50 steps, twice the subgoal horizon, it still achieves 75.7% average success on LIBERO. (source: https://arxiv.org/abs/2612.35193v1)
  - 58.9 reported value (%) — Under stale camera streams in LIBERO-VPro, it achieves the highest success rate (58.9%) among vision-language-action models and world action models, using only a single camera. (source: https://arxiv.org/abs/2612.35193v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose DR-JEPA, a lightweight JEPA world model that jointly learns forward and inverse dynamics to build a shared latent space for prediction and control.; This estimate, which we call the belief state, is corrected by new observations and guides both subgoal prediction and action generation.; Even with one image every 50 steps, twice the subgoal horizon, it still achieves 75.7% average success on LIBERO.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
