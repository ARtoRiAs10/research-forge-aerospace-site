# Tracking advanced planetary systems (TAPAS) with HARPS-N IX. On the number of planets orbiting HD 102272

- Paper: [2612.30673](https://arxiv.org/abs/2612.30673v1)
- Authors: A. Niedzielski, D. Srivastava, S. Ali, A. Wolszczan, E. Villaver
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2708
- Topics: Orbital Mechanics, Aerodynamics & CFD, ML for Flight Dynamics

## Abstract

The aim of this paper is to present an updated, in-depth radial-velocity (RV) analysis and dynamical orbital solutions for the solar-mass, low-metallicity, evolved star HD 102272. The star was previously reported to host at least one planet, HD 102272 b, in a 128.5 d orbit. This work is based on precise RV measurements spanning over 15 years that were collected with the Hobby--Eberly Telescope High Resolution Spectrograph (HRS) and the High Accuracy Radial velocity Planet Searcher (HARPS) at the 3.6 m telescope of the European Southern Observatory at La Silla. We employed rebound to investigate the dynamical stability of our proposed two-planet system, taking into account the additional data. We used Gaussian process analysis to investigate stellar activity as a possible source of the observed RV variations. We also present our attempts to model the host star's non-radial oscillations using the HARPS data. Furthermore, we searched for evidence of magnetic activity in the star through Zeeman broadening. We find a consistent 128.5-day periodic signal in the RVs and propose a planet as the most likely explanation for this signal. We further present evidence of another candidate companion in a 1824 d orbit. Our non-radial oscillation models reproduce the observed RV amplitude, but the chromatic index (CRX) amplitudes predicted from the synthetic spectra do not match those measured in the HARPS spectra. We present variations in the difference between the line widths of FeI $λ$6842.7 AA and $λ$6810.3 AA ($Δ{\rm Fe}$) as a possible indicator of magnetic activity, based on its observed correlation with the RVs and other activity indicators in our data. Finally, we show that RV chromaticity (i.e. a correlation between the RV and CRX) is more common among giant stars than among M dwarfs.

## Summary (pipeline, original wording)

- **Problem:** The aim of this paper is to present an updated, in-depth radial-velocity (RV) analysis and dynamical orbital solutions for the solar-mass, low-metallicity, evolved star HD 102272.
- **Method:** The aim of this paper is to present an updated, in-depth radial-velocity (RV) analysis and dynamical orbital solutions for the solar-mass, low-metallicity, evolved star HD 102272.
- **Key result:** The aim of this paper is to present an updated, in-depth radial-velocity (RV) analysis and dynamical orbital solutions for the solar-mass, low-metallicity, evolved star HD 102272.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $6842.7 AA and$; $6810.3 AA ($
- **Source:** https://arxiv.org/abs/2612.30673v1
- **Key numbers:**
  - 102272 reported value — The aim of this paper is to present an updated, in-depth radial-velocity (RV) analysis and dynamical orbital solutions for the solar-mass, low-metallicity, evolved star HD 102272. (source: https://arxiv.org/abs/2612.30673v1)
  - 102272 reported value — The star was previously reported to host at least one planet, HD 102272 b, in a 128.5 d orbit. (source: https://arxiv.org/abs/2612.30673v1)
  - 128.5 reported value — The star was previously reported to host at least one planet, HD 102272 b, in a 128.5 d orbit. (source: https://arxiv.org/abs/2612.30673v1)
  - 15 reported value — This work is based on precise RV measurements spanning over 15 years that were collected with the Hobby--Eberly Telescope High Resolution Spectrograph (HRS) and the High Accuracy Radial velocity Plane (source: https://arxiv.org/abs/2612.30673v1)
  - 3.6 reported value — This work is based on precise RV measurements spanning over 15 years that were collected with the Hobby--Eberly Telescope High Resolution Spectrograph (HRS) and the High Accuracy Radial velocity Plane (source: https://arxiv.org/abs/2612.30673v1)
  - 128.5 reported value — We find a consistent 128.5-day periodic signal in the RVs and propose a planet as the most likely explanation for this signal. (source: https://arxiv.org/abs/2612.30673v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We employed rebound to investigate the dynamical stability of our proposed two-planet system, taking into account the additional data.; We used Gaussian process analysis to investigate stellar activity as a possible source of the observed RV variations.; We also present our attempts to model the host star's non-radial oscillations using the HARPS data.; Furthermore, we searched for evidence of magnetic activity in the star through Zeeman broadening.; We find a consistent 128.5-day periodic signal in the RVs and propose a planet as the most likely explanation for this signal.; We further present evidence of another candidate companion in a 1824 d orbit.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
