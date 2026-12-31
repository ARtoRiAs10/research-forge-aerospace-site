# Untangling graph packings with minimum recourse

- Paper: [2612.48641](https://arxiv.org/abs/2612.48641v1)
- Authors: Manting Guo, Peiru Kuang, Yan Wang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In dynamic assignment problems, modifying an existing solution can be costly. Even a single conflict may require extensive reassignment. We study the minimum-recourse graph packing problem. We seek to make two graphs on the same vertex set edge-disjoint by moving as few vertices as possible while keeping a prescribed subset of vertices fixed. We show that the decision version is NP-complete even for instances that admit a packing. We establish a sharp degree condition under which the minimum recourse is at most twice the minimum number of free vertices needed to cover all common edges. A single conflict can force arbitrarily many vertices to move. We develop an exact algorithm and a local search heuristic. The exact algorithm exploits fixed vertex restrictions to decompose the problem into independent subproblems under a common recourse budget. The heuristic searches for short cyclic exchanges that eliminate conflicts without introducing new ones and verifies each repair by updating only the affected adjacency lists. Extensive experiments on large graphs from three public collections are complemented by targeted tests on synthetic instances. Decomposition roughly halves the median running time on instances built from independent copies. Cycle search is particularly effective at high packing loads. On SuiteSparse, the heuristic achieves a median speedup of $2.26\times$ over a baseline combining safe transpositions, cycle search and tabu search, increasing to $3.66\times$ at high packing loads. At least $95.5\%$ of the first repairs found by the heuristic are provably optimal. For interacting conflicts, our selection rule favors exchanges that reuse previously moved vertices and eliminate more conflicts. Compared with a fixed vertex order, it more than doubles the number of instances solved to optimality and reduces the average optimality gap by approximately $65\%$.

## Summary (pipeline, original wording)

_No summary generated._
