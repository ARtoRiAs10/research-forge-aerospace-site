# Deriving communication, navigation, and surveillance requirements from a loss-of-separation target: mixed-variable level-set estimation for decentralised UAV separation assurance

- Paper: [2612.39707](https://arxiv.org/abs/2612.39707v1)
- Authors: Muhammad Fazlur Rahman, Kemas Zakaria, Joost Ellerbroek, Jacco Hoekstra
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.4201
- Topics: Guidance, Navigation & Control, UAV & Autonomy, ML for Flight Dynamics, Aerodynamics & CFD

## Abstract

Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR). Deriving CNS requirements therefore requires identifying combinations of performance that allow a given CDR system to meet a safety target. This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain. Its boundary is estimated using level-set estimation with a mixed-variable Gaussian process. Analytical benchmarks demonstrate the benefit of correlating discrete categories and support the selection of dimension-wise hypersphere correlations. A campaign of 500 simulated configurations over six variables then evaluates a CDR system using Modified Voltage Potential resolution and probabilistic recovery. Velocity accuracy is the principal constraint, while shallow encounters constrain reception probability and fast head-on encounters constrain surveillance range. A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. Independent simulations support this specification at the tested configurations, although uncertainty remains elsewhere in the estimated set. The framework provides a system-design tool for deriving joint CNS requirements conditional on the CDR system, uncertainty models, and encounter domain.

## Summary (pipeline, original wording)

- **Problem:** Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR).
- **Method:** This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain.
- **Key result:** This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Independent simulations support this specification at the tested configurations, although uncertainty remains elsewhere in the estimated set.
- **Datasets:** none
- **Equations (LaTeX):** $10^{-3}$
- **Source:** https://arxiv.org/abs/2612.39707v1
- **Key numbers:**
  - 10 reported value — This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain. (source: https://arxiv.org/abs/2612.39707v1)
  - 500 reported value — A campaign of 500 simulated configurations over six variables then evaluates a CDR system using Modified Voltage Potential resolution and probabilistic recovery. (source: https://arxiv.org/abs/2612.39707v1)
  - 0.8 reported value — A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. (source: https://arxiv.org/abs/2612.39707v1)
  - 1.25 reported value — A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. (source: https://arxiv.org/abs/2612.39707v1)
  - 30 reported value — A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. (source: https://arxiv.org/abs/2612.39707v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: design, benchmark, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR).; A campaign of 500 simulated configurations over six variables then evaluates a CDR system using Modified Voltage Potential resolution and probabilistic recovery.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `kalman_navigation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-39707/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-39707/index.md#reproduction-report)

```python
"""Linear Kalman filter for 2-D constant-velocity navigation.
Educational simulation only — NOT FLIGHT-CERTIFIED.
"""
from __future__ import annotations
import numpy as np


def transition(dt):
    return np.array([[1, 0, dt, 0], [0, 1, 0, dt], [0, 0, 1, 0], [0, 0, 0, 1]], dtype=float)


def predict(x, P, F, Q):
    return F @ x, F @ P @ F.T + Q


def update(x, P, z, H, R):
    y = z - H @ x
    S = H @ P @ H.T + R
    K = P @ H.T @ np.linalg.inv(S)
    x_new = x + K @ y
    I = np.eye(P.shape[0])
    P_new = (I - K @ H) @ P @ (I - K @ H).T + K @ R @ K.T  # Joseph form
    return x_new, P_new, K


def run_filter(measurements, dt=0.5, q=0.05, r=1.0):
    n = 4
    x = np.zeros(n)
    x[0:2] = measurements[0]
    P = np.eye(n) * 10.0
    F = transition(dt)
    Q = np.eye(n) * q
    H = np.array([[1.0, 0, 0, 0], [0, 1.0, 0, 0]])
    R = np.eye(2) * r
    est = []
    cov_trace = []
    for z in measurements:
        x, P = predict(x, P, F, Q)
        x, P, _ = update(x, P, z, H, R)
        est.append(x.copy())
        cov_trace.append(float(np.trace(P)))
    return np.array(est), cov_trace


def synthetic_track(n=60, dt=0.5, r=1.0, seed=0):
    rng = np.random.default_rng(seed)
    t = np.arange(n) * dt
    truth = np.column_stack([10 + 2*t, 5 + 1.5*t])
    meas = truth + rng.normal(0, r, size=truth.shape)
    return truth, meas
```
