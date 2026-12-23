# Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs

- Paper: [2612.30683](https://arxiv.org/abs/2612.30683v1)
- Authors: Hua Hu, Zikang Zhou, Chengtai Cao, Peiliang Li, Xiaozhi Chen, Jianping Wang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #33 · Score: 0.2958
- Topics: Aerodynamics & CFD, UAV & Autonomy, Guidance, Navigation & Control

## Abstract

World-Action Models (WAMs) built on Diffusion Transformers (DiTs) have become a powerful framework for embodied control, generating actions by denoising action tokens conditioned on visual world states. Across diverse visual conditioning layouts, existing WAMs typically ground action prediction through dense action-to-world attention at every DiT layer. This raises an underexplored question: which visual tokens do noisy action tokens attend to during denoising? Analyzing WAMs under mainstream conditioning layouts, we find that dense conditioning often becomes homogenized across depth and task phases, and frequently anchors on task-irrelevant regions rather than action-relevant physical cues. To make visual grounding adaptive, we introduce Progressive Sparse Forcing (PSF), a general action-to-world conditioning framework that converts dense visual-context aggregation into active visual focusing. PSF couples a depth-decaying sparsity schedule with an end-to-end learned action-world router, forcing noisy action tokens to select denoising-relevant visual context from the original training objective. On robotic manipulation, PSF improves closed-loop success on LIBERO and substantially strengthens zero-shot spatial robustness on LIBERO-Plus. On autonomous driving, it improves long-horizon planning performance across 4K-100K training clips from the PhysicalAI-AV dataset. Beyond accuracy, PSF reaches strong performance with fewer action denoising steps and reduces inference computation via sparse conditioning.

## Summary (pipeline, original wording)

- **Problem:** World-Action Models (WAMs) built on Diffusion Transformers (DiTs) have become a powerful framework for embodied control, generating actions by denoising action tokens conditioned on visual world states.
- **Method:** To make visual grounding adaptive, we introduce Progressive Sparse Forcing (PSF), a general action-to-world conditioning framework that converts dense visual-context aggregation into active visual focusing.
- **Key result:** On robotic manipulation, PSF improves closed-loop success on LIBERO and substantially strengthens zero-shot spatial robustness on LIBERO-Plus.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** PhysicalAI-AV
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30683v1
- **Key numbers:**
  - 4 reported value (K) — On autonomous driving, it improves long-horizon planning performance across 4K-100K training clips from the PhysicalAI-AV dataset. (source: https://arxiv.org/abs/2612.30683v1)
  - 100 reported value (K) — On autonomous driving, it improves long-horizon planning performance across 4K-100K training clips from the PhysicalAI-AV dataset. (source: https://arxiv.org/abs/2612.30683v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: World-Action Models (WAMs) built on Diffusion Transformers (DiTs) have become a powerful framework for embodied control, generating actions by denoising action tokens conditioned on visual world states.; Analyzing WAMs under mainstream conditioning layouts, we find that dense conditioning often becomes homogenized across depth and task phases, and frequently anchors on task-irrelevant regions rather than action-relevant ; To make visual grounding adaptive, we introduce Progressive Sparse Forcing (PSF), a general action-to-world conditioning framework that converts dense visual-context aggregation into active visual focusing.; On robotic manipulation, PSF improves closed-loop success on LIBERO and substantially strengthens zero-shot spatial robustness on LIBERO-Plus.; Beyond accuracy, PSF reaches strong performance with fewer action denoising steps and reduces inference computation via sparse conditioning.
- Inputs: paper abstract and metadata; dataset: PhysicalAI-AV
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
