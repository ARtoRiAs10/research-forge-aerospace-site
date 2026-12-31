# Heuristics Written by Language Models Rival Foundation Models for Galaxy Morphology

- Paper: [2612.48790](https://arxiv.org/abs/2612.48790v1)
- Authors: Yuan-Sen Ting
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3833
- Topics: ML for Flight Dynamics, Structures & Composites

## Abstract

Learned features replaced hand-built features of galaxy morphology, most recently in foundation models. The two were rarely compared with few labels. Features designed for galaxies were written by hand, so classifiers used few of them. Language-model agents designed a classifier without neural networks. It reads 256 features of an image, each with a written definition. A Gaussian process converts them to Galaxy Zoo votes. Fitted to over 200,000 other galaxies, it compares a new image with 256 of them. The votes answer nine yes-or-no questions of a tree that leads to the ten Galaxy10 DECaLS classes. Labelled training galaxies correct these answers. Before any label, the classifier holds 3760 fitted values, over five orders of magnitude fewer than the largest AION-1 network and over four fewer than the largest GZ Evo network. With 32 labels the catalogue class is among its first two choices for 89 per cent of test galaxies, against 84 for a probe of that network. Our cross-entropy is also lower. The tree and the votes give this lead and also help a network. From 128 to 8192 labels the classifier stays within about three points of this probe in top-2 accuracy. The agents' most elaborate version stays within one point of this probe. The classifier leads probes of AION-1 from 4 to 4096 labels. We show its code, features and example galaxies. For a task of known structure, written features are a second path beside learned ones, economical and open to inspection.

## Summary (pipeline, original wording)

- **Problem:** Learned features replaced hand-built features of galaxy morphology, most recently in foundation models.
- **Method:** We show its code, features and example galaxies.
- **Key result:** It reads 256 features of an image, each with a written definition.
- **Claimed novelty:** Fitted to over 200,000 other galaxies, it compares a new image with 256 of them.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48790v1
- **Key numbers:**
  - 256 reported value — It reads 256 features of an image, each with a written definition. (source: https://arxiv.org/abs/2612.48790v1)
  - 200 reported value — Fitted to over 200,000 other galaxies, it compares a new image with 256 of them. (source: https://arxiv.org/abs/2612.48790v1)
  - 000 reported value — Fitted to over 200,000 other galaxies, it compares a new image with 256 of them. (source: https://arxiv.org/abs/2612.48790v1)
  - 256 reported value — Fitted to over 200,000 other galaxies, it compares a new image with 256 of them. (source: https://arxiv.org/abs/2612.48790v1)
  - 3760 reported value — Before any label, the classifier holds 3760 fitted values, over five orders of magnitude fewer than the largest AION-1 network and over four fewer than the largest GZ Evo network. (source: https://arxiv.org/abs/2612.48790v1)
  - 32 reported value — With 32 labels the catalogue class is among its first two choices for 89 per cent of test galaxies, against 84 for a probe of that network. (source: https://arxiv.org/abs/2612.48790v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Features designed for galaxies were written by hand, so classifiers used few of them.; With 32 labels the catalogue class is among its first two choices for 89 per cent of test galaxies, against 84 for a probe of that network.; We show its code, features and example galaxies.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
