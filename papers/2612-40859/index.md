# Radio Pulsar Navigation Systems: System Architecture and Design Considerations

- Paper: [2612.40859](https://arxiv.org/abs/2612.40859v1)
- Authors: Raj Thilak Rajan, Jasmina Lazendic-Galloway, Richard Heusdens, Mark J. Bentum
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #27 · Score: 0.3274
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD, Orbital Mechanics, Space Systems

## Abstract

Accurate navigation and timing on Earth and in near-Earth space rely primarily on global navigation satellite systems (GNSS), whose signals are degraded in obstructed environments, vulnerable to jamming and spoofing, and unavailable in deep space. Pulsars, i.e., pulsating neutron stars, offer a complementary solution as natural beacons: the times of arrival (TOAs) of pulses from several pulsars with known timing models yield the position, velocity and clock offset of the receiver. Radio pulsar navigation has historically been seen as less plausible than its X-ray counterpart, due to the need for large antennas. We revisit it from a system-level perspective for terrestrial and space platforms, and argue that the radio band offers a larger pulsar population, a mature timing infrastructure, coherent signal processing and ground testability. We present a receiver architecture, from antenna to navigation filter, and relate its subsystems to the radiometer equation. In particular, we propose a pulsar-gated and whitened array processing approach, which estimates the steering vectors of bright pulsars under strong radio-frequency interference, enabling both beamforming and attitude estimation with a single array. For an example vehicle-mounted array of 8 m$^2$, the brightest pulsars yield a range error of approximately 1-2 km within one hour, which can bound inertial navigation drift along the line of sight or discipline the on-board clock, whereas a standalone solution i.e., position and clock from at least four pulsars, requires larger apertures.

## Summary (pipeline, original wording)

- **Problem:** Accurate navigation and timing on Earth and in near-Earth space rely primarily on global navigation satellite systems (GNSS), whose signals are degraded in obstructed environments, vulnerable to jamming and spoofing, and unavailable in deep space.
- **Method:** We present a receiver architecture, from antenna to navigation filter, and relate its subsystems to the radiometer equation.
- **Key result:** For an example vehicle-mounted array of 8 m$^2$, the brightest pulsars yield a range error of approximately 1-2 km within one hour, which can bound inertial navigation drift along the line of sight or discipline the on-board clock, whereas a standalone solution i.e., position and clock from at least four pulsars, requires larger apertures.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $^2$
- **Source:** https://arxiv.org/abs/2612.40859v1

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation); +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We revisit it from a system-level perspective for terrestrial and space platforms, and argue that the radio band offers a larger pulsar population, a mature timing infrastructure, coherent signal processing and ground te; We present a receiver architecture, from antenna to navigation filter, and relate its subsystems to the radiometer equation.; In particular, we propose a pulsar-gated and whitened array processing approach, which estimates the steering vectors of bright pulsars under strong radio-frequency interference, enabling both beamforming and attitude es
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `kalman_navigation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-40859/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-40859/index.md#reproduction-report)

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
