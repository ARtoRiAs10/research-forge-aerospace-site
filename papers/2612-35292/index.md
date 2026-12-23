# FlowCloth: Real-Time Cloth State Estimation for Robotic Manipulation via Conditional Flow Matching

- Paper: [2612.35292](https://arxiv.org/abs/2612.35292v1)
- Authors: Carlos Jiménez-Farfán, Irene Garcia-Camacho, Jay Kamat, Júlia Borràs
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3389
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Closed-loop cloth manipulation needs the full 3D state of the cloth, including its self-occluded layers, from a single depth view at camera rate. Diffusion-based estimators can represent this ambiguity, but their iterative sampling is too slow for control. We present FlowCloth, a 4-step conditional flow-matching estimator that predicts the full cloth mesh from a partial point cloud. On the test set of the TRTM dataset, with the same architecture and data, it is more accurate than its diffusion counterpart and 25x faster. This dataset targets crumpled cloth. We complement it with 11k simulated table-top folds, which lower the folded-corner error of FlowCloth and of the TRTM GNN by more than 10x. In real-cloth experiments, training on fold data alone causes false fold estimations on flat cloth, which we resolve with an observation relief and a size-aware template. On 40 real folding rollouts, FlowCloth fits the observed cloth with a Chamfer distance of 5.8 mm, against 12.1 mm for TRTM with the same folds and about 10 mm for diffusion, at 12.7 FPS on a consumer GPU. A 1-step contour-only variant of FlowCloth runs at 23 FPS and, with a fold planner, grasped a corner in all 10 robot trials and reached the goal in 8. Project page: https://flow-cloth.github.io/

## Summary (pipeline, original wording)

- **Problem:** Closed-loop cloth manipulation needs the full 3D state of the cloth, including its self-occluded layers, from a single depth view at camera rate.
- **Method:** We present FlowCloth, a 4-step conditional flow-matching estimator that predicts the full cloth mesh from a partial point cloud.
- **Key result:** Closed-loop cloth manipulation needs the full 3D state of the cloth, including its self-occluded layers, from a single depth view at camera rate.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** TRTM, This
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35292v1
- **Key numbers:**
  - 25 reported value (x) — On the test set of the TRTM dataset, with the same architecture and data, it is more accurate than its diffusion counterpart and 25x faster. (source: https://arxiv.org/abs/2612.35292v1)
  - 11 reported value — We complement it with 11k simulated table-top folds, which lower the folded-corner error of FlowCloth and of the TRTM GNN by more than 10x. (source: https://arxiv.org/abs/2612.35292v1)
  - 10 reported value (x) — We complement it with 11k simulated table-top folds, which lower the folded-corner error of FlowCloth and of the TRTM GNN by more than 10x. (source: https://arxiv.org/abs/2612.35292v1)
  - 40 reported value — On 40 real folding rollouts, FlowCloth fits the observed cloth with a Chamfer distance of 5.8 mm, against 12.1 mm for TRTM with the same folds and about 10 mm for diffusion, at 12.7 FPS on a consumer  (source: https://arxiv.org/abs/2612.35292v1)
  - 5.8 reported value — On 40 real folding rollouts, FlowCloth fits the observed cloth with a Chamfer distance of 5.8 mm, against 12.1 mm for TRTM with the same folds and about 10 mm for diffusion, at 12.7 FPS on a consumer  (source: https://arxiv.org/abs/2612.35292v1)
  - 12.1 reported value — On 40 real folding rollouts, FlowCloth fits the observed cloth with a Chamfer distance of 5.8 mm, against 12.1 mm for TRTM with the same folds and about 10 mm for diffusion, at 12.7 FPS on a consumer  (source: https://arxiv.org/abs/2612.35292v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: real-time, control, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We present FlowCloth, a 4-step conditional flow-matching estimator that predicts the full cloth mesh from a partial point cloud.; We complement it with 11k simulated table-top folds, which lower the folded-corner error of FlowCloth and of the TRTM GNN by more than 10x.; In real-cloth experiments, training on fold data alone causes false fold estimations on flat cloth, which we resolve with an observation relief and a size-aware template.; A 1-step contour-only variant of FlowCloth runs at 23 FPS and, with a fold planner, grasped a corner in all 10 robot trials and reached the goal in 8.
- Inputs: paper abstract and metadata; dataset: TRTM; dataset: This; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `kalman_navigation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-35292/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-35292/index.md#reproduction-report)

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
