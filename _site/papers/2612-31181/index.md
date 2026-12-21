# Scheduling Independent Tasks on a Platform only Supplied by Solar Panels and a Battery

- Paper: [2612.31181](https://arxiv.org/abs/2612.31181v1)
- Authors: Vincent Fagnon, Imed Kacem, Giorgio Lucarelli, Jean-Marc Nicod, Veronika Rehn-Sonigo
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.2753
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD, Hypersonics

## Abstract

Powering computing platforms with renewable energy only is a way to reduce their carbon footprint. However, renewable energy is intermittent by nature: solar panels, for instance, produce energy only during the day, when machines can run. This paper addresses the non-preemptive scheduling of independent tasks on identical machines supplied only by solar panels and by a battery, with the objective of minimizing the number of day/night phases needed to complete all the tasks. Without battery, a task has to be completed before the end of the day, and the problem is Bin Packing. Since the tasks cannot be interrupted, part of the energy produced at the end of each day is usually wasted; a battery stores this energy and thus relaxes the problem. The battery is viewed as a resource augmentation: the algorithms may use it, but they are compared to the optimum without battery. A mixed integer linear program is given for a general battery, and a complexity map is drawn according to the capacity of the battery, its efficiency and the number of machines. With a lossy battery, the battery does not help in the worst case, whatever its capacity: no polynomial algorithm has an absolute approximation ratio below 3/2 on one machine, or below 2 on a fixed number of at least two machines, unless P=NP, and these bounds are reached by an algorithm that ignores the battery. With a lossless battery, we propose an optimal greedy algorithm using a \emph{large} battery capacity, and, for any capacity that is a constant fraction of the day, polynomial algorithms whose ratio against the optimum without battery is arbitrarily close to 1.

## Summary (pipeline, original wording)

- **Problem:** However, renewable energy is intermittent by nature: solar panels, for instance, produce energy only during the day, when machines can run.
- **Method:** This paper addresses the non-preemptive scheduling of independent tasks on identical machines supplied only by solar panels and by a battery, with the objective of minimizing the number of day/night phases needed to complete all the tasks.
- **Key result:** Powering computing platforms with renewable energy only is a way to reduce their carbon footprint.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, renewable energy is intermittent by nature: solar panels, for instance, produce energy only during the day, when machines can run.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31181v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: However, renewable energy is intermittent by nature: solar panels, for instance, produce energy only during the day, when machines can run.; This paper addresses the non-preemptive scheduling of independent tasks on identical machines supplied only by solar panels and by a battery, with the objective of minimizing the number of day/night phases needed to comp; With a lossy battery, the battery does not help in the worst case, whatever its capacity: no polynomial algorithm has an absolute approximation ratio below 3/2 on one machine, or below 2 on a fixed number of at least two; With a lossless battery, we propose an optimal greedy algorithm using a \emph{large} battery capacity, and, for any capacity that is a constant fraction of the day, polynomial algorithms whose ratio against the optimum w
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
