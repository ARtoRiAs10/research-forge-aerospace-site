# DyFlow: Learning Motion-aware Representations for Vision-Language-Action Flow Policies

- Paper: [2612.35065](https://arxiv.org/abs/2612.35065v1)
- Authors: Qiyu Sun, Zhewen Zhang, Xun Liu, Tianli Feng, JingXu, Yang Tang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Vision-Language-Action (VLA) models have recently achieved remarkable success in robotic manipulation. However, most existing methods either ignore explicit manipulation dynamics or require adjacent observations to learn motion representations during training, which are unavailable at inference time, resulting in a train--inference mismatch and suboptimal policy learning. To address this issue, we propose DyFlow, a Dynamics-aware Flow policy that explicitly models manipulation dynamics while preserving train--inference consistency. DyFlow first pretrains a semantic--motion disentangled representation learner to extract motion-centric representations from adjacent observations. The learned motion knowledge is then distilled into the VLA policy through a set of learnable motion latent queries, enabling motion-aware representation learning from a single observation at inference. Finally, we introduce a dual flow-head architecture for robust action prediction. Extensive experiments on CALVIN, LIBERO, and SIMPLER demonstrate that DyFlow consistently outperforms state-of-the-art VLA baselines. Furthermore, qualitative analyses show that the learned motion representations effectively capture manipulation dynamics, leading to more reliable robotic manipulation.

## Summary (pipeline, original wording)

_No summary generated._
