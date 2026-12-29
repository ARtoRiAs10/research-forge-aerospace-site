# Astreon: Sensor-Agnostic Self-Supervised Learning for Multi-Band Astronomical Imaging

- Paper: [2612.45362](https://arxiv.org/abs/2612.45362v1)
- Authors: Arnesh Batra, Karthik Gaur, Paras Balani, Ashutosh Ojha, Mywish Anand, Pranath Reddy, Hanna Parul, Sergei Gleyzer
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Astronomical surveys observe the sky at different wavelengths, spatial resolutions, and depths. These differences complicate the transfer of learned representations across instruments, particularly for models that assume a fixed set of photometric bands. We introduce Astreon, a self-supervised learning framework for multi-band astronomical imaging. Astreon encodes each band independently through a shared tokenizer conditioned on its effective wavelength and combines the resulting representations through cross-band attention. This design accommodates variable filter sets and incomplete band coverage within a single architecture. Using LeJEPA, we independently pretrain two models, Astreon-Rubin and Astreon-Roman, on observations from the Vera C. Rubin Observatory and the Nancy Grace Roman Space Telescope, respectively. Each has a 15.8-million-parameter encoder, or about 22 million parameters including the pretraining heads. To the best of our knowledge, Astreon is the first general-purpose astronomical foundation model pretrained on multi-band Roman observations, using approximately 1.5 million sources from commissioning data. We evaluate the frozen representations of both models on galaxy morphology classification, physical property estimation, and structural segmentation using observations from other surveys. On Galaxy10, linear classifiers trained across four filter configurations achieve accuracies of 74.1% with Astreon-Rubin and 74.6% with Astreon-Roman when only the r band is available, compared with 61.4 for AION-1 Base.

## Summary (pipeline, original wording)

_No summary generated._
