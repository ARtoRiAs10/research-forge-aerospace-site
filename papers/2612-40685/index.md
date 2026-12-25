# GUIBRUSHR - A comprehensive tool to characterize exoplanet atmospheres at different spectroscopic resolutions and with a multi-instrument approach

- Paper: [2612.40685](https://arxiv.org/abs/2612.40685v1)
- Authors: Francesco Amadori, Paolo Giacobbe, Matteo Brogi, Patricio E. Cubillos, Alessia di Paola, Mario Basilicata, Federico Biassoni, Aldo Stefano Bonomo, Francesco Borsa, Mattia Claudio D'Arpa, Gloria Guilluy, Michael R. Line, Monica Rainer, Peter C. B. Smith, Alessandro Sozzetti, Tiziano Zingales
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #22 · Score: 0.3388
- Topics: Orbital Mechanics, Guidance, Navigation & Control, Aerodynamics & CFD, Structures & Composites

## Abstract

The composition of exoplanetary atmospheres contains important clues about planet formation, evolution, and potential habitability. By observing these atmospheres at different wavelengths and orbital phases, we can reveal the chemical composition, thermal structure, and physical processes occurring in these distant worlds. The ability to retrieve atmospheric properties from spectroscopic data has rapidly developed with the advancement of observational capabilities and data analysis techniques. Ground-based high-resolution spectroscopy with optical and NIR echelle spectrographs and space-based low-resolution spectrophotometry provide complementary information thanks to their sensitivity to different atmospheric depths. Atmospheric characterization requires multiple, separate, sophisticated numerical tools that rely on common frameworks such as spectral processing pipelines for handling telluric and stellar contamination on HR datasets, radiative transfer codes, and Bayesian inference methods. However, retrieval frameworks that account for the different spectral content and analysis steps of space- and ground-based observations are still scarce. Here we present and validate GUIBRUSHR (Graphic User Interface for Bayesian Retrieval Using Spectroscopy at High Resolution), a module-based tool aimed at unifying data analysis and atmospheric retrievals, including HR-specific steps such as telluric line removal and cross-correlation function analysis. GUIBRUSHR is designed with a modular architecture intended to facilitate extension to current and upcoming instruments such as ANDES@ELT and ARIEL.

## Summary (pipeline, original wording)

- **Problem:** However, retrieval frameworks that account for the different spectral content and analysis steps of space- and ground-based observations are still scarce.
- **Method:** Here we present and validate GUIBRUSHR (Graphic User Interface for Bayesian Retrieval Using Spectroscopy at High Resolution), a module-based tool aimed at unifying data analysis and atmospheric retrievals, including HR-specific steps such as telluric line removal and cross-correlation function analysis.
- **Key result:** GUIBRUSHR is designed with a modular architecture intended to facilitate extension to current and upcoming instruments such as ANDES@ELT and ARIEL.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, retrieval frameworks that account for the different spectral content and analysis steps of space- and ground-based observations are still scarce.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40685v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: By observing these atmospheres at different wavelengths and orbital phases, we can reveal the chemical composition, thermal structure, and physical processes occurring in these distant worlds.; However, retrieval frameworks that account for the different spectral content and analysis steps of space- and ground-based observations are still scarce.; Here we present and validate GUIBRUSHR (Graphic User Interface for Bayesian Retrieval Using Spectroscopy at High Resolution), a module-based tool aimed at unifying data analysis and atmospheric retrievals, including HR-s
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
