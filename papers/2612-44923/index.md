# The Shipwrecked Sailor's Challenge: 15 Questions that Spatial Mapping Theories Should Support

- Paper: [2612.44923](https://arxiv.org/abs/2612.44923v1)
- Authors: Paria Mehrani, Markus D. Solbach, John K. Tsotsos
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #52 · Score: 0.2995
- Topics: Aerodynamics & CFD, Hypersonics, Guidance, Navigation & Control

## Abstract

There is great interest recently in world models, specifically, the ways in which intelligent systems represent the external world and use that representation to reason, plan, act and affect real environments. Tolman's seminal cognitive map had the same intent and spawned a wealth of ideas. We examine here a spatial model-focussed literature on this topic, human, rodent, and machine, from a different vantage point than seen previously. We imagine a realistic scenario where no model or map of the spatial environment is available and consider the questions one might ask of a spatial map if one is truly lost. We pose 15 questions in a hypothetical yet realistic setting and examine 21 different spatial mapping system models to see how they might support their answers. These models were selected by whether they might be considered afferent-computable mapping architectures, i.e., consider how actual sensory inputs are used, such as vision or vestibular. Within that group, some are physically embodied and others are purely analytical or theoretical. Most proposals seem quite discipline-related and overall only do a fair job on this task (our main interest is in human mapping). Our intent was to identify gaps and directions for future research, and to this end we make several points. The creation of spatial maps seems insufficiently developed with most efforts emphasizing on use for navigation not on building and maintaining a map. How sensory information flows through the mapping system is mostly unaddressed. Suggestions for how this might be approached are made including ideas for how retinotopic visual scene representations might be transformed to three-dimensional maps, and how a sequence of proximal, transitional and distal map types might mediate the transition from retinotopic scene representations on their journey to memory.

## Summary (pipeline, original wording)

- **Problem:** There is great interest recently in world models, specifically, the ways in which intelligent systems represent the external world and use that representation to reason, plan, act and affect real environments.
- **Method:** Tolman's seminal cognitive map had the same intent and spawned a wealth of ideas.
- **Key result:** We pose 15 questions in a hypothetical yet realistic setting and examine 21 different spatial mapping system models to see how they might support their answers.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We pose 15 questions in a hypothetical yet realistic setting and examine 21 different spatial mapping system models to see how they might support their answers.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.44923v1
- **Key numbers:**
  - 15 reported value — We pose 15 questions in a hypothetical yet realistic setting and examine 21 different spatial mapping system models to see how they might support their answers. (source: https://arxiv.org/abs/2612.44923v1)
  - 21 reported value — We pose 15 questions in a hypothetical yet realistic setting and examine 21 different spatial mapping system models to see how they might support their answers. (source: https://arxiv.org/abs/2612.44923v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We examine here a spatial model-focussed literature on this topic, human, rodent, and machine, from a different vantage point than seen previously.; We imagine a realistic scenario where no model or map of the spatial environment is available and consider the questions one might ask of a spatial map if one is truly lost.; We pose 15 questions in a hypothetical yet realistic setting and examine 21 different spatial mapping system models to see how they might support their answers.; These models were selected by whether they might be considered afferent-computable mapping architectures, i.e., consider how actual sensory inputs are used, such as vision or vestibular.; Our intent was to identify gaps and directions for future research, and to this end we make several points.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `kalman_navigation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-44923/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-44923/index.md#reproduction-report)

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
