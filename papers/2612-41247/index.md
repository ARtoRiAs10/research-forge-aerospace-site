# PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction

- Paper: [2612.41247](https://arxiv.org/abs/2612.41247v1)
- Authors: Wenxuan Ma, Jens Beißwenger, Anna Manasyan, Georg Martius, Wieland Brendel
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #51 · Score: 0.2993
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Physics-based retargeting of human motions provides dynamically feasible trajectories as high quality training data for general robot control, but retargeting whole-body motions that involve human-object interaction is difficult. Trajectory optimization, the main approach to this problem, has so far worked mostly on hand-only manipulation clips or full-body motions without objects. We present Policy-Prior-Anchored Trajectory Optimization (PPATO), which extends this success to whole-body manipulation by introducing a general locomotion-tracking policy into the optimization loop. This surprisingly simple addition provides a strong prior for whole-body optimization that shrinks the effective search space. It allows the solver to concentrate more on handling the objects rather than keeping balance and refining body posture. With PPATO, the retargeted motions achieve an 87.2% success rate on OMOMO and halves the object tracking error of the strongest baseline. It is also 1.4x faster because it needs only half as many samples per iteration. Using these higher-quality retargeted motions, we train a multi-clip box-carrying policy that achieves an 89.1% success rate in simulation. Together, these results establish PPATO as a scalable source of physically consistent whole-body interaction data, a key step towards general-purpose humanoid loco-manipulation policies.

## Summary (pipeline, original wording)

- **Problem:** Trajectory optimization, the main approach to this problem, has so far worked mostly on hand-only manipulation clips or full-body motions without objects.
- **Method:** We present Policy-Prior-Anchored Trajectory Optimization (PPATO), which extends this success to whole-body manipulation by introducing a general locomotion-tracking policy into the optimization loop.
- **Key result:** With PPATO, the retargeted motions achieve an 87.2% success rate on OMOMO and halves the object tracking error of the strongest baseline.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41247v1
- **Key numbers:**
  - 87.2 reported value (%) — With PPATO, the retargeted motions achieve an 87.2% success rate on OMOMO and halves the object tracking error of the strongest baseline. (source: https://arxiv.org/abs/2612.41247v1)
  - 1.4 reported value (x) — It is also 1.4x faster because it needs only half as many samples per iteration. (source: https://arxiv.org/abs/2612.41247v1)
  - 89.1 reported value (%) — Using these higher-quality retargeted motions, we train a multi-clip box-carrying policy that achieves an 89.1% success rate in simulation. (source: https://arxiv.org/abs/2612.41247v1)

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: control, optimization, fast
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We present Policy-Prior-Anchored Trajectory Optimization (PPATO), which extends this success to whole-body manipulation by introducing a general locomotion-tracking policy into the optimization loop.; Using these higher-quality retargeted motions, we train a multi-clip box-carrying policy that achieves an 89.1% success rate in simulation.; Together, these results establish PPATO as a scalable source of physically consistent whole-body interaction data, a key step towards general-purpose humanoid loco-manipulation policies.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `trajectory_optimizer`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-41247/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-41247/index.md#reproduction-report)

```python
"""1-D point-mass thrust trajectory optimizer via projected gradient ascent on a
discretized control profile. Educational simulation only — NOT FLIGHT-CERTIFIED.
"""
from __future__ import annotations
import numpy as np

G = 9.81
MASS = 1000.0
DRAG_K = 0.002
MAX_THRUST = 30000.0


def simulate(thrust_profile, dt=0.1, x0=0.0, v0=0.0):
    """Integrate x'=v, v'=T/m - g - k v|v|. Returns final altitude and peak g-load."""
    x, v = float(x0), float(v0)
    for thrust in thrust_profile:
        acc = float(thrust) / MASS - G - DRAG_K * v * abs(v)
        v = v + acc * dt
        x = x + v * dt
    return x, v


def objective(thrust_profile, dt=0.1):
    return simulate(thrust_profile, dt)[0]


def optimize(n_steps=40, budget=40000.0, iterations=60, lr=0.05, dt=0.1, seed=0):
    """Maximize final altitude subject to 0<=T<=MAX_THRUST and total impulse <= budget."""
    rng = np.random.default_rng(seed)
    profile = np.full(n_steps, 800.0)
    profile = project(profile, budget, dt)
    best = objective(profile, dt)
    best_profile = profile.copy()
    for _ in range(iterations):
        grad = np.zeros(n_steps)
        eps = 1e-2
        for i in range(n_steps):
            trial = profile.copy()
            trial[i] += eps
            grad[i] = (objective(trial, dt) - best) / eps
        profile = project(profile + lr * grad, budget, dt)
        val = objective(profile, dt)
        if val > best:
            best, best_profile = val, profile.copy()
    return best_profile, best


def project(profile, budget=40000.0, dt=0.1):
    p = np.clip(np.asarray(profile, dtype=float), 0.0, MAX_THRUST)
    total = float(np.sum(p) * dt)
    if total > budget and total > 0:
        p = p * (budget / total)
    return p
```
