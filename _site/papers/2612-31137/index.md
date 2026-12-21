# Scaling N-1 Topology Control by Area Decomposition with a Bounded Interaction

- Paper: [2612.31137](https://arxiv.org/abs/2612.31137v1)
- Authors: Benoît Jeanson
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.2786
- Topics: Aerodynamics & CFD, Guidance, Navigation & Control, Structures & Composites

## Abstract

Line openings and bus splits are the cheapest remedy for N-1 overloads, but their combinations grow too fast for exact methods, and heuristics that scale give no guarantee on what they discard. We show that this combinatorics has an exploitable structure. Every opening, split or outage is a rank-one change of the network; partitioning the grid into \emph{areas}, we prove that the effects of actions taken in different areas superpose, up to an interaction term with a computable certificate: whenever the spectral radius of a small cross-area coupling matrix is below one, a componentwise bound on the interaction follows. On IEEE~118 and PEGASE~1354 the certificate held in every random combination, up to 32 areas acting at once, and for all but three of 4\,212 outages of three states returned by the search, the exceptions being near-islandings; the bound was never violated. The theorem then drives a decomposed search. Each area explores its own actions on a small view, exact in DC and frozen-Jacobian in AC; a coordinator combines the variants of several areas at once by adding their effects; and the bound, applied to each (candidate, contingency) pair, tells which pairs need no solve. On PEGASE~1354 in AC with bus splits, this settles 89\% of the pairs by addition and reaches the same overload as the search without it 2.6 to 4.7 times faster; on IEEE~118 it makes 31 of 34 decompositions secure instead of 24, with half the work. In DC, the method reaches the best known N-1 topology of IEEE~118 1\,100 times faster than our previous Benders search, and its AC N-1 scores match OpenLoadFlow to $2\times10^{-4}$, 2.5 to 6 times faster than a Newton solver with reactive limits on grids up to 2\,848 buses.

## Summary (pipeline, original wording)

- **Problem:** Line openings and bus splits are the cheapest remedy for N-1 overloads, but their combinations grow too fast for exact methods, and heuristics that scale give no guarantee on what they discard.
- **Method:** We show that this combinatorics has an exploitable structure.
- **Key result:** Line openings and bus splits are the cheapest remedy for N-1 overloads, but their combinations grow too fast for exact methods, and heuristics that scale give no guarantee on what they discard.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $2\times10^{-4}$
- **Source:** https://arxiv.org/abs/2612.31137v1
- **Key numbers:**
  - 118 reported value — On IEEE~118 and PEGASE~1354 the certificate held in every random combination, up to 32 areas acting at once, and for all but three of 4\,212 outages of three states returned by the search, the excepti (source: https://arxiv.org/abs/2612.31137v1)
  - 1354 reported value — On IEEE~118 and PEGASE~1354 the certificate held in every random combination, up to 32 areas acting at once, and for all but three of 4\,212 outages of three states returned by the search, the excepti (source: https://arxiv.org/abs/2612.31137v1)
  - 32 reported value — On IEEE~118 and PEGASE~1354 the certificate held in every random combination, up to 32 areas acting at once, and for all but three of 4\,212 outages of three states returned by the search, the excepti (source: https://arxiv.org/abs/2612.31137v1)
  - 212 reported value — On IEEE~118 and PEGASE~1354 the certificate held in every random combination, up to 32 areas acting at once, and for all but three of 4\,212 outages of three states returned by the search, the excepti (source: https://arxiv.org/abs/2612.31137v1)
  - 1354 reported value — On PEGASE~1354 in AC with bus splits, this settles 89\% of the pairs by addition and reaches the same overload as the search without it 2.6 to 4.7 times faster; on IEEE~118 it makes 31 of 34 decomposi (source: https://arxiv.org/abs/2612.31137v1)
  - 89 reported value — On PEGASE~1354 in AC with bus splits, this settles 89\% of the pairs by addition and reaches the same overload as the search without it 2.6 to 4.7 times faster; on IEEE~118 it makes 31 of 34 decomposi (source: https://arxiv.org/abs/2612.31137v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that this combinatorics has an exploitable structure.; Every opening, split or outage is a rank-one change of the network; partitioning the grid into \emph{areas}, we prove that the effects of actions taken in different areas superpose, up to an interaction term with a compu; On IEEE~118 and PEGASE~1354 the certificate held in every random combination, up to 32 areas acting at once, and for all but three of 4\,212 outages of three states returned by the search, the exceptions being near-islan; The theorem then drives a decomposed search.; Each area explores its own actions on a small view, exact in DC and frozen-Jacobian in AC; a coordinator combines the variants of several areas at once by adding their effects; and the bound, applied to each (candidate, ; On PEGASE~1354 in AC with bus splits, this settles 89\% of the pairs by addition and reaches the same overload as the search without it 2.6 to 4.7 times faster; on IEEE~118 it makes 31 of 34 decompositions secure instead
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
