# Anisotropic planetary fluids

- Paper: [2612.47107](https://arxiv.org/abs/2612.47107v1)
- Authors: Ian Tice
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #51 · Score: 0.3191
- Topics: Aerodynamics & CFD

## Abstract

We develop mathematical models of planetary fluids based on rational continuum mechanics. To incorporate the direction-dependent viscosity effects observed in shallow geophysical flows without relying on ad hoc modifications to the Navier-Stokes system, we model the fluid as a material continuum with an effective local symmetry group given by $O_n(3) = \{R \in O(3) \mid Rn = n \}$, the stabilizer of the planetary surface normal $n$. We derive thermodynamically consistent anisotropic viscous stress tensors and heat fluxes for both incompressible and compressible fluids, and we identify novel viscosity mechanisms not present in the ad hoc modifications. We then use the resulting anisotropic fluid models to formulate free boundary problems with shallow layers of fluid lying above a rigid rotating planetary body, with shallowness measured by a dimensionless parameter $\varepsilon >0$. To evaluate formal asymptotic limits as $\varepsilon\to 0$, we pull the free boundary problems back to a fixed vector bundle over an $\varepsilon$-independent domain. The limits split into three distinct regimes. Regimes (I) and (II) yield geometric PDE systems governed by covariant differential operators over the curved planetary surface: (I) an $O(1)$ gravity limit produces a system in which the free surface does not contribute a hydrostatic bulk force, while (II) an $O(\varepsilon^{-1})$ gravity limit over a gravitational equipotential restores this bulk contribution. Regime (III) executes a localized expanding-geometry limit over an effective geopotential surface, collapsing the geometric operators to recover a generalized Euclidean primitive system with an $f$-plane Coriolis approximation. Across all three limits, the free boundary formulation avoids the depth-integrated horizontal constraints and nonlocal Lagrange multipliers inherent to rigid lid models.

## Summary (pipeline, original wording)

- **Problem:** We then use the resulting anisotropic fluid models to formulate free boundary problems with shallow layers of fluid lying above a rigid rotating planetary body, with shallowness measured by a dimensionless parameter $\varepsilon >0$.
- **Method:** We develop mathematical models of planetary fluids based on rational continuum mechanics.
- **Key result:** To incorporate the direction-dependent viscosity effects observed in shallow geophysical flows without relying on ad hoc modifications to the Navier-Stokes system, we model the fluid as a material continuum with an effective local symmetry group given by $O_n(3) = \{R \in O(3) \mid Rn = n \}$, the stabilizer of the planetary surface normal $n$.
- **Claimed novelty:** We derive thermodynamically consistent anisotropic viscous stress tensors and heat fluxes for both incompressible and compressible fluids, and we identify novel viscosity mechanisms not present in the ad hoc modifications.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $O_n(3) = \{R \in O(3) \mid Rn = n \}$; $\varepsilon >0$; $\varepsilon\to 0$
- **Source:** https://arxiv.org/abs/2612.47107v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We develop mathematical models of planetary fluids based on rational continuum mechanics.; To incorporate the direction-dependent viscosity effects observed in shallow geophysical flows without relying on ad hoc modifications to the Navier-Stokes system, we model the fluid as a material continuum with an effec; We derive thermodynamically consistent anisotropic viscous stress tensors and heat fluxes for both incompressible and compressible fluids, and we identify novel viscosity mechanisms not present in the ad hoc modification; We then use the resulting anisotropic fluid models to formulate free boundary problems with shallow layers of fluid lying above a rigid rotating planetary body, with shallowness measured by a dimensionless parameter $\va; To evaluate formal asymptotic limits as $\varepsilon\to 0$, we pull the free boundary problems back to a fixed vector bundle over an $\varepsilon$-independent domain.; Regimes (I) and (II) yield geometric PDE systems governed by covariant differential operators over the curved planetary surface: (I) an $O(1)$ gravity limit produces a system in which the free surface does not contribute
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
