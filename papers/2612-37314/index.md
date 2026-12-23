# Multi-BF: Multi-candidate Beyond-View Vectorized Map Generation

- Paper: [2612.37314](https://arxiv.org/abs/2612.37314v1)
- Authors: Clara Gomez, Alberto Jaenal, Jorge Villagra
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Safe navigation for autonomous driving requires High Definition (HD) maps, representations of the environment that demand high human and data costs during their creation, maintenance and scalability. Recently, learning-based methods provide a less computationally expensive alternative, generating accurate maps through onboard sensor measurements. However, their predictions are restricted to the range of view of the platform, hindering long-range planning. We present Multi-BF, an autoregressive encoder-decoder framework that extends observed vectorized maps beyond the sensor field of view by predicting plausible lane continuations. Our framework first encodes the geometry of the in-view map and then predicts the structure of the lanes beyond the line of sight in several autoregressive decoding steps. The decoder consists in three heads that generate multiple confidence-aware candidates, efficiently dealing with structural uncertainty. Extensive experimentation on vectorized maps from real driving data show that Multi-BF substantially outperforms a classical baseline and its predecessor, BeyondFormer [8]. Further evaluation showcases generalization to unseen geographical domains and robustness to multiple sources of noise, highlighting the potential of Multi-BF for robust beyond-view vectorized mapping. Code is available at https://git-autopia.car.upm-csic.es/multi-bf.

## Summary (pipeline, original wording)

_No summary generated._
