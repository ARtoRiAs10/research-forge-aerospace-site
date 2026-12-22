# Well-Posedness of Degenerate Equilibrium Hamilton--Jacobi--Bellman Equations

- Paper: [2612.35173](https://arxiv.org/abs/2612.35173v1)
- Authors: Qi Lü, Bowen Ma, Hanxiao Wang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.2841
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

This paper studies the equilibrium Hamilton-Jacobi-Bellman equation for a time-inconsistent stochastic optimal control problem with non-exponential discounting, where the diffusion coefficient may be degenerate and may depend on the control. We first show that, even for smooth data and a Hamiltonian uniformly convex in the control, a continuous equilibrium need not exist. This motivates us to introduce a graph solution, which assigns to each initial pair a set of cost profiles; each profile records the cost of a given control as a function of the evaluation time. Under a compact control set, bounded uniformly continuous data, and dynamics uniformly Lipschitz in the state, we establish the existence of a greatest graph solution that contains every other graph solution. If the discount function is continuously differentiable in the evaluation time, single-valued graph solutions are precisely the continuous equilibria. Under this additional assumption, we prove the existence of a continuous equilibrium when the diffusion is locally uniformly elliptic outside a closed set on which both the drift and the diffusion vanish. We also give sufficient conditions for uniqueness and continuous dependence on the data. Finally, we show that a smooth positive normalized discount function common to the running and terminal costs is multiplicative if and only if every admissible choice of the remaining data yields a unique continuous equilibrium on the time triangle.

## Summary (pipeline, original wording)

- **Problem:** This paper studies the equilibrium Hamilton-Jacobi-Bellman equation for a time-inconsistent stochastic optimal control problem with non-exponential discounting, where the diffusion coefficient may be degenerate and may depend on the control.
- **Method:** This paper studies the equilibrium Hamilton-Jacobi-Bellman equation for a time-inconsistent stochastic optimal control problem with non-exponential discounting, where the diffusion coefficient may be degenerate and may depend on the control.
- **Key result:** Finally, we show that a smooth positive normalized discount function common to the running and terminal costs is multiplicative if and only if every admissible choice of the remaining data yields a unique continuous equilibrium on the time triangle.
- **Claimed novelty:** We first show that, even for smooth data and a Hamiltonian uniformly convex in the control, a continuous equilibrium need not exist.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Under this additional assumption, we prove the existence of a continuous equilibrium when the diffusion is locally uniformly elliptic outside a closed set on which both the drift and the diffusion vanish.
- **Limitations:** Finally, we show that a smooth positive normalized discount function common to the running and terminal costs is multiplicative if and only if every admissible choice of the remaining data yields a unique continuous equilibrium on the time triangle.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35173v1

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: efficient, control
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We first show that, even for smooth data and a Hamiltonian uniformly convex in the control, a continuous equilibrium need not exist.; Under a compact control set, bounded uniformly continuous data, and dynamics uniformly Lipschitz in the state, we establish the existence of a greatest graph solution that contains every other graph solution.; Under this additional assumption, we prove the existence of a continuous equilibrium when the diffusion is locally uniformly elliptic outside a closed set on which both the drift and the diffusion vanish.; We also give sufficient conditions for uniqueness and continuous dependence on the data.; Finally, we show that a smooth positive normalized discount function common to the running and terminal costs is multiplicative if and only if every admissible choice of the remaining data yields a unique continuous equi
- Inputs: paper abstract and metadata; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `trajectory_optimizer`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-35173/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-35173/index.md#reproduction-report)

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
