# Stochastic maximum principle for multi-dimensional sub-diffusions with general subordinators

- Paper: [2612.45299](https://arxiv.org/abs/2612.45299v1)
- Authors: Shuaiqi Zhang, Zhen-Qing Chen
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #33 · Score: 0.3251
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

We study optimal stochastic control problems for systems in ${\mathbb R}^n$ driven by an anomalous sub-diffusion $B_{L_t}$, where $B$ is a Brownian motion on ${\mathbb R}^d$ and $L$ is the inverse of an independent subordinator with drift $κ\ge 0$ that is not a compound Poisson process. The drift of the state equation and the running cost may contain a part with respect to $dt$ and a part with respect to $dL_t$. The case $κ=0$, in which $dL_t$ is singular with respect to the Lebesgue measure, and the case $κ>0$ are treated in a unified way. We establish the existence and uniqueness of solutions in weighted spaces for backward stochastic differential equations driven by $B_{L_t}$. Stochastic maximum principles are then derived by the spike variation and by the convex variation methods. Each of them consists of two conditions. The first one holds ${\mathbb P} \times dt$-almost everywhere on the set where the undershoot process (also called the age process) of the sub-diffusion is positive. It does not involve the second-order adjoint process, even if the control domain is not convex and the diffusion coefficient contains the control variable. The second one holds ${\mathbb P} \times dL_t$-almost everywhere. When $κ=0$, the two conditions decouple. Together they are equivalent to a single condition with respect to the measure ${\mathbb P} \times d(t+L_t)$. Sufficient conditions for optimality are also given. To illustrate the main results of this paper, three examples are solved explicitly: a linear quadratic problem, the problem of reaching a target wealth in a market with a sub-diffusive stock price, and a problem in which the control is the volatility of the state process. In the last example, the optimal control depends on the undershoot process.

## Summary (pipeline, original wording)

- **Problem:** We study optimal stochastic control problems for systems in ${\mathbb R}^n$ driven by an anomalous sub-diffusion $B_{L_t}$, where $B$ is a Brownian motion on ${\mathbb R}^d$ and $L$ is the inverse of an independent subordinator with drift $κ\ge 0$ that is not a compound Poisson process.
- **Method:** To illustrate the main results of this paper, three examples are solved explicitly: a linear quadratic problem, the problem of reaching a target wealth in a market with a sub-diffusive stock price, and a problem in which the control is the volatility of the state process.
- **Key result:** We study optimal stochastic control problems for systems in ${\mathbb R}^n$ driven by an anomalous sub-diffusion $B_{L_t}$, where $B$ is a Brownian motion on ${\mathbb R}^d$ and $L$ is the inverse of an independent subordinator with drift $κ\ge 0$ that is not a compound Poisson process.
- **Claimed novelty:** The first one holds ${\mathbb P} \times dt$-almost everywhere on the set where the undershoot process (also called the age process) of the sub-diffusion is positive.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** ${\mathbb R}^n$; $B_{L_t}$; $is a Brownian motion on$
- **Source:** https://arxiv.org/abs/2612.45299v1

## Buildability

- Method family: trajectory_optimizer
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (trajectory_optimizer); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (trajectory_optimizer); +1: practical cues: efficient, control
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We study optimal stochastic control problems for systems in ${\mathbb R}^n$ driven by an anomalous sub-diffusion $B_{L_t}$, where $B$ is a Brownian motion on ${\mathbb R}^d$ and $L$ is the inverse of an independent subor; We establish the existence and uniqueness of solutions in weighted spaces for backward stochastic differential equations driven by $B_{L_t}$.; Stochastic maximum principles are then derived by the spike variation and by the convex variation methods.; The first one holds ${\mathbb P} \times dt$-almost everywhere on the set where the undershoot process (also called the age process) of the sub-diffusion is positive.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template trajectory_optimizer
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `trajectory_optimizer`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-45299/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-45299/index.md#reproduction-report)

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
