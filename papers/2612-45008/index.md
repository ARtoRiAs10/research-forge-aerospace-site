# Astro-DSB: Physics-Informed Generative Super-Resolution for Astronomical Imaging Surveys

- Paper: [2612.45008](https://arxiv.org/abs/2612.45008v1)
- Authors: Duo Xu, Yilun Guan, Peter G. Martin, Joshua S. Speagle, Ye Zhu
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3820
- Topics: Aerodynamics & CFD, Aeroacoustics, Guidance, Navigation & Control, ML for Flight Dynamics

## Abstract

Mapping cold Galactic dust across wide sky areas is central to star-formation and cosmic microwave background studies, yet all-sky Planck observations resolve only ~5' while sharper ground-based surveys filter out large angular scales. We present Astro-DSB, a generative super-resolution model based on the Diffusion Schrödinger Bridge that reconstructs sub-beam emission starting directly from the observed low-resolution map. We train our model exclusively on synthetic dust emission from magnetohydrodynamic molecular-cloud simulations and calibrated turbulence fields, using no real-sky pixels. On unseen simulations exposed to a 100 times stronger radiation field, our model recovers 70% of the beam-suppressed power. Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. At 95% catalog purity, it recovers 76% more compact sources than Planck and 24% more than classical maximum-correlation deconvolution, roughly doubles the recovery of cataloged dust clumps, and conserves source flux outside its reconstructed beam. Across all three dust tests, our reconstructions reproduce multiscale filamentary skewness and kurtosis more accurately than the input maps. Without retraining, the model also sharpens Planck 857 GHz toward Herschel 350 micron by a factor of two and partially recovers fine structure from HST toward JWST in M83. However, coherent gain vanishes on faint background-dominated sky and degrades under heavy noise, a small fraction of detected peaks remain unconfirmed, and bright isolated point sources saturate, and so small-scale analyses of our full-sky maps should apply their dust-dominated validity masks.

## Summary (pipeline, original wording)

- **Problem:** However, coherent gain vanishes on faint background-dominated sky and degrades under heavy noise, a small fraction of detected peaks remain unconfirmed, and bright isolated point sources saturate, and so small-scale analyses of our full-sky maps should apply their dust-dominated validity masks.
- **Method:** We present Astro-DSB, a generative super-resolution model based on the Diffusion Schrödinger Bridge that reconstructs sub-beam emission starting directly from the observed low-resolution map.
- **Key result:** Mapping cold Galactic dust across wide sky areas is central to star-formation and cosmic microwave background studies, yet all-sky Planck observations resolve only ~5' while sharper ground-based surveys filter out large angular scales.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, coherent gain vanishes on faint background-dominated sky and degrades under heavy noise, a small fraction of detected peaks remain unconfirmed, and bright isolated point sources saturate, and so small-scale analyses of our full-sky maps should apply their dust-dominated validity masks.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45008v1
- **Key numbers:**
  - 100 reported value — On unseen simulations exposed to a 100 times stronger radiation field, our model recovers 70% of the beam-suppressed power. (source: https://arxiv.org/abs/2612.45008v1)
  - 70 reported value (%) — On unseen simulations exposed to a 100 times stronger radiation field, our model recovers 70% of the beam-suppressed power. (source: https://arxiv.org/abs/2612.45008v1)
  - 217 reported value — Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. (source: https://arxiv.org/abs/2612.45008v1)
  - 220 reported value — Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. (source: https://arxiv.org/abs/2612.45008v1)
  - 5.5 reported value — Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. (source: https://arxiv.org/abs/2612.45008v1)
  - 2.81 reported value — Applied to Planck 217 GHz and tested against Atacama Cosmology Telescope 220 GHz observations, our model sharpens the coherent effective beam from 5.50' to 2.81'. (source: https://arxiv.org/abs/2612.45008v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present Astro-DSB, a generative super-resolution model based on the Diffusion Schrödinger Bridge that reconstructs sub-beam emission starting directly from the observed low-resolution map.; We train our model exclusively on synthetic dust emission from magnetohydrodynamic molecular-cloud simulations and calibrated turbulence fields, using no real-sky pixels.; Without retraining, the model also sharpens Planck 857 GHz toward Herschel 350 micron by a factor of two and partially recovers fine structure from HST toward JWST in M83.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
