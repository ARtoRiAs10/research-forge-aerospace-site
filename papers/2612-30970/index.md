# Onboard 3D Spatial Reasoning for Safe and Interactive Language-Guided UAV Planning

- Paper: [2612.30970](https://arxiv.org/abs/2612.30970v1)
- Authors: Rongqian Chen, Beomyeol Yu, Jingshuo Li, Ruijie Li, Zeyu Fang, Yiwen Liang, Chuchu Chen, Weidong Cao, Taeyoung Lee, Mahdi Imani, Tian Lan
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.2836
- Topics: UAV & Autonomy, ML for Flight Dynamics

## Abstract

We present SARA-3D, a single language model that lets an indoor drone follow natural-language requests: it understands the room in 3D, plans its own flight, and asks when a request is ambiguous. Its 3D encoder captures the room's occupied and free space, and every object's shape, appearance, extent, and the places from which it can be approached, landed on, or viewed. Given an instruction, it reasons before it acts, writing the target object and the waypoints of each flight leg as a short chain that the drone then flies. When a request is ambiguous, several candidate plans receive similar probability from the planner; a small calibration head reads these probabilities, and SARA-3D asks the user to choose among the plans, one question per open decision, until the plan is unique, and then flies it. The model is trained in four stages: spatial question answering, imitating expert plans, waypoint-level reinforcement learning with geometric rewards, and fitting the calibration head on the frozen planner. The planning model runs on a Jetson Orin Nano Super that is deployable on the drone. On held-out scenes, it completes 87.2% of flight tasks, and clarification helps it follow the user's intended plan. In 41 real flights across three scanned scenes, it completes 73.2% of tasks.

## Summary (pipeline, original wording)

- **Problem:** We present SARA-3D, a single language model that lets an indoor drone follow natural-language requests: it understands the room in 3D, plans its own flight, and asks when a request is ambiguous.
- **Method:** We present SARA-3D, a single language model that lets an indoor drone follow natural-language requests: it understands the room in 3D, plans its own flight, and asks when a request is ambiguous.
- **Key result:** We present SARA-3D, a single language model that lets an indoor drone follow natural-language requests: it understands the room in 3D, plans its own flight, and asks when a request is ambiguous.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30970v1
- **Key numbers:**
  - 87.2 reported value (%) — On held-out scenes, it completes 87.2% of flight tasks, and clarification helps it follow the user's intended plan. (source: https://arxiv.org/abs/2612.30970v1)
  - 41 reported value — In 41 real flights across three scanned scenes, it completes 73.2% of tasks. (source: https://arxiv.org/abs/2612.30970v1)
  - 73.2 reported value (%) — In 41 real flights across three scanned scenes, it completes 73.2% of tasks. (source: https://arxiv.org/abs/2612.30970v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present SARA-3D, a single language model that lets an indoor drone follow natural-language requests: it understands the room in 3D, plans its own flight, and asks when a request is ambiguous.; Given an instruction, it reasons before it acts, writing the target object and the waypoints of each flight leg as a short chain that the drone then flies.; When a request is ambiguous, several candidate plans receive similar probability from the planner; a small calibration head reads these probabilities, and SARA-3D asks the user to choose among the plans, one question per
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
