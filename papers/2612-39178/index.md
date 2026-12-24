# Geometry-Generalizable Generative Implicit Neural Representation for Multi-Field Reconstruction from Sparse Velocity Measurements

- Paper: [2612.39178](https://arxiv.org/abs/2612.39178v1)
- Authors: Jiawei Wu, Wang Han, Lijun Yang
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #60 · Score: 0.2917
- Topics: Aerodynamics & CFD

## Abstract

We introduce Geometry-Generalizable Generative Implicit Neural Representation (G3INR) for reconstructing multiple flow fields on geometries unseen during training. G3INR takes the known geometry, available case parameters, and sparse measurements of both velocity components at a single instant. Cross-attention relates the measurements to the geometry before the encoder pools a variable number of observations into a fixed set of latent vectors. A shared coordinate decoder reconstructs velocity and pressure at locations chosen independently of the sensors. Depending on the flow, it also predicts temperature or turbulent kinematic viscosity. Only velocity is measured. Conditional rectified flow in latent space generates repeated reconstructions whose spread helps locate large errors. We train separate models for four two-dimensional flow problems. With velocity sampled at 5% of the points, mean relative $L_2$ errors over 200 unseen airfoils (AirfRANS) are 5.04% for pressure and 4.43% for turbulent kinematic viscosity. In unsteady pipe flow (SURF) at the same sampling rate, mean pressure and temperature errors are 70.5% and 26.5% lower, respectively, than for a model retrained with standardized velocities set to zero at the same sensors. Among nodes without sensors, the 20% with the largest spread account for 64.2% of the squared velocity error in SURF and 57.0% of the squared pressure error in channel flow past obstacles (ObstacleFlow). In the wakes of paired obstacles, however, this channel-wide ranking captures only 21.9% of the squared pressure error, close to the 20% expected by chance.

## Summary (pipeline, original wording)

- **Problem:** We train separate models for four two-dimensional flow problems.
- **Method:** We introduce Geometry-Generalizable Generative Implicit Neural Representation (G3INR) for reconstructing multiple flow fields on geometries unseen during training.
- **Key result:** We introduce Geometry-Generalizable Generative Implicit Neural Representation (G3INR) for reconstructing multiple flow fields on geometries unseen during training.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** In the wakes of paired obstacles, however, this channel-wide ranking captures only 21.9% of the squared pressure error, close to the 20% expected by chance.
- **Datasets:** none
- **Equations (LaTeX):** $L_2$
- **Source:** https://arxiv.org/abs/2612.39178v1
- **Key numbers:**
  - 5 reported value (%) — With velocity sampled at 5% of the points, mean relative $L_2$ errors over 200 unseen airfoils (AirfRANS) are 5.04% for pressure and 4.43% for turbulent kinematic viscosity. (source: https://arxiv.org/abs/2612.39178v1)
  - 200 reported value — With velocity sampled at 5% of the points, mean relative $L_2$ errors over 200 unseen airfoils (AirfRANS) are 5.04% for pressure and 4.43% for turbulent kinematic viscosity. (source: https://arxiv.org/abs/2612.39178v1)
  - 5.04 reported value (%) — With velocity sampled at 5% of the points, mean relative $L_2$ errors over 200 unseen airfoils (AirfRANS) are 5.04% for pressure and 4.43% for turbulent kinematic viscosity. (source: https://arxiv.org/abs/2612.39178v1)
  - 4.43 reported value (%) — With velocity sampled at 5% of the points, mean relative $L_2$ errors over 200 unseen airfoils (AirfRANS) are 5.04% for pressure and 4.43% for turbulent kinematic viscosity. (source: https://arxiv.org/abs/2612.39178v1)
  - 70.5 reported value (%) — In unsteady pipe flow (SURF) at the same sampling rate, mean pressure and temperature errors are 70.5% and 26.5% lower, respectively, than for a model retrained with standardized velocities set to zer (source: https://arxiv.org/abs/2612.39178v1)
  - 26.5 reported value (%) — In unsteady pipe flow (SURF) at the same sampling rate, mean pressure and temperature errors are 70.5% and 26.5% lower, respectively, than for a model retrained with standardized velocities set to zer (source: https://arxiv.org/abs/2612.39178v1)

## Buildability

- Method family: airfoil_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (airfoil_surrogate)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (airfoil_surrogate)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce Geometry-Generalizable Generative Implicit Neural Representation (G3INR) for reconstructing multiple flow fields on geometries unseen during training.; We train separate models for four two-dimensional flow problems.; In the wakes of paired obstacles, however, this channel-wide ranking captures only 21.9% of the squared pressure error, close to the 20% expected by chance.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template airfoil_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
