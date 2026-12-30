# Goal-Oriented Status Updating for Real-Time Tracking of a Controlled Markov Source

- Paper: [2612.47017](https://arxiv.org/abs/2612.47017v1)
- Authors: Saeid Sadeghi Vilni, Risto Wichman
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We consider a pull-based real-time tracking and control system in which a remote sink monitors a finite-state Markov source and controls its operating mode. The selected operating mode affects the source transition dynamics, while both the command and status-update links are unreliable. We study the problem of minimizing the long-term average tracking distortion and operating-mode mismatch subject to an average status-update transmission constraint. Since the sink has partial knowledge of both the source state and the operating mode applied at the source, we formulate the problem as a constrained partially observable Markov decision process and cast it as a constrained joint-belief MDP. We develop a model-aware policy based on a finite belief-state approximation, Lagrangian relaxation, and relative value iteration. We further develop a drift-plus-penalty policy and a learning-based Double deep Q-network policy that operate directly on the continuous joint-belief state. Numerical results demonstrate the effectiveness of the proposed policies and show the benefit of jointly adapting status-update requests and operating-mode commands to the available belief information.

## Summary (pipeline, original wording)

_No summary generated._
