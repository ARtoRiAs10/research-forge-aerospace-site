# Perfect adaptation, fluctuations and causal ordering: Regime 2b for nonlinear dynamical systems

- Paper: [2612.37209](https://arxiv.org/abs/2612.37209v1)
- Authors: Siddhesh Desai, Madhavi Parimi, Navdeep Singh
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.2908
- Topics: Aeroacoustics, Aerodynamics & CFD

## Abstract

Causal ordering turns the equilibrium equations of a dynamical model into two graphs: a causal ordering graph for the effects of interventions and a Markov ordering graph for the conditional independences of the equilibrium distribution. Blom and Mooij used these graphs to identify perfect adaptation and to explain why causal discovery on protein-signalling data can return edges that point the wrong way. Their analysis assumes that the system equilibrates and that all randomness comes from parameters that differ between units. We combine their graphs with Regime 2b, in which the equilibrium is normally attracting, and extend Regime 2b to nonlinear systems through normally attracting invariant manifolds and the small-noise limit. Three results follow. Stability becomes a checkable condition: their bathtub model has a unique equilibrium for every drain size, but it stops adapting at a Hopf point. Process noise adds bidirected edges, given by a Lyapunov equation, to the Markov ordering graph; we show which pairs can receive them, and in their protein model all four predicted conditional independences that we test fail once intrinsic fluctuations are about as large as the spread of equilibria across cells, which there means a coefficient of variation of about 3\%. Perfect adaptation fixes the mean of a variable but not its distribution, since the input still changes its variance, and this gives a signature of adaptation that needs no intervention. Conservation laws fit as attraction within the leaves of a foliation. We work through the bathtub, viral-infection, Ras--Raf--Mek--Erk and enzyme examples of Blom and Mooij, and the two adapting three-node reaction networks of Ma et al.\ that they discuss, with these tools, and we state the consequences for constraint-based causal discovery.

## Summary (pipeline, original wording)

- **Problem:** Causal ordering turns the equilibrium equations of a dynamical model into two graphs: a causal ordering graph for the effects of interventions and a Markov ordering graph for the conditional independences of the equilibrium distribution.
- **Method:** Process noise adds bidirected edges, given by a Lyapunov equation, to the Markov ordering graph; we show which pairs can receive them, and in their protein model all four predicted conditional independences that we test fail once intrinsic fluctuations are about as large as the spread of equilibria across cells, which there means a coefficient of variation of about 3\%.
- **Key result:** We combine their graphs with Regime 2b, in which the equilibrium is normally attracting, and extend Regime 2b to nonlinear systems through normally attracting invariant manifolds and the small-noise limit.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Their analysis assumes that the system equilibrates and that all randomness comes from parameters that differ between units.
- **Limitations:** Process noise adds bidirected edges, given by a Lyapunov equation, to the Markov ordering graph; we show which pairs can receive them, and in their protein model all four predicted conditional independences that we test fail once intrinsic fluctuations are about as large as the spread of equilibria across cells, which there means a coefficient of variation of about 3\%.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37209v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We combine their graphs with Regime 2b, in which the equilibrium is normally attracting, and extend Regime 2b to nonlinear systems through normally attracting invariant manifolds and the small-noise limit.; Process noise adds bidirected edges, given by a Lyapunov equation, to the Markov ordering graph; we show which pairs can receive them, and in their protein model all four predicted conditional independences that we test ; We work through the bathtub, viral-infection, Ras--Raf--Mek--Erk and enzyme examples of Blom and Mooij, and the two adapting three-node reaction networks of Ma et al.\ that they discuss, with these tools, and we state th
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
