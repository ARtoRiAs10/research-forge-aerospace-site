# Sparse Identification of Nonlinear Dynamics with Depth-Adaptive Libraries of Composed Elementary Functions

- Paper: [2612.37400](https://arxiv.org/abs/2612.37400v1)
- Authors: Giovanni Palombo, Francesco Carravetta, Alessandro Borri
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2880
- Topics: Aeroacoustics, Orbital Mechanics, Aerodynamics & CFD

## Abstract

Sparse identification of nonlinear dynamics (SINDy) regresses derivatives on a library, usually of monomials, which cannot represent composed nonlinearities like sigmoids or Gaussians. We study the library of compositions of at most three atoms from six elementary families. First, we determine all linear relations among its depth-one entries on the experimental grid. Data from spread initial conditions excite every linearly independent analytic family; data from one orbit need not. Second, a regression on the whole library is numerically ill-posed: its depth-one basis, evaluated on the data, is singular in double precision, and the depth-three candidates outnumber the samples. For each equation we therefore fit an affine part and a single nonlinear term. Third, $σπ$-SINDy selects the candidate and its depth by a penalised information criterion. For an idealised selector (exact regressors, Gaussian target noise, single-composition equations above a signal-to-noise threshold) we prove recovery of the depth, and of the composition up to rescaling and affine shift, with probability tending to one. On eleven synthetic systems, $σπ$-SINDy recovers from exact data the nine single-composition systems with parameters on the grid and, from noisy states (signal-to-noise ratios from ten to thousands), the class of the nonlinear term of most equations.

## Summary (pipeline, original wording)

- **Problem:** We study the library of compositions of at most three atoms from six elementary families.
- **Method:** We study the library of compositions of at most three atoms from six elementary families.
- **Key result:** On eleven synthetic systems, $σπ$-SINDy recovers from exact data the nine single-composition systems with parameters on the grid and, from noisy states (signal-to-noise ratios from ten to thousands), the class of the nonlinear term of most equations.
- **Claimed novelty:** First, we determine all linear relations among its depth-one entries on the experimental grid.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $σπ$; $σπ$
- **Source:** https://arxiv.org/abs/2612.37400v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study the library of compositions of at most three atoms from six elementary families.; First, we determine all linear relations among its depth-one entries on the experimental grid.; For each equation we therefore fit an affine part and a single nonlinear term.; Third, $σπ$-SINDy selects the candidate and its depth by a penalised information criterion.; For an idealised selector (exact regressors, Gaussian target noise, single-composition equations above a signal-to-noise threshold) we prove recovery of the depth, and of the composition up to rescaling and affine shift,
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
