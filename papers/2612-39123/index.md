# An Efficient Integrated Residual Integrator for Direct Multiple Shooting in Optimal Control

- Paper: [2612.39123](https://arxiv.org/abs/2612.39123v1)
- Authors: Kailai Shi, Eric C. Kerrigan, Simos A. Evangelou
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We propose an integrator for direct multiple shooting in optimal control that minimises the squared norm of the residual of the dynamics integrated over each shooting interval. The residual is thereby suppressed over the whole interval rather than at collocation points only. Existing integrated residual methods are all collocation-type, so the residual minimisation enters the nonlinear program as a constraint with vanishing gradients or a penalty that needs repeated solves, with neither formulation being easy to warm start. We instead build the residual minimisation into the integrator of direct multiple shooting, leaving the structure of the nonlinear program unchanged. The integrator is implemented in acados and benchmarked against its implicit Runge-Kutta integrator, showing improved efficiency for a range of problems. Compared with Gauss-Legendre, it reaches a post-assessed residual up to 17.6 times smaller on the same mesh and has a better stiff limit.

## Summary (pipeline, original wording)

_No summary generated._
