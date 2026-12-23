# Exoplanet atmospheric characterization with ELT/MICADO through simulated long-slit spectroscopy of AF Lep b

- Paper: [2612.37662](https://arxiv.org/abs/2612.37662v1)
- Authors: P. Palma-Bifani, P. Requeijo, P. Baudoz, G. Chauvin, E. Huby, A. Radcliffe, A. Denis, B. Charnay, M. Ravet, Y. Clenet, M. Bonnefoy
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.2900
- Topics: Aerodynamics & CFD, Aeroacoustics, Guidance, Navigation & Control

## Abstract

MICADO will be the first Extremely Large Telescope (ELT) instrument to enable direct near-infrared observations of exoplanets. MICADO's Long-Slit Spectrograph (LSS) will deliver high-spectral-resolution observations (R~20000) in the IzY, J, and HK bands. Here, we present MICADO LSS HK band simulations to evaluate the instrument's performance and inform future observational strategies. In practice, we simulate a realistic point-spread function (PSF) using the Python tool MISTHIC, including atmospheric turbulence over 30 minutes. We extract the PSF components for both the stellar speckle field and the planet as observed through the slit. We then convolve these components with stellar and planetary spectral models, apply a contrast factor, calibrate them to photon counts, and add noise. Together, we produce MICADO LSS simulations of an AF Lep b-like exoplanet contaminated by speckles from an AF Lep A-like star. We assess MICADO's performance in retrieving planetary properties as a function of angular separation and contrast using ForMoSA, a forward-modeling tool for spectral analysis. We present a detailed analysis of observing AF Lep b at its 2030 separation, and we also scale its contrast and separation by various factors to quantify the performance limits of our method. Including stellar speckles degrades the solution for AF Lep b, yet the input parameters are still recovered with <1% accuracy. The posterior widths broaden $\sim$linearly with contrast (a 10 times fainter planet yields 10 times broader posteriors). MICADO matches the combined performance of VLT/SPHERE and VLT/GRAVITY for planets 100 times fainter, and at a fraction of the observing time: a 9-hour GRAVITY program reduces to 30 minutes with MICADO. Building on these results, we propose provisional first-light science programs that exploit MICADO's capabilities to observe fainter, older, and more distant worlds.

## Summary (pipeline, original wording)

- **Problem:** MICADO will be the first Extremely Large Telescope (ELT) instrument to enable direct near-infrared observations of exoplanets.
- **Method:** Here, we present MICADO LSS HK band simulations to evaluate the instrument's performance and inform future observational strategies.
- **Key result:** MICADO's Long-Slit Spectrograph (LSS) will deliver high-spectral-resolution observations (R~20000) in the IzY, J, and HK bands.
- **Claimed novelty:** MICADO will be the first Extremely Large Telescope (ELT) instrument to enable direct near-infrared observations of exoplanets.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\sim$
- **Source:** https://arxiv.org/abs/2612.37662v1
- **Key numbers:**
  - 20000 reported value — MICADO's Long-Slit Spectrograph (LSS) will deliver high-spectral-resolution observations (R~20000) in the IzY, J, and HK bands. (source: https://arxiv.org/abs/2612.37662v1)
  - 30 reported value — In practice, we simulate a realistic point-spread function (PSF) using the Python tool MISTHIC, including atmospheric turbulence over 30 minutes. (source: https://arxiv.org/abs/2612.37662v1)
  - 2030 reported value — We present a detailed analysis of observing AF Lep b at its 2030 separation, and we also scale its contrast and separation by various factors to quantify the performance limits of our method. (source: https://arxiv.org/abs/2612.37662v1)
  - 1 reported value (%) — Including stellar speckles degrades the solution for AF Lep b, yet the input parameters are still recovered with <1% accuracy. (source: https://arxiv.org/abs/2612.37662v1)
  - 10 reported value — The posterior widths broaden $\sim$linearly with contrast (a 10 times fainter planet yields 10 times broader posteriors). (source: https://arxiv.org/abs/2612.37662v1)
  - 10 reported value — The posterior widths broaden $\sim$linearly with contrast (a 10 times fainter planet yields 10 times broader posteriors). (source: https://arxiv.org/abs/2612.37662v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: MICADO will be the first Extremely Large Telescope (ELT) instrument to enable direct near-infrared observations of exoplanets.; Here, we present MICADO LSS HK band simulations to evaluate the instrument's performance and inform future observational strategies.; In practice, we simulate a realistic point-spread function (PSF) using the Python tool MISTHIC, including atmospheric turbulence over 30 minutes.; We extract the PSF components for both the stellar speckle field and the planet as observed through the slit.; We then convolve these components with stellar and planetary spectral models, apply a contrast factor, calibrate them to photon counts, and add noise.; Together, we produce MICADO LSS simulations of an AF Lep b-like exoplanet contaminated by speckles from an AF Lep A-like star.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
