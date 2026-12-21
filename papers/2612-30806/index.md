# Hierarchical CNNs for Imbalanced Galaxy Morphology Classification in SDSS Images

- Paper: [2612.30806](https://arxiv.org/abs/2612.30806v1)
- Authors: Clara Valle, Carlos Dafonte, Manuel G. Penedo, Minia Manteiga
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.2747
- Topics: Structures & Composites

## Abstract

Studies on SDSS galaxy classification have explored multiple image classification strategies, such as different CNN-based approaches, with increasing levels of detail. However, research in astronomy using CNNs faces several limitations, including a frequent reliance on large pretrained architectures, which require substantial computational resources. In addition, these models tend to achieve extremely low accuracy for similar and underrepresented classes, such as cigar-shaped and edge-on galaxies, which negatively impacts overall model performance. To address these challenges, we propose a hierarchical CNN framework structurally aligned with the data distribution of the Galaxy Zoo 2 (GZ2) dataset. First, a discriminator model predicts the most general morphology, which is then used to determine more detailed classes through two specialized submodels. On the five-class GZ2 task, the framework reaches 96.4% overall accuracy and an F1 score of 0.93 for the underrepresented cigar-shaped class. It outperforms a flat CNN of equal capacity (94.0% and 0.87) and is competitive with a retrained pretrained hierarchical model (97.1% and 0.92), with 2.6 times fewer operations and CPU or GPU training. While developed for galaxy morphology classification, the proposed hierarchical framework (discriminator + specialized models) could be applicable to other image classification problems with a similar hierarchical label structure, although this has not been tested here.

## Summary (pipeline, original wording)

- **Problem:** However, research in astronomy using CNNs faces several limitations, including a frequent reliance on large pretrained architectures, which require substantial computational resources.
- **Method:** To address these challenges, we propose a hierarchical CNN framework structurally aligned with the data distribution of the Galaxy Zoo 2 (GZ2) dataset.
- **Key result:** In addition, these models tend to achieve extremely low accuracy for similar and underrepresented classes, such as cigar-shaped and edge-on galaxies, which negatively impacts overall model performance.
- **Claimed novelty:** First, a discriminator model predicts the most general morphology, which is then used to determine more detailed classes through two specialized submodels.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, research in astronomy using CNNs faces several limitations, including a frequent reliance on large pretrained architectures, which require substantial computational resources.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30806v1
- **Key numbers:**
  - 96.4 reported value (%) — On the five-class GZ2 task, the framework reaches 96.4% overall accuracy and an F1 score of 0.93 for the underrepresented cigar-shaped class. (source: https://arxiv.org/abs/2612.30806v1)
  - 0.93 reported value — On the five-class GZ2 task, the framework reaches 96.4% overall accuracy and an F1 score of 0.93 for the underrepresented cigar-shaped class. (source: https://arxiv.org/abs/2612.30806v1)
  - 94.0 reported value (%) — It outperforms a flat CNN of equal capacity (94.0% and 0.87) and is competitive with a retrained pretrained hierarchical model (97.1% and 0.92), with 2.6 times fewer operations and CPU or GPU training (source: https://arxiv.org/abs/2612.30806v1)
  - 0.87 reported value — It outperforms a flat CNN of equal capacity (94.0% and 0.87) and is competitive with a retrained pretrained hierarchical model (97.1% and 0.92), with 2.6 times fewer operations and CPU or GPU training (source: https://arxiv.org/abs/2612.30806v1)
  - 97.1 reported value (%) — It outperforms a flat CNN of equal capacity (94.0% and 0.87) and is competitive with a retrained pretrained hierarchical model (97.1% and 0.92), with 2.6 times fewer operations and CPU or GPU training (source: https://arxiv.org/abs/2612.30806v1)
  - 0.92 reported value — It outperforms a flat CNN of equal capacity (94.0% and 0.87) and is competitive with a retrained pretrained hierarchical model (97.1% and 0.92), with 2.6 times fewer operations and CPU or GPU training (source: https://arxiv.org/abs/2612.30806v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: application
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: To address these challenges, we propose a hierarchical CNN framework structurally aligned with the data distribution of the Galaxy Zoo 2 (GZ2) dataset.; First, a discriminator model predicts the most general morphology, which is then used to determine more detailed classes through two specialized submodels.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
