# LatentBFM: A Latent-Predictive Behavioral Foundation Model for Zero-Shot Humanoid Whole-Body Control

- Paper: [2612.39159](https://arxiv.org/abs/2612.39159v1)
- Authors: Zeru Zhao, Junhao Li, Yujun Liang, Yuzhi Jiang, Aoyang Li, Han Ding, Lijun Zhu
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #26 · Score: 0.3289
- Topics: Guidance, Navigation & Control, Orbital Mechanics

## Abstract

Behavioral Foundation Models (BFMs) unify pose goals, motion tracking, and reward-driven humanoid control under one promptable policy. However, existing unsupervised RL BFMs largely rely on Forward-Backward (FB) representations, whose contrastive objective and strong orthonormality constraints can limit latent expressivity in high-DoF whole-body control. We propose LatentBFM, which replaces FB with TD-JEPA to jointly learn state and task representations by predicting future latent features, relaxing heavy orthonormality constraints for a physically richer latent space. Extending TD-JEPA online, however, introduces a new challenge: under loose orthonormality, the latent space is non-isotropic and continuously drifts as the policy evolves, mismatching online training prompts and test-time zero-shot inference. We resolve this with a shared reference metric $M_{\mathrm{ref}}$ across training and inference to build a unified zero-shot interface with smoothly weighted reward readout. In 29-DoF Unitree G1 simulation, LatentBFM holds 270 of 300 pose goals versus 241 for UFO-192M and lowers joint tracking error from $8.85^\circ$ to $8.02^\circ$ despite training on fewer motions. Against UFO with its official WR10 readout, LatentBFM cuts velocity RMSE by $39.3\%$, raises mean reward across 42 skills by $16.34\%$, and achieves $2.17\times$ the squat depth range. It retains lower RMSE under all eight dynamics perturbations. The same frozen policy runs at 50 Hz on a physical Unitree G1 across all three interfaces, with close sim-to-real agreement and no on-robot policy updates.

## Summary (pipeline, original wording)

- **Problem:** However, existing unsupervised RL BFMs largely rely on Forward-Backward (FB) representations, whose contrastive objective and strong orthonormality constraints can limit latent expressivity in high-DoF whole-body control.
- **Method:** We propose LatentBFM, which replaces FB with TD-JEPA to jointly learn state and task representations by predicting future latent features, relaxing heavy orthonormality constraints for a physically richer latent space.
- **Key result:** In 29-DoF Unitree G1 simulation, LatentBFM holds 270 of 300 pose goals versus 241 for UFO-192M and lowers joint tracking error from $8.85^\circ$ to $8.02^\circ$ despite training on fewer motions.
- **Claimed novelty:** Extending TD-JEPA online, however, introduces a new challenge: under loose orthonormality, the latent space is non-isotropic and continuously drifts as the policy evolves, mismatching online training prompts and test-time zero-shot inference.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, existing unsupervised RL BFMs largely rely on Forward-Backward (FB) representations, whose contrastive objective and strong orthonormality constraints can limit latent expressivity in high-DoF whole-body control.; Extending TD-JEPA online, however, introduces a new challenge: under loose orthonormality, the latent space is non-isotropic and continuously drifts as the policy evolves, mismatching online training prompts and test-time zero-shot inference.
- **Datasets:** MATH
- **Equations (LaTeX):** $M_{\mathrm{ref}}$; $8.85^\circ$; $8.02^\circ$
- **Source:** https://arxiv.org/abs/2612.39159v1
- **Key numbers:**
  - 29 reported value — In 29-DoF Unitree G1 simulation, LatentBFM holds 270 of 300 pose goals versus 241 for UFO-192M and lowers joint tracking error from $8.85^\circ$ to $8.02^\circ$ despite training on fewer motions. (source: https://arxiv.org/abs/2612.39159v1)
  - 270 reported value — In 29-DoF Unitree G1 simulation, LatentBFM holds 270 of 300 pose goals versus 241 for UFO-192M and lowers joint tracking error from $8.85^\circ$ to $8.02^\circ$ despite training on fewer motions. (source: https://arxiv.org/abs/2612.39159v1)
  - 300 reported value — In 29-DoF Unitree G1 simulation, LatentBFM holds 270 of 300 pose goals versus 241 for UFO-192M and lowers joint tracking error from $8.85^\circ$ to $8.02^\circ$ despite training on fewer motions. (source: https://arxiv.org/abs/2612.39159v1)
  - 241 reported value — In 29-DoF Unitree G1 simulation, LatentBFM holds 270 of 300 pose goals versus 241 for UFO-192M and lowers joint tracking error from $8.85^\circ$ to $8.02^\circ$ despite training on fewer motions. (source: https://arxiv.org/abs/2612.39159v1)
  - 192 reported value (M) — In 29-DoF Unitree G1 simulation, LatentBFM holds 270 of 300 pose goals versus 241 for UFO-192M and lowers joint tracking error from $8.85^\circ$ to $8.02^\circ$ despite training on fewer motions. (source: https://arxiv.org/abs/2612.39159v1)
  - 8.85 reported value — In 29-DoF Unitree G1 simulation, LatentBFM holds 270 of 300 pose goals versus 241 for UFO-192M and lowers joint tracking error from $8.85^\circ$ to $8.02^\circ$ despite training on fewer motions. (source: https://arxiv.org/abs/2612.39159v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose LatentBFM, which replaces FB with TD-JEPA to jointly learn state and task representations by predicting future latent features, relaxing heavy orthonormality constraints for a physically richer latent space.; We resolve this with a shared reference metric $M_{\mathrm{ref}}$ across training and inference to build a unified zero-shot interface with smoothly weighted reward readout.; Against UFO with its official WR10 readout, LatentBFM cuts velocity RMSE by $39.3\%$, raises mean reward across 42 skills by $16.34\%$, and achieves $2.17\times$ the squat depth range.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
