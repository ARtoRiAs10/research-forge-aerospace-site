# Beam-weighted mirror surface representation using Hermite-Gauss functions: an alternative to Zernike polynomials

- Paper: [2612.30671](https://arxiv.org/abs/2612.30671v1)
- Authors: F. A. Feldmann, A. Bianchi, A. Soflau, A. Freise, A. C. Green
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.3052
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

High-resolution mirror surface maps are routinely incorporated into optical simulations of interferometers to predict scattering, optical loss, and higher-order mode generation, with particular relevance to the performance of gravitational-wave detectors such as the next-generation Einstein Telescope. These maps are commonly analysed using Zernike polynomials, whose orthogonality over the full mirror aperture does not reflect the Gaussian spatial profile of the cavity eigenmode. We introduce an alternative representation based on Hermite-Gauss modes, with expansion coefficients obtained from a Gaussian-weighted least-squares fit that prioritises the beam region while preserving the measured surface. The method introduces two physically motivated spatial scales: the Hermite-Gauss basis waist and the Gaussian weighting width. Their values are selected based on optical coupling accuracy and found to be robust across truncation orders and independent mirror maps. At fixed truncation order, the combined use of a Hermite-Gauss basis and weighted fitting reduces total optical coupling error in our models by up to five orders of magnitude compared with conventional, uniformly weighted Zernike fitting. It also reduces reconstruction errors within the beam region by approximately a factor of seven. These improvements are consistently observed for mirror maps from Virgo, LIGO, and ETpathfinder, using the simple parameter prescription $w_0=w_b$ and $w_{\mathrm{gauss}}\approx1.4w_b$. The proposed representation therefore provides a compact, physically motivated alternative for modelling mirror surface distortions in precision optical interferometers, particularly when accurate prediction of optical mode coupling is the primary objective.

## Summary (pipeline, original wording)

- **Problem:** High-resolution mirror surface maps are routinely incorporated into optical simulations of interferometers to predict scattering, optical loss, and higher-order mode generation, with particular relevance to the performance of gravitational-wave detectors such as the next-generation Einstein Telescope.
- **Method:** We introduce an alternative representation based on Hermite-Gauss modes, with expansion coefficients obtained from a Gaussian-weighted least-squares fit that prioritises the beam region while preserving the measured surface.
- **Key result:** At fixed truncation order, the combined use of a Hermite-Gauss basis and weighted fitting reduces total optical coupling error in our models by up to five orders of magnitude compared with conventional, uniformly weighted Zernike fitting.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $w_0=w_b$; $w_{\mathrm{gauss}}\approx1.4w_b$
- **Source:** https://arxiv.org/abs/2612.30671v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: High-resolution mirror surface maps are routinely incorporated into optical simulations of interferometers to predict scattering, optical loss, and higher-order mode generation, with particular relevance to the performan; We introduce an alternative representation based on Hermite-Gauss modes, with expansion coefficients obtained from a Gaussian-weighted least-squares fit that prioritises the beam region while preserving the measured surf; At fixed truncation order, the combined use of a Hermite-Gauss basis and weighted fitting reduces total optical coupling error in our models by up to five orders of magnitude compared with conventional, uniformly weighte; It also reduces reconstruction errors within the beam region by approximately a factor of seven.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
