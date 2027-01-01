# Post-linearization physical-state realization for constrained rigid-flexible multibody systems at moving operating points

- Paper: [2612.51110](https://arxiv.org/abs/2612.51110v1)
- Authors: Zhiwen Xiao, Gexue Ren
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.3192
- Topics: Aerodynamics & CFD, Aeroacoustics, Hypersonics

## Abstract

Multibody solvers linearize constrained rigid-flexible systems in independent states selected by numerical pivoting or tangent-space orthogonalization. At moving operating points of rolling vehicles or spinning rotorcraft, state transformations vary along the trajectory, so valid linearizations can report divergent frozen spectra or miss self-excited instabilities. This paper develops a post-linearization theory and procedure realizing exported linearizations in user-specified physical variables without modifying solver code. Compatibility conditions pair frozen-readout exports with cross-time fixed-chart factors and moving-readout LTV exports with direct differentiation. A row-normalized, column-equilibrated residual $ρ_{P,\infty}$ tests reduced-subspace closure invariantly under diagonal unit scaling. Complex resolvent identities, Bauer-Fike bounds, and generalized multi-blade coordinate (MBC) relations quantify approximate closure and harmonic cancellation, with 23 declarations (17 theorems/corollaries, 6 lemmas) machine-checked in Lean 4/Mathlib4. Five implementations (INSIDES, MSC Adams 2020, MuJoCo 4.2.0, Exudyn 1.14.6, symbolic Kane/Lagrange) validate the method on a rolling disk, spinning rotors ($\max|μ|=2.311$), the IFToMM bicycle in straight motion (0-10 m/s, error $\le 3.97\times 10^{-8}$ s$^{-1}$ vs. 22.2 s$^{-1}$ frozen drift) and steady turning ($κ\in[0,0.357]$ m$^{-1}$, $p=4\to 5$ re-closure $ρ_{P,\infty}\le 1.50\times 10^{-5}$), segmented flexible blades ($O(k_{\mathrm{bend}}^{-1})$ decay), and a 118-state (265-coordinate, nine-element 3D Timoshenko-beam) four-loop swashplate rotorcraft, capturing $+1.83$ to $+4.30$ s$^{-1}$ ground resonance across $Ω\in[28,54]$ rad/s (confirmed at $Ω=28$ rad/s by nonlinear DAE integration and 8-slice piecewise-constant Floquet analysis) missed by raw frozen spectra.

## Summary (pipeline, original wording)

- **Problem:** Multibody solvers linearize constrained rigid-flexible systems in independent states selected by numerical pivoting or tangent-space orthogonalization.
- **Method:** This paper develops a post-linearization theory and procedure realizing exported linearizations in user-specified physical variables without modifying solver code.
- **Key result:** A row-normalized, column-equilibrated residual $ρ_{P,\infty}$ tests reduced-subspace closure invariantly under diagonal unit scaling.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $ρ_{P,\infty}$; $\max|μ|=2.311$; $\le 3.97\times 10^{-8}$
- **Source:** https://arxiv.org/abs/2612.51110v1
- **Key numbers:**
  - 23 reported value — Complex resolvent identities, Bauer-Fike bounds, and generalized multi-blade coordinate (MBC) relations quantify approximate closure and harmonic cancellation, with 23 declarations (17 theorems/coroll (source: https://arxiv.org/abs/2612.51110v1)
  - 17 reported value — Complex resolvent identities, Bauer-Fike bounds, and generalized multi-blade coordinate (MBC) relations quantify approximate closure and harmonic cancellation, with 23 declarations (17 theorems/coroll (source: https://arxiv.org/abs/2612.51110v1)
  - 2020 reported value — Five implementations (INSIDES, MSC Adams 2020, MuJoCo 4.2.0, Exudyn 1.14.6, symbolic Kane/Lagrange) validate the method on a rolling disk, spinning rotors ($\max|μ|=2.311$), the IFToMM bicycle in stra (source: https://arxiv.org/abs/2612.51110v1)
  - 4.2 reported value — Five implementations (INSIDES, MSC Adams 2020, MuJoCo 4.2.0, Exudyn 1.14.6, symbolic Kane/Lagrange) validate the method on a rolling disk, spinning rotors ($\max|μ|=2.311$), the IFToMM bicycle in stra (source: https://arxiv.org/abs/2612.51110v1)
  - 1.14 reported value — Five implementations (INSIDES, MSC Adams 2020, MuJoCo 4.2.0, Exudyn 1.14.6, symbolic Kane/Lagrange) validate the method on a rolling disk, spinning rotors ($\max|μ|=2.311$), the IFToMM bicycle in stra (source: https://arxiv.org/abs/2612.51110v1)
  - 2.311 reported value — Five implementations (INSIDES, MSC Adams 2020, MuJoCo 4.2.0, Exudyn 1.14.6, symbolic Kane/Lagrange) validate the method on a rolling disk, spinning rotors ($\max|μ|=2.311$), the IFToMM bicycle in stra (source: https://arxiv.org/abs/2612.51110v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Multibody solvers linearize constrained rigid-flexible systems in independent states selected by numerical pivoting or tangent-space orthogonalization.; 22.2 s$^{-1}$ frozen drift) and steady turning ($κ\in[0,0.357]$ m$^{-1}$, $p=4\to 5$ re-closure $ρ_{P,\infty}\le 1.50\times 10^{-5}$), segmented flexible blades ($O(k_{\mathrm{bend}}^{-1})$ decay), and a 118-state (265-c
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
