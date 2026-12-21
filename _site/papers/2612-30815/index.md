# A memory-efficient general variable neighborhood search for the fair max--min diversity problem

- Paper: [2612.30815](https://arxiv.org/abs/2612.30815v1)
- Authors: Luka Maslenjak, Dragan Urošević
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.2821
- Topics: Aerodynamics & CFD

## Abstract

The fair max-min diversity problem asks for k elements of a set such that the smallest distance between two chosen elements is as large as possible, while the number of elements taken from each group of a given partition stays within prescribed bounds. The best metaheuristics published so far store three nxn matrices, which limits them to about 10000 elements on ordinary hardware. We propose a general variable neighborhood search (GVNS) whose memory grows linearly with n. Its local search explores two swap neighborhoods, one within a group and one between groups, removes only the elements that determine the objective value, and evaluates moves incrementally with early rejection. Solutions are compared by the sorted vector of nearest-neighbor distances, which lets the search move across the plateaus of the max-min objective, and a stalled run restarts from a perturbed copy of its best solution. On 80 synthetic benchmark instances GVNS finds better best values than the probabilistic tabu search PTS1 on 24 instances and a worse one on a single instance. Compared with the results that the authors of the state-of-the-art Advanced-PTS published in their repository, GVNS finds a better best value on 19 of the 95 benchmark instances and a worse one on nine, a statistically significant difference. The advantage of GVNS grows with the size of the instances: Advanced-PTS is more stable from run to run on instances with up to 1000 elements, the two methods are statistically indistinguishable with 10,000 elements, and on the real-world Adult instances with 48,842 elements GVNS is significantly better in best, average and worst values, reaches its best solutions faster, and improves the best known values of ten of the 15 instances. With n=10,000 GVNS needs 5MB of memory instead of 1.5GB.

## Summary (pipeline, original wording)

- **Problem:** The fair max-min diversity problem asks for k elements of a set such that the smallest distance between two chosen elements is as large as possible, while the number of elements taken from each group of a given partition stays within prescribed bounds.
- **Method:** We propose a general variable neighborhood search (GVNS) whose memory grows linearly with n.
- **Key result:** The best metaheuristics published so far store three nxn matrices, which limits them to about 10000 elements on ordinary hardware.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30815v1
- **Key numbers:**
  - 10000 reported value — The best metaheuristics published so far store three nxn matrices, which limits them to about 10000 elements on ordinary hardware. (source: https://arxiv.org/abs/2612.30815v1)
  - 80 reported value — On 80 synthetic benchmark instances GVNS finds better best values than the probabilistic tabu search PTS1 on 24 instances and a worse one on a single instance. (source: https://arxiv.org/abs/2612.30815v1)
  - 24 reported value — On 80 synthetic benchmark instances GVNS finds better best values than the probabilistic tabu search PTS1 on 24 instances and a worse one on a single instance. (source: https://arxiv.org/abs/2612.30815v1)
  - 19 reported value — Compared with the results that the authors of the state-of-the-art Advanced-PTS published in their repository, GVNS finds a better best value on 19 of the 95 benchmark instances and a worse one on nin (source: https://arxiv.org/abs/2612.30815v1)
  - 95 reported value — Compared with the results that the authors of the state-of-the-art Advanced-PTS published in their repository, GVNS finds a better best value on 19 of the 95 benchmark instances and a worse one on nin (source: https://arxiv.org/abs/2612.30815v1)
  - 1000 reported value — The advantage of GVNS grows with the size of the instances: Advanced-PTS is more stable from run to run on instances with up to 1000 elements, the two methods are statistically indistinguishable with  (source: https://arxiv.org/abs/2612.30815v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, benchmark, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose a general variable neighborhood search (GVNS) whose memory grows linearly with n.; Solutions are compared by the sorted vector of nearest-neighbor distances, which lets the search move across the plateaus of the max-min objective, and a stalled run restarts from a perturbed copy of its best solution.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
