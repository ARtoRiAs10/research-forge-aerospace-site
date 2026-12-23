# Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?

- Paper: [2612.37522](https://arxiv.org/abs/2612.37522v1)
- Authors: Douyu Wu, Yinghua Hong, Gengxiong Zhuang, Zhixu Yue, Zhiyuan Zhu, Hong-Wei Ding, Ji Wu, Xirui Li, Shu Han, Fengyuan Yang, Jinli Liao, Luying Huang, Qingqiu Huang, Tong Wu, Gui-Song Xia, Xiaoqing Ye
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.2901
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

We focus on whole-body coordination, a central problem in mobile manipulation. Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move. For example, a good position for reaching a door handle may leave little room to pull it open, so the robot must start off to one side or move back as it pulls. Prior surveys largely study mobile manipulation by embodiment, planning method, or learning paradigm in isolation rather than comparing how systems coordinate. That comparison is pressing as module boundaries blur: robot-use agents issue motion commands via tools or code, learned policies assist task planning, and whole-body controllers handle more coordinated motion. Reviewing wheeled, legged, and hybrid robots, we ask how coordination responsibilities should be distributed across a system, distinguishing the functions of Planning, Acting, and Controlling (PAC) from the modules performing them. This division shapes what a policy must learn: depending on what the controller handles, it may jointly predict base and arm motions or simply output hand targets. We also examine how robots learn coordination across embodiments from real and simulated sources, from human videos to robot data, and compare how observation representations and action spaces capture body-hand and mobility-manipulation coupling. Assessing these choices requires more than task success, which rarely reveals whether a robot relied on a good starting stance, active body adjustment, or low-level control, or whether it can recover from disturbances. Comparing benchmarks with real-world applications, we analyze when whole-body coordination is needed, its practical gains, and the open challenges limiting its reliability. We hope this survey encourages researchers across robotics to recognize shared coordination problems and explore new solutions.

## Summary (pipeline, original wording)

- **Problem:** We focus on whole-body coordination, a central problem in mobile manipulation.
- **Method:** Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move.
- **Key result:** We hope this survey encourages researchers across robotics to recognize shared coordination problems and explore new solutions.
- **Claimed novelty:** We hope this survey encourages researchers across robotics to recognize shared coordination problems and explore new solutions.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37522v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, benchmark, application
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We focus on whole-body coordination, a central problem in mobile manipulation.; Prior surveys largely study mobile manipulation by embodiment, planning method, or learning paradigm in isolation rather than comparing how systems coordinate.; Reviewing wheeled, legged, and hybrid robots, we ask how coordination responsibilities should be distributed across a system, distinguishing the functions of Planning, Acting, and Controlling (PAC) from the modules perfo; We also examine how robots learn coordination across embodiments from real and simulated sources, from human videos to robot data, and compare how observation representations and action spaces capture body-hand and mobil; Comparing benchmarks with real-world applications, we analyze when whole-body coordination is needed, its practical gains, and the open challenges limiting its reliability.; We hope this survey encourages researchers across robotics to recognize shared coordination problems and explore new solutions.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
