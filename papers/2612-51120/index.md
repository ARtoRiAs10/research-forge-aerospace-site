# Optimal Task Assignment and Robust Tube-Based Formation Control for Multi-Agent Spacecraft Proximity Operations & Docking

- Paper: [2612.51120](https://arxiv.org/abs/2612.51120v1)
- Authors: Michael Wozniak, Smriti Nandan Paul
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #54 · Score: 0.3179
- Topics: Guidance, Navigation & Control, Space Systems, UAV & Autonomy, Orbital Mechanics

## Abstract

Formations of cooperating chaser spacecraft can support debris removal and on-orbit servicing, but using them requires deciding which chasers dock while the others hold formation. This paper compares three rules for selecting two docking chasers from a formation of eight. The first selects the two closest chasers. The second ranks chasers by a single-agent calculus of variations (COV) cost. The third scores pairs with a joint COV cost that includes docking ports and a collision penalty. A linearized Kalman filter estimates the relative states before assignment, and the closed-loop simulations start from the estimated state. One tube-based robust model predictive controller (TRMPC) guides the docking pair, and a second returns each remaining chaser to its station. Over 100 simulated formations, the closest-agent, single-agent, and joint rules dock in 81, 87, and 83 cases. The first two rules select different pairs in 30 formations. In the 14 of these where both pairs dock, single-agent COV lowers control effort by 11% and tracking cost by 17% at the median. When a minimum separation of 2 m between all chasers is also required, the three rules succeed in 42, 42, and 36 cases, and the fleet separation fell below 2 m in 131 of the 251 docked runs. The COV cost is therefore a useful criterion for assigning docking roles, and fleet-wide separation requires better prediction of neighboring spacecraft.

## Summary (pipeline, original wording)

- **Problem:** Formations of cooperating chaser spacecraft can support debris removal and on-orbit servicing, but using them requires deciding which chasers dock while the others hold formation.
- **Method:** This paper compares three rules for selecting two docking chasers from a formation of eight.
- **Key result:** Over 100 simulated formations, the closest-agent, single-agent, and joint rules dock in 81, 87, and 83 cases.
- **Claimed novelty:** The first selects the two closest chasers.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** One tube-based robust model predictive controller (TRMPC) guides the docking pair, and a second returns each remaining chaser to its station.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.51120v1
- **Key numbers:**
  - 100 reported value — Over 100 simulated formations, the closest-agent, single-agent, and joint rules dock in 81, 87, and 83 cases. (source: https://arxiv.org/abs/2612.51120v1)
  - 81 reported value — Over 100 simulated formations, the closest-agent, single-agent, and joint rules dock in 81, 87, and 83 cases. (source: https://arxiv.org/abs/2612.51120v1)
  - 87 reported value — Over 100 simulated formations, the closest-agent, single-agent, and joint rules dock in 81, 87, and 83 cases. (source: https://arxiv.org/abs/2612.51120v1)
  - 83 reported value — Over 100 simulated formations, the closest-agent, single-agent, and joint rules dock in 81, 87, and 83 cases. (source: https://arxiv.org/abs/2612.51120v1)
  - 30 reported value — The first two rules select different pairs in 30 formations. (source: https://arxiv.org/abs/2612.51120v1)
  - 14 reported value — In the 14 of these where both pairs dock, single-agent COV lowers control effort by 11% and tracking cost by 17% at the median. (source: https://arxiv.org/abs/2612.51120v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: control, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The first selects the two closest chasers.; The second ranks chasers by a single-agent calculus of variations (COV) cost.; The first two rules select different pairs in 30 formations.; In the 14 of these where both pairs dock, single-agent COV lowers control effort by 11% and tracking cost by 17% at the median.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `kalman_navigation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-51120/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-51120/index.md#reproduction-report)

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
