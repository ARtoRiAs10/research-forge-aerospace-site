# TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation

- Paper: [2612.39639](https://arxiv.org/abs/2612.39639v1)
- Authors: Xingting Li, Yifan Han, Yue Yuan, Wei Hou, Han Liu, Congsheng Xu, Chuqiao Lyu, Shoujie Li, Wenbo Ding
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #58 · Score: 0.2919
- Topics: Aerodynamics & CFD, Hypersonics

## Abstract

Contact-rich dexterous manipulation requires accurate geometric alignment and fine-grained multi-finger force regulation, yet single-view 3D policies suffer from hand self-occlusion and lack direct contact feedback. Existing visual-tactile methods often omit full 3D hand morphology or pool visual and tactile features globally, failing to link fingertip forces with local object geometry. We present TacSpace, a language-conditioned, hand-anchored 3D visual-tactile policy framework. Using forward kinematics, TacSpace samples the articulated hand surface into both the RGB-D scene cloud and three-axis fingertip tactile cloud in a shared robot-base frame, completing occluded hand geometry while establishing shared 3D anchors for spatially aligned scene and tactile encoding. It then fuses language, robot state, and global observations into a base condition to query local visual-tactile features at these anchors, and injects the retrieved features via a gated residual into flow-matching action generation, coupling finger-level contact feedback with nearby object surfaces. Across six real-world contact-rich tasks, a single multi-task TacSpace policy achieves a 77.8% mean success rate, outperforming the strongest baseline by 13.4 percentage points and generalizing across zero-shot and few-shot out-of-distribution variations. Ablations and counterfactual analyses confirm higher 3D hand-target accuracy and stable contact-phase predictions under occlusion. Project page and videos are available at https://tacspace2026.github.io.

## Summary (pipeline, original wording)

- **Problem:** Contact-rich dexterous manipulation requires accurate geometric alignment and fine-grained multi-finger force regulation, yet single-view 3D policies suffer from hand self-occlusion and lack direct contact feedback.
- **Method:** We present TacSpace, a language-conditioned, hand-anchored 3D visual-tactile policy framework.
- **Key result:** Contact-rich dexterous manipulation requires accurate geometric alignment and fine-grained multi-finger force regulation, yet single-view 3D policies suffer from hand self-occlusion and lack direct contact feedback.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Existing visual-tactile methods often omit full 3D hand morphology or pool visual and tactile features globally, failing to link fingertip forces with local object geometry.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39639v1
- **Key numbers:**
  - 77.8 reported value (%) — Across six real-world contact-rich tasks, a single multi-task TacSpace policy achieves a 77.8% mean success rate, outperforming the strongest baseline by 13.4 percentage points and generalizing across (source: https://arxiv.org/abs/2612.39639v1)
  - 13.4 reported value (percent) — Across six real-world contact-rich tasks, a single multi-task TacSpace policy achieves a 77.8% mean success rate, outperforming the strongest baseline by 13.4 percentage points and generalizing across (source: https://arxiv.org/abs/2612.39639v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present TacSpace, a language-conditioned, hand-anchored 3D visual-tactile policy framework.; It then fuses language, robot state, and global observations into a base condition to query local visual-tactile features at these anchors, and injects the retrieved features via a gated residual into flow-matching actio; Across six real-world contact-rich tasks, a single multi-task TacSpace policy achieves a 77.8% mean success rate, outperforming the strongest baseline by 13.4 percentage points and generalizing across zero-shot and few-s
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
