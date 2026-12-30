# A Multiobjective Optimization Framework for Penalty Calibration in Quantum Annealing

- Paper: [2612.46761](https://arxiv.org/abs/2612.46761v1)
- Authors: Pascal Halffmann, David Ribes Marzá, Michael Trebing, Pedro Crespo del Granado, Tatiana González Grandón
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Quantum annealers often handle constraints through penalty terms in a quadratic unconstrained binary optimization (QUBO) model. Weak penalties can favor infeasible solutions, while excessive penalties can obscure cost differences. With several constraint groups, the weights also determine which violations take precedence. We interpret penalty calibration as a lexicographic multiobjective optimization problem and develop a sequential calibration algorithm based on one-directional dichotomic search that preserves earlier priorities under arbitrary tie breaking. For real-valued QUBO criteria, we establish a polynomial bound on the number of exact weighted-sum solves, independent of coefficient magnitudes and without requiring prior knowledge of objective gaps. For inexact solves, we derive necessary and sufficient conditions for preserving the higher-priority optimum under a prescribed additive error tolerance and quantify the resulting loss in the lower-priority objective. Building on this framework, we develop iterative biobjective and multiobjective calibration methods that adapt penalty factors using sampled solutions and repaired reference points. We further propose a modified Nelder--Mead algorithm that exploits lexicographic comparisons to optimize multiple penalty factors jointly without requiring prior knowledge of an optimal solution. We evaluate these methods on 185 unit commitment instances using a D-Wave quantum annealer. Further, we develop a problem-specific repair mechanism. Biobjective calibration and modified Nelder--Mead each find feasible schedules on 182 instances. Biobjective calibration reaches $95\%$ coverage in fewer calls, while Nelder--Mead more frequently returns the cheaper schedule when both methods succeed. A randomized classical baseline achieves comparable feasibility rates, while Gurobi solves the corresponding MIPs faster on every instance.

## Summary (pipeline, original wording)

_No summary generated._
