# Res-JEPA: Residual Prediction for Latent World Modeling

- Paper: [2612.30832](https://arxiv.org/abs/2612.30832v1)
- Authors: Dongao Cai, Bohan Hou, Jiahua Dong, Jiuning Gu, Xianjing Han, Na Zheng, Jianfei Yang, Xuemeng Song
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #59 · Score: 0.2643
- Topics: Aerodynamics & CFD

## Abstract

Latent world models enable visual goal-conditioned planning by predicting future latent representations conditioned on candidate action sequences. Existing latent world models typically predict complete future latent representations entangling persistent scene content with action-induced changes and making it less direct to focus on the changes that determine task progress. To address this limitation, we propose Res-JEPA, a latent world model built on residual latent dynamics modeling, which retains the current representation and explicitly predicts action-conditioned latent residuals. To enhance action-related residual representation learning, we introduce Dual-Residual Action Grounding and Vision-Driven Dual-Level Physical Grounding. The former recovers executed actions from both observed latent differences and predicted latent residuals, while the latter jointly supervises observed latent representations and predicted residuals with vision-derived physical states and their changes, respectively. Across four visual goal-conditioned planning benchmarks, Res-JEPA achieves an average success rate of 92.20%, with particularly strong gains in 3D object manipulation: 95.40% success on OGBench-Cube, exceeding Delta-JEPA by 16.13 percentage points.

## Summary (pipeline, original wording)

- **Problem:** Latent world models enable visual goal-conditioned planning by predicting future latent representations conditioned on candidate action sequences.
- **Method:** To address this limitation, we propose Res-JEPA, a latent world model built on residual latent dynamics modeling, which retains the current representation and explicitly predicts action-conditioned latent residuals.
- **Key result:** Across four visual goal-conditioned planning benchmarks, Res-JEPA achieves an average success rate of 92.20%, with particularly strong gains in 3D object manipulation: 95.40% success on OGBench-Cube, exceeding Delta-JEPA by 16.13 percentage points.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** To address this limitation, we propose Res-JEPA, a latent world model built on residual latent dynamics modeling, which retains the current representation and explicitly predicts action-conditioned latent residuals.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30832v1
- **Key numbers:**
  - 92.2 reported value (%) — Across four visual goal-conditioned planning benchmarks, Res-JEPA achieves an average success rate of 92.20%, with particularly strong gains in 3D object manipulation: 95.40% success on OGBench-Cube,  (source: https://arxiv.org/abs/2612.30832v1)
  - 95.4 reported value (%) — Across four visual goal-conditioned planning benchmarks, Res-JEPA achieves an average success rate of 92.20%, with particularly strong gains in 3D object manipulation: 95.40% success on OGBench-Cube,  (source: https://arxiv.org/abs/2612.30832v1)
  - 16.13 reported value (percent) — Across four visual goal-conditioned planning benchmarks, Res-JEPA achieves an average success rate of 92.20%, with particularly strong gains in 3D object manipulation: 95.40% success on OGBench-Cube,  (source: https://arxiv.org/abs/2612.30832v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Latent world models enable visual goal-conditioned planning by predicting future latent representations conditioned on candidate action sequences.; To address this limitation, we propose Res-JEPA, a latent world model built on residual latent dynamics modeling, which retains the current representation and explicitly predicts action-conditioned latent residuals.; To enhance action-related residual representation learning, we introduce Dual-Residual Action Grounding and Vision-Driven Dual-Level Physical Grounding.; Across four visual goal-conditioned planning benchmarks, Res-JEPA achieves an average success rate of 92.20%, with particularly strong gains in 3D object manipulation: 95.40% success on OGBench-Cube, exceeding Delta-JEPA
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
