# A liquid-resolved SPH framework with lumped vapour modelling for heat-flux-driven phase change and conjugate heat transfer

- Paper: [2612.40875](https://arxiv.org/abs/2612.40875v1)
- Authors: Samuel Akatchi Ahizi, Miguel Alfonso Mendez
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

This work presents a hybrid Lagrangian framework for simulating slow, heat-flux-driven liquid-vapour phase change at deforming free surfaces. The liquid flow and conjugate heat transfer at the walls are resolved using weakly compressible smoothed particle hydrodynamics (SPH), while the vapour is described by a lumped thermodynamic model. An energy balance at the saturated interface determines the phase-change rate. The resulting mass change is distributed uniformly among the liquid particles, preserving a fixed number of equal-mass particles, with a corrective heat source ensuring consistency in the sensible-energy balance. The framework is verified through five benchmark cases covering isothermal sloshing, buoyancy-driven channel flow, non-isothermal falling films, wall-ullage heat transfer, and closed-system thermodynamic relaxation. In the sloshing benchmark, estimating free-surface area from local tangential particle density reduces the mean area-estimation error from 51% to 0.3%. In the evaporating-film benchmark, the predicted liquid mass agrees with the transient one-dimensional solution to within an RMS deviation of 0.17% of the initial liquid mass. Finally, the framework is assessed against a liquid-nitrogen tank experiment comprising self-pressurisation, active pressurisation, and thermal relaxation. The baseline simulation, with uncorrected natural-convection correlations, underestimates the final pressure by 5.1 kPa; assimilating the measured pressure and the reconstructed mean vapour temperature into the vapour-side heat-transfer coefficients reproduces both with root-mean-square errors of 0.54 kPa and 0.07 K.

## Summary (pipeline, original wording)

_No summary generated._
