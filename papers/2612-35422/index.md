# An implementation of the Semi-RMHD equations in the PLUTO code

- Paper: [2612.35422](https://arxiv.org/abs/2612.35422v1)
- Authors: Saurabh Yeole, Dipanjan Mukherjee, Andrea Mignone, Gianluigi Bodo, Ameya Uday Nagdeo
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We present an implementation of the semi-relativistic magnetohydrodynamic (Semi-RMHD) equations in the PLUTO code for simulating dynamics of plasmas with relativistic Alfvén speeds but non-relativistic bulk and sound speeds. We implement HLL and a novel HLLC Riemann solver for Semi-RMHD, and derive the HLLC intermediate states for both non-zero and vanishing normal magnetic field. The numerical implementation is validated through a series of 1D and 2D tests, with comparisons against the magnetohydrodynamic (MHD) and relativistic magnetohydrodynamic (RMHD) formulations in PLUTO. A wide parameter study of the Alfvén wave test and the Fast and Slow wave test demonstrates that Semi-RMHD solutions approach RMHD solutions in the high Alfvén speed regime, while remaining closer to MHD solutions at low Alfvén speeds. The new HLLC solver reduces numerical diffusion relative to the HLL solver. The 2D cylindrical blast wave tests show that Semi-RMHD provides solutions closer to RMHD than MHD, while requiring less computational time in the cases considered. We also investigate the Boris simplification of the Semi-RMHD equations and compare its results with Semi-RMHD through 1D tests. We find that the Boris simplification can produce significant deviations from RMHD in pressure, density and normal velocity profiles compared to the full Semi-RMHD formulation in the high Alfvén-speed regime. Additionally, we also present results using an artificially reduced speed of light ($c_r$ $<$ $1$) for the Semi-RMHD formulation.

## Summary (pipeline, original wording)

_No summary generated._
