# Learning to Remove Interstellar Emission via Latent Space Alignment

- Paper: [2612.51035](https://arxiv.org/abs/2612.51035v1)
- Authors: Sanja Dumenčić, Saptashwa Bhattacharyya, Giacomo Principe, Dmitry Malyshev, Gabrijela Zaharijaš, Roberto Ruiz De Austri, Sascha Caron
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #56 · Score: 0.3174
- Topics: ML for Flight Dynamics, Guidance, Navigation & Control, Structures & Composites

## Abstract

Accurately modelling and removing the Diffuse Interstellar Emission (IEM) is key to detecting and characterizing $γ$-ray sources and uncovering faint or novel astrophysical signals in Fermi-LAT data. In this work, we investigate representation learning for simulated Fermi-LAT $γ$-ray maps using a deep neural network (DNN) trained exclusively on the reconstruction of the $γ$-ray background. We show that the learned compressed latent space naturally separates diffuse background and source populations, with total-sky (background + source) maps forming a continuum between them according to background dominance. Building on this structure, we apply latent space alignment to map total-sky representations toward the background manifold, establishing a compact and flexible foundation for background subtraction and future conditional generative tasks.

## Summary (pipeline, original wording)

- **Problem:** Accurately modelling and removing the Diffuse Interstellar Emission (IEM) is key to detecting and characterizing $γ$-ray sources and uncovering faint or novel astrophysical signals in Fermi-LAT data.
- **Method:** We show that the learned compressed latent space naturally separates diffuse background and source populations, with total-sky (background + source) maps forming a continuum between them according to background dominance.
- **Key result:** Building on this structure, we apply latent space alignment to map total-sky representations toward the background manifold, establishing a compact and flexible foundation for background subtraction and future conditional generative tasks.
- **Claimed novelty:** Accurately modelling and removing the Diffuse Interstellar Emission (IEM) is key to detecting and characterizing $γ$-ray sources and uncovering faint or novel astrophysical signals in Fermi-LAT data.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $-ray maps using a deep neural network (DNN) trained exclusively on the reconstruction of the$
- **Source:** https://arxiv.org/abs/2612.51035v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we investigate representation learning for simulated Fermi-LAT $γ$-ray maps using a deep neural network (DNN) trained exclusively on the reconstruction of the $γ$-ray background.; We show that the learned compressed latent space naturally separates diffuse background and source populations, with total-sky (background + source) maps forming a continuum between them according to background dominance; Building on this structure, we apply latent space alignment to map total-sky representations toward the background manifold, establishing a compact and flexible foundation for background subtraction and future conditiona
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
