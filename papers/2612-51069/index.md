# AI-Based, Hybrid and Classical PDE Solvers for Porous-Media Flow in Petroleum Engineering: A Critical Systematic Review with Verified Case Studies

- Paper: [2612.51069](https://arxiv.org/abs/2612.51069v1)
- Authors: Yingchao Huang, Mengyuan Peng, Shanshan Yao, Fanhua Zeng
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Machine-learning solvers for the partial differential equations of flow in porous media are spreading through petroleum engineering and adjacent subsurface-energy fields, and their reported speed-ups over classical simulation inform which methods are adopted. Whether these claims hold depends on how the solvers were evaluated. This review asks when AI-based solvers help in these fields and how that can be judged. Following PRISMA 2020, we reviewed a random sample of 394 studies published since 2019: 56.3 percent compare with no classical solver, only 8.1 percent verify their reference solution, fewer than one speed-up claim in ten counts the training, and none combines an efficient classical baseline with a comparison at equal accuracy or runtime. We then tested these claims in 507 runs of ten methods on five parabolic, hyperbolic and coupled cases with verified references. Standard physics-informed networks missed every accuracy target, and adding the strong-form residual to a DeepONet, as configured here, degraded it in every family. A classical reduced-order surrogate built from the same data was more accurate than default-configured neural operators in diffusion problems. The operators did better only on a moving shock and broke even against the cheapest equally accurate classical solver after 5,000 to 90,000 queries. A grossly wrong reference reversed the ranking of the methods. Learned solvers therefore pay off for many-query tasks beyond break-even and where classical surrogates fail, but not for single forward solves. This is the first review to measure evaluation practice in this literature and to test its claims on verified problems. Its decision framework, reporting checklist and open benchmark suite give a common basis for judging new solvers.

## Summary (pipeline, original wording)

_No summary generated._
