# When World Models Stall: Execution-Conditioned Planning in Latent Space

- Paper: [2612.37206](https://arxiv.org/abs/2612.37206v1)
- Authors: Chen Lin, Hongwei Wang, Yiyang Tu, Jiacheng Zhou, Shuangkang Fang, Bin Li
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3812
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Latent world models can plan directly from image goals, yet their objective remains Markovian and memoryless: it measures only the predicted distance to the goal and keeps no record of what the controller has already tried. When model mismatch, non-convex latent geometry, or multi-branch scale asymmetries prevent a plan from making progress, replanning from nearly the same state minimizes the same cost and reproduces the failed actions, trapping the active controller in a closed-loop limit cycle we call a stall. We propose Execution-Conditioned Planning (ECP), a framework that turns an episode's own execution history into a corrective planning signal. ECP detects stalls by comparing recent latent movement with remaining goal distance. It remembers stalled states to discourage revisits without penalizing the goal, and temporarily increases the weight of unfinished proprioceptive goal components. Inspired by DART and ACT, we pair noisy, interaction-biased training data with sustained planning corrections at inference. ECP adds no learned parameters, acts entirely through the existing action optimizer, and applies to both frozen and online-adapted world models. On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). With AdaJEPA, success reaches 77.7%. On PushT, we achieve 63.7% mean success across six visual shifts, 7.4 points above the strongest baseline. ECP improves Maze navigation without regressions and reduces Rope Chamfer distance by 30.2% with DINO-WM.

## Summary (pipeline, original wording)

- **Problem:** Latent world models can plan directly from image goals, yet their objective remains Markovian and memoryless: it measures only the predicted distance to the goal and keeps no record of what the controller has already tried.
- **Method:** We propose Execution-Conditioned Planning (ECP), a framework that turns an episode's own execution history into a corrective planning signal.
- **Key result:** It remembers stalled states to discourage revisits without penalizing the goal, and temporarily increases the weight of unfinished proprioceptive goal components.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Latent world models can plan directly from image goals, yet their objective remains Markovian and memoryless: it measures only the predicted distance to the goal and keeps no record of what the controller has already tried.; When model mismatch, non-convex latent geometry, or multi-branch scale asymmetries prevent a plan from making progress, replanning from nearly the same state minimizes the same cost and reproduces the failed actions, trapping the active controller in a closed-loop limit cycle we call a stall.; ECP detects stalls by comparing recent latent movement with remaining goal distance.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37206v1
- **Key numbers:**
  - 43.7 reported value (%) — On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). (source: https://arxiv.org/abs/2612.37206v1)
  - 72.3 reported value (%) — On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). (source: https://arxiv.org/abs/2612.37206v1)
  - 28.6 reported value — On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). (source: https://arxiv.org/abs/2612.37206v1)
  - 69.4 reported value (%) — On PushObj, success rises from 43.7% to 72.3% (+28.6 points) with a frozen ResNet world model, surpassing online-adapting AdaJEPA (69.4%). (source: https://arxiv.org/abs/2612.37206v1)
  - 77.7 reported value (%) — With AdaJEPA, success reaches 77.7%. (source: https://arxiv.org/abs/2612.37206v1)
  - 63.7 reported value (%) — On PushT, we achieve 63.7% mean success across six visual shifts, 7.4 points above the strongest baseline. (source: https://arxiv.org/abs/2612.37206v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: When model mismatch, non-convex latent geometry, or multi-branch scale asymmetries prevent a plan from making progress, replanning from nearly the same state minimizes the same cost and reproduces the failed actions, tra; We propose Execution-Conditioned Planning (ECP), a framework that turns an episode's own execution history into a corrective planning signal.; ECP detects stalls by comparing recent latent movement with remaining goal distance.; Inspired by DART and ACT, we pair noisy, interaction-biased training data with sustained planning corrections at inference.; On PushT, we achieve 63.7% mean success across six visual shifts, 7.4 points above the strongest baseline.; ECP improves Maze navigation without regressions and reduces Rope Chamfer distance by 30.2% with DINO-WM.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `kalman_navigation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-37206/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-37206/index.md#reproduction-report)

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
