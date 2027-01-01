# Topology-aware machine learning of critical-point manifolds in black-hole accretion. I. Bondi and low-angular-momentum flows

- Paper: [2612.46950](https://arxiv.org/abs/2612.46950v1)
- Authors: Samik Mitra, Aniket Nath, Ramananda Santra
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #57 · Score: 0.3173
- Topics: Aerodynamics & CFD, ML for Flight Dynamics, Hypersonics, Orbital Mechanics

## Abstract

Gas accreting onto a black hole normally passes through a sonic point, or through magnetosonic points if the flow is magnetised. In rotating low-angular-momentum flows, the competition between gravity, pressure and centrifugal support can produce several critical points. Finding their number and location is the first step in constructing transonic accretion solutions. We investigate how machine learning can simplify this step using Bondi accretion and 18,000 semi-analytical sub-Keplerian models in a Kerr effective potential. The intersections of the critical-energy curve with the Bernoulli parameter determine the critical radii, while its gradient distinguishes saddle-type and spiral-type (O-type) points. Among seven classification methods, a multilayer perceptron gives the best results. Predicting the number of critical points first and using separate neural networks to estimate the ordered radii of each family recovers the correct number and character, with every radius within 10 per cent of the direct value, for 99.3 per cent of models in three independent catalogues. A single neural network and the finer classical tabulation reach 97.6 and 97.9 per cent, respectively. Additional calculations guided by classifier uncertainty reduce the classification error from 1.11 to 0.43 per cent, compared with 0.99 per cent for random sampling. After training and calibration, predictions from the multilayer perceptron and Extra Trees guide numerical refinement and require 18--21 times fewer critical-energy evaluations than the adopted direct search on the test samples. This approach can be tested in more expensive transonic and transmagnetosonic accretion calculations.

## Summary (pipeline, original wording)

- **Problem:** Gas accreting onto a black hole normally passes through a sonic point, or through magnetosonic points if the flow is magnetised.
- **Method:** In rotating low-angular-momentum flows, the competition between gravity, pressure and centrifugal support can produce several critical points.
- **Key result:** We investigate how machine learning can simplify this step using Bondi accretion and 18,000 semi-analytical sub-Keplerian models in a Kerr effective potential.
- **Claimed novelty:** Finding their number and location is the first step in constructing transonic accretion solutions.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.46950v1
- **Key numbers:**
  - 18 reported value — We investigate how machine learning can simplify this step using Bondi accretion and 18,000 semi-analytical sub-Keplerian models in a Kerr effective potential. (source: https://arxiv.org/abs/2612.46950v1)
  - 000 reported value — We investigate how machine learning can simplify this step using Bondi accretion and 18,000 semi-analytical sub-Keplerian models in a Kerr effective potential. (source: https://arxiv.org/abs/2612.46950v1)
  - 10 reported value — Predicting the number of critical points first and using separate neural networks to estimate the ordered radii of each family recovers the correct number and character, with every radius within 10 pe (source: https://arxiv.org/abs/2612.46950v1)
  - 99.3 reported value — Predicting the number of critical points first and using separate neural networks to estimate the ordered radii of each family recovers the correct number and character, with every radius within 10 pe (source: https://arxiv.org/abs/2612.46950v1)
  - 97.6 reported value — A single neural network and the finer classical tabulation reach 97.6 and 97.9 per cent, respectively. (source: https://arxiv.org/abs/2612.46950v1)
  - 97.9 reported value — A single neural network and the finer classical tabulation reach 97.6 and 97.9 per cent, respectively. (source: https://arxiv.org/abs/2612.46950v1)

## Buildability

- Method family: airfoil_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (airfoil_surrogate)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (airfoil_surrogate); +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Finding their number and location is the first step in constructing transonic accretion solutions.; We investigate how machine learning can simplify this step using Bondi accretion and 18,000 semi-analytical sub-Keplerian models in a Kerr effective potential.; Predicting the number of critical points first and using separate neural networks to estimate the ordered radii of each family recovers the correct number and character, with every radius within 10 per cent of the direct; Additional calculations guided by classifier uncertainty reduce the classification error from 1.11 to 0.43 per cent, compared with 0.99 per cent for random sampling.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template airfoil_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `airfoil_surrogate`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-46950/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-46950/index.md#reproduction-report)

```python
"""Thin-airfoil analytic baseline plus a polynomial lift/drag surrogate.
Educational model only — NOT FLIGHT-CERTIFIED.
"""
from __future__ import annotations
import numpy as np

TWO_PI = 2.0 * np.pi


def thin_airfoil_cl(alpha_rad):
    """Thin-airfoil lift coefficient: Cl = 2*pi*sin(alpha) (linearised for small alpha)."""
    return TWO_PI * np.sin(alpha_rad)


def thin_airfoil_cd(alpha_rad, cd0=0.008):
    return cd0 + 0.02 * alpha_rad * alpha_rad


def fit_surrogate(alphas, cls):
    """Fit a cubic polynomial surrogate mapping angle of attack (rad) to Cl."""
    return np.polyfit(np.asarray(alphas, dtype=float), np.asarray(cls, dtype=float), 3)


def predict_surrogate(coeffs, alpha_rad):
    return np.polyval(coeffs, alpha_rad)


def training_data(n=21, alpha_max=0.25):
    alphas = np.linspace(-alpha_max, alpha_max, n)
    return alphas, thin_airfoil_cl(alphas)


def lift_slope(coeffs, alpha=1e-4):
    return float((predict_surrogate(coeffs, alpha) - predict_surrogate(coeffs, -alpha)) / (2 * alpha))
```
