# GaiaXPy: a Python package for Gaia XP spectra

- Paper: [2612.30667](https://arxiv.org/abs/2612.30667v1)
- Authors: Daniela Ruz-Mieres, Francesca De Angeli, René Andrae, Paolo Montegriffo, Michele Bellazzini, Lovro Palaversa, Dafydd Wyn Evans
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.2726
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control

## Abstract

The low-resolution BP/RP (XP) spectra produced by the European Space Agency's Gaia mission provide spectroscopic information for an unprecedented number of astronomical sources. Since Gaia DR3, mean spectra have been distributed through the Gaia Archive as basis-function coefficients with their correlations. While this continuous representation preserves the information contained in the spectra, many applications require transformations such as external calibration. Gaia DR4 for the first time releases also individual XP observations or epoch spectra. We present GaiaXPy, the official Python package developed by the Gaia Data Processing and Analysis Consortium (DPAC) for processing Gaia XP spectra. Publicly available since DR3 and now extended to also support DR4, GaiaXPy has not previously been described in a dedicated paper. We describe the functionality, architecture, and interfaces of GaiaXPy. The package reads data from the Gaia Archive, local files, and pandas.DataFrame objects, and can write results in multiple formats. Example workflows are presented to illustrate its use. GaiaXPy provides tools to evaluate continuous mean spectra in the internal pseudo-wavelength system, reconstruct externally calibrated spectra, generate synthetic photometry in predefined or user-defined photometric systems, and simulate XP continuous spectra from spectral energy distributions. For epoch spectra, GaiaXPy evaluates the instrument model for each observation and provides tools for propagating and fitting model spectra to the observed samples. GaiaXPy provides the reference implementation for working with Gaia XP spectra. By providing validated tools for the principal transformations of XP data, it facilitates the scientific exploitation of current and future Gaia data releases.

## Summary (pipeline, original wording)

- **Problem:** The low-resolution BP/RP (XP) spectra produced by the European Space Agency's Gaia mission provide spectroscopic information for an unprecedented number of astronomical sources.
- **Method:** We present GaiaXPy, the official Python package developed by the Gaia Data Processing and Analysis Consortium (DPAC) for processing Gaia XP spectra.
- **Key result:** Since Gaia DR3, mean spectra have been distributed through the Gaia Archive as basis-function coefficients with their correlations.
- **Claimed novelty:** Gaia DR4 for the first time releases also individual XP observations or epoch spectra.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30667v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The low-resolution BP/RP (XP) spectra produced by the European Space Agency's Gaia mission provide spectroscopic information for an unprecedented number of astronomical sources.; Gaia DR4 for the first time releases also individual XP observations or epoch spectra.; We present GaiaXPy, the official Python package developed by the Gaia Data Processing and Analysis Consortium (DPAC) for processing Gaia XP spectra.; We describe the functionality, architecture, and interfaces of GaiaXPy.; By providing validated tools for the principal transformations of XP data, it facilitates the scientific exploitation of current and future Gaia data releases.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
