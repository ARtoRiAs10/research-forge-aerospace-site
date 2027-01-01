# Derived rigid bodies in global-coordinate multibody DAEs: hybrid relative-coordinate embedding and single-sweep analytical RNEA linearization

- Paper: [2612.51133](https://arxiv.org/abs/2612.51133v1)
- Authors: Zhiwen Xiao, Zhilu Qi, Jiayi Zhou, Gexue Ren
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.3459
- Topics: Structures & Composites, Aerodynamics & CFD

## Abstract

Global-coordinate differential-algebraic equation (DAE) solvers couple rigid bodies, structural finite elements, contact, and nonholonomic constraints through local interfaces, yet articulated subassemblies introduce large sets of joint coordinates and multipliers. Eliminating tree joints reduces system dimension but couples each descendant to a moving support, where repeated marker queries and numerical differentiation can absorb the linear-solve savings. This paper develops a derived rigid body (DRB) formulation that embeds relative-coordinate subtrees as standard elements attached to any global marker, including eccentric mounts on deforming six-degree-of-freedom (6-DOF) structural finite-element nodes, across product-of-exponentials pairs, principal-ball-rebased $\mathrm{SO}(3)$ spherical joints, affine couplings, $t_0$ rank-revealing QR loop closures, and six-component subtree reaction recovery. A generation-stamped preorder window isolates perturbed evaluations while providing constant-time nominal marker lookup, and a moving-point spatial composite seven-tuple assembles the exact implicit backward differentiation formula tangent across rigid and eccentric 6-DOF finite-element roots in one $O((d_u+m_0)N_u+m_0^2)$ Newton-Euler sweep. On a spatial deployable truss with two pre-twisted Timoshenko ribs, the DAE contracts from $375$ to $119$ unknowns with root reaction norms recovered to $3.20\times 10^{-5}$ normalized root-mean-square deviation. Preorder lookup accelerates loaded-chain residuals by $15.11\times$, while shallow and deep spanning trees of a closed-loop ladder differ by $13.55\times$ in runtime at identical $257$-equation dimension.

## Summary (pipeline, original wording)

- **Problem:** Global-coordinate differential-algebraic equation (DAE) solvers couple rigid bodies, structural finite elements, contact, and nonholonomic constraints through local interfaces, yet articulated subassemblies introduce large sets of joint coordinates and multipliers.
- **Method:** This paper develops a derived rigid body (DRB) formulation that embeds relative-coordinate subtrees as standard elements attached to any global marker, including eccentric mounts on deforming six-degree-of-freedom (6-DOF) structural finite-element nodes, across product-of-exponentials pairs, principal-ball-rebased $\mathrm{SO}(3)$ spherical joints, affine couplings, $t_0$ rank-revealing QR loop closures, and six-component subtree reaction recovery.
- **Key result:** Eliminating tree joints reduces system dimension but couples each descendant to a moving support, where repeated marker queries and numerical differentiation can absorb the linear-solve savings.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{SO}(3)$; $t_0$; $O((d_u+m_0)N_u+m_0^2)$
- **Source:** https://arxiv.org/abs/2612.51133v1
- **Key numbers:**
  - 375 reported value — On a spatial deployable truss with two pre-twisted Timoshenko ribs, the DAE contracts from $375$ to $119$ unknowns with root reaction norms recovered to $3.20\times 10^{-5}$ normalized root-mean-squar (source: https://arxiv.org/abs/2612.51133v1)
  - 119 reported value — On a spatial deployable truss with two pre-twisted Timoshenko ribs, the DAE contracts from $375$ to $119$ unknowns with root reaction norms recovered to $3.20\times 10^{-5}$ normalized root-mean-squar (source: https://arxiv.org/abs/2612.51133v1)
  - 3.2 reported value — On a spatial deployable truss with two pre-twisted Timoshenko ribs, the DAE contracts from $375$ to $119$ unknowns with root reaction norms recovered to $3.20\times 10^{-5}$ normalized root-mean-squar (source: https://arxiv.org/abs/2612.51133v1)
  - 10 reported value — On a spatial deployable truss with two pre-twisted Timoshenko ribs, the DAE contracts from $375$ to $119$ unknowns with root reaction norms recovered to $3.20\times 10^{-5}$ normalized root-mean-squar (source: https://arxiv.org/abs/2612.51133v1)
  - 15.11 reported value — Preorder lookup accelerates loaded-chain residuals by $15.11\times$, while shallow and deep spanning trees of a closed-loop ladder differ by $13.55\times$ in runtime at identical $257$-equation dimens (source: https://arxiv.org/abs/2612.51133v1)
  - 13.55 reported value — Preorder lookup accelerates loaded-chain residuals by $15.11\times$, while shallow and deep spanning trees of a closed-loop ladder differ by $13.55\times$ in runtime at identical $257$-equation dimens (source: https://arxiv.org/abs/2612.51133v1)

## Buildability

- Method family: six_dof_flight_sim
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (six_dof_flight_sim)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (six_dof_flight_sim); +1: practical cues: deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Preorder lookup accelerates loaded-chain residuals by $15.11\times$, while shallow and deep spanning trees of a closed-loop ladder differ by $13.55\times$ in runtime at identical $257$-equation dimension.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template six_dof_flight_sim
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `six_dof_flight_sim`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-aerospace-site/prototypes/2612-51133/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-aerospace-site/prototypes/2612-51133/index.md#reproduction-report)

```python
"""Rigid-body 6-DoF flight dynamics with quaternion attitude kinematics (RK4).

Educational simulation only — NOT FLIGHT-CERTIFIED.
"""
from __future__ import annotations
import math
import numpy as np

G = 9.81
MASS = 1200.0
S_REF = 16.2
RHO = 1.225


def quat_mul(a, b):
    aw, ax, ay, az = a
    bw, bx, by, bz = b
    return np.array([
        aw*bw - ax*bx - ay*by - az*bz,
        aw*bx + ax*bw + ay*bz - az*by,
        aw*by - ax*bz + ay*bw + az*bx,
        aw*bz + ax*by - ay*bx + az*bw,
    ])


def quat_to_rot(q):
    w, x, y, z = q
    n = math.sqrt(w*w + x*x + y*y + z*z)
    w, x, y, z = w/n, x/n, y/n, z/n
    return np.array([
        [1-2*(y*y+z*z), 2*(x*y-z*w), 2*(x*z+y*w)],
        [2*(x*y+z*w), 1-2*(x*x+z*z), 2*(y*z-x*w)],
        [2*(x*z-y*w), 2*(y*z+x*w), 1-2*(x*x+y*y)],
    ])


def derivatives(state, controls, cl=0.5, cd=0.05):
    """state = [x,y,z, vx,vy,vz, qw,qx,qy,qz, p,q,r]; controls = [thrust, ail, elev, rud]."""
    pos = state[0:3]; vel = state[3:6]; q = state[6:10]; omega = state[10:13]
    thrust, ail, elev, rud = controls
    R = quat_to_rot(q)
    vb = R.T @ vel
    speed = float(np.linalg.norm(vb))
    qbar = 0.5 * RHO * speed * speed
    alpha = math.atan2(-vb[2], vb[0]) if (speed > 1e-6 and vb[0] > 1e-6) else 0.0
    alpha = max(-0.35, min(0.35, alpha))
    lift = qbar * S_REF * cl * alpha
    drag = qbar * S_REF * cd
    fb = np.array([thrust - drag, 0.0, -lift])
    acc = (R @ fb) / MASS + np.array([0.0, 0.0, -G])
    # Quaternion kinematics: qdot = 0.5 * q * (0, omega)
    qdot = 0.5 * quat_mul(q, np.array([0.0, omega[0], omega[1], omega[2]]))
    # Simple control moments (illustrative gains)
    inertia = np.array([1200.0, 1500.0, 2200.0])
    moments = np.array([ail * 300.0, elev * 500.0, rud * 300.0])
    omdot = (moments - np.cross(omega, inertia * omega)) / inertia
    return np.concatenate([vel, acc, qdot, omdot])


def rk4_step(state, controls, dt, **kwargs):
    k1 = derivatives(state, controls, **kwargs)
    k2 = derivatives(state + 0.5*dt*k1, controls, **kwargs)
    k3 = derivatives(state + 0.5*dt*k2, controls, **kwargs)
    k4 = derivatives(state + dt*k3, controls, **kwargs)
    out = state + dt*(k1 + 2*k2 + 2*k3 + k4)/6.0
    q = out[6:10]
    out[6:10] = q / np.linalg.norm(q)
    return out


def simulate(state0, controls, dt=0.02, steps=250):
    state = np.asarray(state0, dtype=float).copy()
    traj = [state.copy()]
    for _ in range(steps):
        state = rk4_step(state, controls, dt)
        traj.append(state.copy())
    return np.array(traj)


def initial_state(z0=1000.0, vx0=80.0):
    return np.array([0, 0, z0, vx0, 0, 0, 1, 0, 0, 0, 0, 0, 0], dtype=float)
```
