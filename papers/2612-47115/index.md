# Local Conflict-Based Trajectory Repair for Coordinating Fleets of Car-Like Unmanned Ground Vehicles

- Paper: [2612.47115](https://arxiv.org/abs/2612.47115v1)
- Authors: Batbaina Guikoura, Daniel Bonilla Licea, Giuseppe Silano
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Coordinating fleets of car-like unmanned ground vehicles requires assigning vehicles to goals and computing collision-free, kinematically feasible trajectories. Conflict-Based Search for Car-Like robots (CL-CBS) resolves inter-vehicle collisions by replanning a constrained vehicle's entire trajectory each time a new conflict constraint is introduced, an effort that grows with the planning horizon even when the underlying conflict is temporally localized. This paper presents a sequential coordination framework combining trajectory-aware task assignment with Local Conflict-Based Trajectory Repair (LCBR), a low-level mechanism that replans only a bounded temporal window around each detected conflict, preserves the unaffected trajectory prefix and suffix, and falls back to full-horizon replanning when local repair is infeasible. On 500 feasible instances across three map scales and fleets of up to 30 vehicles, same-conflict comparisons show that LCBR reduces median search expansions by 75% and low-level query runtime by 76% on the largest maps, with only a 0.3% median path-length increase and solver reliability comparable to CL-CBS. A solver-level analysis further shows that these per-query gains attenuate substantially once aggregated over complete problem instances (median runtime reduction of 0.46%), primarily because most instances terminate without triggering any conflict resolution, thereby clarifying when localized repair yields the greatest benefit.

## Summary (pipeline, original wording)

_No summary generated._
