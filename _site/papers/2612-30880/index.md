# MAGI v1.0: Fast multi-stage Monte Carlo particle simulations via a conditional variational autoencoder

- Paper: [2612.30880](https://arxiv.org/abs/2612.30880v1)
- Authors: Francesco Monastra, Marco Pietrosanto, Giuseppe Angora, Stefano Cavuoti, Francesco Fenu, Simone Lotti, Matteo Perri
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.2810
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control

## Abstract

Monte Carlo simulation time of the particle induced background in high-energy detectors is heavily dominated by transporting primary particles far from the sensitive volumes. This computational ballast limits achievable statistics and recurs at every design iteration. Recording and resampling particles on a smaller boundary surface mitigates the cost, yet a finite recorded sample caps the statistical gain and introduces correlations and biases upon reuse. We present MAGI (Multivariate Autoencoder for particle Generative Inference), an open-source conditional variational autoencoder (cVAE) in its v1.0 release that learns the joint distribution of species, energy, position, and direction of particles crossing a spherical surface in a Geant4 mass model. MAGI then generates crossings that are injected into the inner geometry to remove the need for repeated outer transport. Energy is modeled as a gated mixture of a rational-quadratic spline-flow continuum and line components at fixed energies, paired with a learned conditional coupling flow as the latent prior. Across multi-stage benchmarks spanning different fluxes and geometries, v1.0.0 achieves detector-level closures of $R=1.00\pm0.01$ and $R=1.01\pm0.02$ in standard regimes, statistical amplifications from 145 to 12175, and single-simulation speed-ups from 2.0 to 247 (with net speed-ups reaching up to 190 at $10^3$ times the training exposure). In more demanding regimes, we observe a $7\,\%$ deficit for decay-chain models (within $95\,\%$ confidence intervals) and a pooled excess of $10\,\%$ and $7\,\%$ across two detector channels, tracing these limitations to prior--posterior mismatch, conditional independence of crossings from the same primary, position--direction coupling, and initialisation variance that guide future architectural developments.

## Summary (pipeline, original wording)

- **Problem:** Monte Carlo simulation time of the particle induced background in high-energy detectors is heavily dominated by transporting primary particles far from the sensitive volumes.
- **Method:** We present MAGI (Multivariate Autoencoder for particle Generative Inference), an open-source conditional variational autoencoder (cVAE) in its v1.0 release that learns the joint distribution of species, energy, position, and direction of particles crossing a spherical surface in a Geant4 mass model.
- **Key result:** This computational ballast limits achievable statistics and recurs at every design iteration.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In more demanding regimes, we observe a $7\,\%$ deficit for decay-chain models (within $95\,\%$ confidence intervals) and a pooled excess of $10\,\%$ and $7\,\%$ across two detector channels, tracing these limitations to prior--posterior mismatch, conditional independence of crossings from the same primary, position--direction coupling, and initialisation variance that guide future architectural developments.
- **Datasets:** none
- **Equations (LaTeX):** $R=1.00\pm0.01$; $R=1.01\pm0.02$; $10^3$
- **Source:** https://arxiv.org/abs/2612.30880v1
- **Key numbers:**
  - 1.0 reported value — Across multi-stage benchmarks spanning different fluxes and geometries, v1.0.0 achieves detector-level closures of $R=1.00\pm0.01$ and $R=1.01\pm0.02$ in standard regimes, statistical amplifications f (source: https://arxiv.org/abs/2612.30880v1)
  - 1.01 reported value — Across multi-stage benchmarks spanning different fluxes and geometries, v1.0.0 achieves detector-level closures of $R=1.00\pm0.01$ and $R=1.01\pm0.02$ in standard regimes, statistical amplifications f (source: https://arxiv.org/abs/2612.30880v1)
  - 145 reported value — Across multi-stage benchmarks spanning different fluxes and geometries, v1.0.0 achieves detector-level closures of $R=1.00\pm0.01$ and $R=1.01\pm0.02$ in standard regimes, statistical amplifications f (source: https://arxiv.org/abs/2612.30880v1)
  - 12175 reported value — Across multi-stage benchmarks spanning different fluxes and geometries, v1.0.0 achieves detector-level closures of $R=1.00\pm0.01$ and $R=1.01\pm0.02$ in standard regimes, statistical amplifications f (source: https://arxiv.org/abs/2612.30880v1)
  - 2.0 reported value — Across multi-stage benchmarks spanning different fluxes and geometries, v1.0.0 achieves detector-level closures of $R=1.00\pm0.01$ and $R=1.01\pm0.02$ in standard regimes, statistical amplifications f (source: https://arxiv.org/abs/2612.30880v1)
  - 247 reported value — Across multi-stage benchmarks spanning different fluxes and geometries, v1.0.0 achieves detector-level closures of $R=1.00\pm0.01$ and $R=1.01\pm0.02$ in standard regimes, statistical amplifications f (source: https://arxiv.org/abs/2612.30880v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, benchmark, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Monte Carlo simulation time of the particle induced background in high-energy detectors is heavily dominated by transporting primary particles far from the sensitive volumes.; We present MAGI (Multivariate Autoencoder for particle Generative Inference), an open-source conditional variational autoencoder (cVAE) in its v1.0 release that learns the joint distribution of species, energy, position,; MAGI then generates crossings that are injected into the inner geometry to remove the need for repeated outer transport.; In more demanding regimes, we observe a $7\,\%$ deficit for decay-chain models (within $95\,\%$ confidence intervals) and a pooled excess of $10\,\%$ and $7\,\%$ across two detector channels, tracing these limitations to
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
