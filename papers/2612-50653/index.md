# LoopSPICE: Modified Loop Analysis for Transistor-Level Circuit Simulation, Stability Localization, and Stabilization

- Paper: [2612.50653](https://arxiv.org/abs/2612.50653v1)
- Authors: Tianshi Wang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Verifying stability in analog, mixed-signal, and RF circuits still relies heavily on manual judgement. Standard methods such as loop-breaking probes (stb) and external two-port criteria ($K$, $μ$) act as post-hoc checks on nodal simulators; they require designers to guess where an oscillation might form and can miss instabilities in common-mode loops, multi-crossing feedback paths, or symmetric multi-branch stages. We present LoopSPICE, a circuit simulator that formulates network equations directly in modified loop coordinates, pairing independent fundamental loop currents with spanning-tree branch voltages and internal device states. This variable choice lets voltage-controlled transistor models evaluate forward without branchwise inversion, while reusing the compact models, time integration, and convergence controls of an existing SPICE engine. Because closed-circuit loop currents are explicit unknowns, generalized eigenanalysis automatically combines arbitrary spanning-tree cycles into physical unstable loops without breaking the circuit, avoiding the pole-zero cancellations that limit single-node impedance checks. A multi-forest sparse cycle pursuit algorithm reduces dense modal eigenvectors into a few readable schematic loops, and adjoint residue sensitivities guide the placement and sizing of DC-blocking series $R$-$C$ or symmetry-selective dampers. We also show how the formulation extends to periodic steady-state Floquet analysis, harmonic balance, Verilog-A models, and rational Touchstone (.sNp) macromodels. Simulation studies across CMOS device libraries, oscillators, analog feedback blocks, public benchmark designs, and multistage RF amplifiers confirm accuracy and speed comparable to nodal simulation, while catching, localizing, and stabilizing hidden oscillations.

## Summary (pipeline, original wording)

_No summary generated._
