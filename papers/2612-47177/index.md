# Stochastic control without dynamic programming: direct optimization over combinations of path features

- Paper: [2612.47177](https://arxiv.org/abs/2612.47177v1)
- Authors: Anastasis Kratsios, Chong Liu, Giulia Livieri, Philipp Schmocker
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.3300
- Topics: Guidance, Navigation & Control, UAV & Autonomy, ML for Flight Dynamics

## Abstract

Many control and reinforcement learning problems aim to steer a state $X$ along an optimal trajectory, and requiring $X$ to follow a Markovian stochastic differential equation is only one way to do so. Instead, we parameterize the state $X$ via a bounded linear operator acting on controls that weight exogenous, possibly non-Markovian features chosen offline. This formulation covers Volterra integral and signature features. When the nested operator ranges are dense in a prescribed closed subspace of $\overline{\mathcal{H}}_T^2(\mathbb{R}^{d})$ - the space of $\mathbb{R}^{d}$-valued square-integrable progressively measurable processes on $[0,T]$ (including the full space) - our formulation asymptotically achieves the minimal expected running and terminal cost for convex, coercive losses on that subspace. By contrast, for quadratic tracking starting away from an attainable constant target, a controlled diffusion in a family sharing a common drift-diffusion domination condition suffer a strict gap even when optimizing the drift and diffusion coefficients over the family. For smooth convex running and terminal costs, our formulation makes the state linear in the control and the objective convex; at fixed resolution, exact forward-backward splitting achieves $\varepsilon>0$ objective accuracy in $\mathcal{O}(\varepsilon^{-1})$ iterations (and geometric convergence under a strongly convex penalty) without dynamic programming. We numerically evaluate our framework on a flat linear-quadratic problem which admits a closed-form solution, and on a signal-adaptive liquidation problem in mathematical finance, comparing against an approximate dynamic programming benchmark.

## Summary (pipeline, original wording)

- **Problem:** Many control and reinforcement learning problems aim to steer a state $X$ along an optimal trajectory, and requiring $X$ to follow a Markovian stochastic differential equation is only one way to do so.
- **Method:** Instead, we parameterize the state $X$ via a bounded linear operator acting on controls that weight exogenous, possibly non-Markovian features chosen offline.
- **Key result:** When the nested operator ranges are dense in a prescribed closed subspace of $\overline{\mathcal{H}}_T^2(\mathbb{R}^{d})$ - the space of $\mathbb{R}^{d}$-valued square-integrable progressively measurable processes on $[0,T]$ (including the full space) - our formulation asymptotically achieves the minimal expected running and terminal cost for convex, coercive losses on that subspace.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $along an optimal trajectory, and requiring$; $to follow a Markovian stochastic differential equation is only one way to do so. Instead, we parameterize the state$; $\overline{\mathcal{H}}_T^2(\mathbb{R}^{d})$
- **Source:** https://arxiv.org/abs/2612.47177v1

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: efficient, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Instead, we parameterize the state $X$ via a bounded linear operator acting on controls that weight exogenous, possibly non-Markovian features chosen offline.; By contrast, for quadratic tracking starting away from an attainable constant target, a controlled diffusion in a family sharing a common drift-diffusion domination condition suffer a strict gap even when optimizing the ; We numerically evaluate our framework on a flat linear-quadratic problem which admits a closed-form solution, and on a signal-adaptive liquidation problem in mathematical finance, comparing against an approximate dynamic
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `kalman_navigation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-47177/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-47177/index.md#reproduction-report)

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
