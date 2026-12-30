# OmniTree: Overcoming Cross-Motion Optimization Conflicts in Humanoid Motion Tracking via Conflict-Driven Expert Tree

- Paper: [2612.46645](https://arxiv.org/abs/2612.46645v1)
- Authors: Ziming Wang, Wei Sui, Chuanchen Luo, Yuxi Liu, Lijun Han, Shixiang Tang, Yonghao He, Muyi Sun, Siye Wang, Huiyuan Fu, Man Zhang, Junran Peng
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

General-purpose humanoid robots require motion-tracking policies capable of executing a broad repertoire of whole-body behaviors. However, jointly training a single policy on heterogeneous motions often leads to compromise solutions, where compatible motions are learned effectively while motions with conflicting optimization demands remain underfit. We identify this failure mode as cross-motion optimization conflict and propose OmniTree, a teacher-student framework that resolves such conflicts through a conflict-driven expert tree. In the teacher phase, OmniTree employs a conflict probe to estimate cross-motion optimization conflicts and recursively grows an expert tree that partitions conflicting motions into optimization-compatible branches. In the student phase, a root-to-leaf curriculum progressively transfers expert knowledge into a single deployable policy. We validate OmniTree on the Unitree G1 humanoid through simulation on more than 20,000 general and challenging motion clips. Experimental results show that our tree-structured teacher achieves near-complete coverage of the training motion repertoire, while our unified student substantially surpasses strong baselines in success rate and tracking fidelity for both seen and unseen challenging motions. We further demonstrate real-world deployment of the unified policy, showcasing its ability to track diverse challenging whole-body motions beyond simulation.

## Summary (pipeline, original wording)

_No summary generated._
