# Human-Inspired Perception Memory for Service Robots: Learning Places and Exit Views from a Single Guided Tour

- Paper: [2612.37427](https://arxiv.org/abs/2612.37427v1)
- Authors: Praveen Kumar, K. R. Guruprasad, Tushar Sandhan
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.2935
- Topics: UAV & Autonomy, Guidance, Navigation & Control

## Abstract

A service robot should work like a new assistant: shown the workplace once, it remembers what is where and which door leads where, and afterwards needs only a short request such as "bring a glass of water". We present a perception memory that a robot learns in one guided tour. Each node is a 360-degree image set at a decision point with its name and a text file of visible objects and passages written by a vision-language model (VLM); each directed edge stores an exit view, the frame to face to leave toward the neighbour. Requests are grounded by text lookup and planned with Dijkstra's algorithm. Edges come from the tour order, exit views from a focus-of-expansion test and from depth, and the remaining cases from a VLM under a blind voting protocol. We validate the memory in three test scenarios. On 12 places of a building recorded with a smartphone, edge precision is 100%, recall 70.6%, and 94.4% of the decided exits are correct. On 27 places of a simulated house scanned by an RGB-D robot, precision is 100% with 94.4% of the exits within one frame, and 13 of 17 instructed goals were reached in closed loop. On 15 places recorded by a real Clearpath Husky A200 with an Intel RealSense D435i, view directions, focal length and the relations between places are recovered from images and depth without odometry. In three real environments of up to 200 x 140 m, 100 of 128 instructed tasks reached the goal (78.1%, SPL 0.68). The source code and dataset will be publicly available.

## Summary (pipeline, original wording)

- **Problem:** A service robot should work like a new assistant: shown the workplace once, it remembers what is where and which door leads where, and afterwards needs only a short request such as "bring a glass of water".
- **Method:** We present a perception memory that a robot learns in one guided tour.
- **Key result:** Each node is a 360-degree image set at a decision point with its name and a text file of visible objects and passages written by a vision-language model (VLM); each directed edge stores an exit view, the frame to face to leave toward the neighbour.
- **Claimed novelty:** A service robot should work like a new assistant: shown the workplace once, it remembers what is where and which door leads where, and afterwards needs only a short request such as "bring a glass of water".
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Edges come from the tour order, exit views from a focus-of-expansion test and from depth, and the remaining cases from a VLM under a blind voting protocol.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37427v1
- **Key numbers:**
  - 360 reported value — Each node is a 360-degree image set at a decision point with its name and a text file of visible objects and passages written by a vision-language model (VLM); each directed edge stores an exit view,  (source: https://arxiv.org/abs/2612.37427v1)
  - 12 reported value — On 12 places of a building recorded with a smartphone, edge precision is 100%, recall 70.6%, and 94.4% of the decided exits are correct. (source: https://arxiv.org/abs/2612.37427v1)
  - 100 reported value (%) — On 12 places of a building recorded with a smartphone, edge precision is 100%, recall 70.6%, and 94.4% of the decided exits are correct. (source: https://arxiv.org/abs/2612.37427v1)
  - 70.6 reported value (%) — On 12 places of a building recorded with a smartphone, edge precision is 100%, recall 70.6%, and 94.4% of the decided exits are correct. (source: https://arxiv.org/abs/2612.37427v1)
  - 94.4 reported value (%) — On 12 places of a building recorded with a smartphone, edge precision is 100%, recall 70.6%, and 94.4% of the decided exits are correct. (source: https://arxiv.org/abs/2612.37427v1)
  - 27 reported value — On 27 places of a simulated house scanned by an RGB-D robot, precision is 100% with 94.4% of the exits within one frame, and 13 of 17 instructed goals were reached in closed loop. (source: https://arxiv.org/abs/2612.37427v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a perception memory that a robot learns in one guided tour.; Each node is a 360-degree image set at a decision point with its name and a text file of visible objects and passages written by a vision-language model (VLM); each directed edge stores an exit view, the frame to face to; Requests are grounded by text lookup and planned with Dijkstra's algorithm.; We validate the memory in three test scenarios.; On 27 places of a simulated house scanned by an RGB-D robot, precision is 100% with 94.4% of the exits within one frame, and 13 of 17 instructed goals were reached in closed loop.; On 15 places recorded by a real Clearpath Husky A200 with an Intel RealSense D435i, view directions, focal length and the relations between places are recovered from images and depth without odometry.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
