# AutoStriking: Agile and Autonomous Robot Tennis with Onboard Perception

- Paper: [2612.50881](https://arxiv.org/abs/2612.50881v1)
- Authors: Pengfei Guo, He Kong
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A robot playing tennis must judge incoming shots while moving, even as its motion changes what it can observe and which strokes remain feasible on the next shot. We present AutoStriking, a legged manipulation system that learns to sustain rallies without a prescribed stroke for each shot. Two task rewards evaluate the swing and the outgoing ball. A generalized impact time lets us score alignment and normal closing speed for both hits and near misses. On contact, we compute a generalized return trajectory to score clearance and landing position even when the net stops the ball. We train a detection encoder jointly for trajectory prediction and whole-body control. At execution time we remove the prediction head. The policy generates whole-body actions directly from shared features of the detection history and the robot's own state. In closed-loop simulation with modeled onboard sensing, a virtual opponent selects baseline shots predicted to be reachable from the robot's position. In the main experiment, two independently trained policies returned 80.0% and 86.8% of incoming shots in bounds. With the same budget of 10,000 iterations, removing trajectory supervision reduced these rates to 19.3% and 33.1%. The full policies achieved 89 pairs of consecutive in-bounds returns with at least 2 m of net horizontal base displacement on each stroke.

## Summary (pipeline, original wording)

_No summary generated._
