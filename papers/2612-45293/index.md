# When Corruption Looks Normal: Identical Inputs, Incompatible Observer Actions

- Paper: [2612.45293](https://arxiv.org/abs/2612.45293v1)
- Authors: Aditi Acharya, Andrew Fleck
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Observer scheduling can fail before policy design begins: a prescribed information interface can map histories requiring incompatible next actions to the same scheduler input. We formalize this failure as information-action geometry under causal compression. Coherent corruption makes the obstruction physically consequential by allowing a bounded, diagnostically nominal observer to follow the wrong physical interface. An exact fiberwise criterion determines whether any deterministic packet-only scheduler can satisfy all histories, and its minimax value gives the exact worst-case violation remaining after optimization over the entire packet-only policy class. Applying the same criterion to the full causal transcript separates interface-induced conflicts from ambiguity no deterministic causal scheduler can resolve. Near aliasing imposes a necessary scheduler sensitivity, while affine gain analysis shows that dynamic stability can coexist with persistent physical bias. An exact-truth Europa benchmark makes the physical consequence explicit: a bounded, nominal-looking observer tracks the wrong interface for 51.2 km and reaches 0.748 km displacement. Exact declared-information matching shows that identical scheduler inputs can require incompatible gains after optimization over the packet-only policy class, while causal refinement restores selection capacity without guaranteeing action realization. Operation IceBridge replays on real data show that packet-restricted actions can alter subsequent prediction after later gains and measurements coincide, while coarse tracking remains apparently normal. Nominal diagnostics and measurement agreement therefore do not certify decision or dynamical sufficiency. The fundamental limitation lies in whether the information interface preserves distinctions required for acceptable actions, not in the complexity of the policy operating on that interface.

## Summary (pipeline, original wording)

_No summary generated._
