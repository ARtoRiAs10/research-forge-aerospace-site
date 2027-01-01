# ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents

- Paper: [2612.45193](https://arxiv.org/abs/2612.45193v1)
- Authors: Yuanbo Yang, Yulun Wu, Shaoxiong Duan, Quanquan Peng, Junda Chen, Yi Sun, Siyi Chen, Zhaoning Wang, Yu-Yang Qian, Jun Gao, Hao Zhang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.3875
- Topics: Guidance, Navigation & Control, UAV & Autonomy

## Abstract

Robot-use agents let general language models control robots through code and tool calls, without robot-specific training. Their success depends on both the model and the harness around it, yet it remains unclear what open-weight models need from a harness. We present ORA, an open and modular robot-use harness, and study what the harness should provide and at what level of abstraction the model should act. We find that open models need calibrated 3D measurements, but can process them with their own code when perception tools are missing. They act best through short programs over tools, whereas a frontier model performs similarly with every interface. Their success is closely related to agentic coding rather than to visual question answering, as manipulation relies on writing, running, and repairing programs. With ORA, an open-weight model solves 40% of the cases on RoboDojo within its decision budget, 80% on RoboTwin 2.0, and 88% on LIBERO-Pro, and uses substantially fewer tokens than with an existing harness. Without additional training, it also controls a physical two-arm robot, where it again writes its own perception code and recovers from failed grasps. Our results suggest that an open model with reliable 3D sensing and the freedom to program can already act as a robot-use agent, and that advances in agentic coding should carry over to robots. Code: https://github.com/fast-rua/ORA

## Summary (pipeline, original wording)

- **Problem:** Robot-use agents let general language models control robots through code and tool calls, without robot-specific training.
- **Method:** We present ORA, an open and modular robot-use harness, and study what the harness should provide and at what level of abstraction the model should act.
- **Key result:** We find that open models need calibrated 3D measurements, but can process them with their own code when perception tools are missing.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Their success depends on both the model and the harness around it, yet it remains unclear what open-weight models need from a harness.; Without additional training, it also controls a physical two-arm robot, where it again writes its own perception code and recovers from failed grasps.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45193v1
- **Key numbers:**
  - 40 reported value (%) — With ORA, an open-weight model solves 40% of the cases on RoboDojo within its decision budget, 80% on RoboTwin 2.0, and 88% on LIBERO-Pro, and uses substantially fewer tokens than with an existing har (source: https://arxiv.org/abs/2612.45193v1)
  - 80 reported value (%) — With ORA, an open-weight model solves 40% of the cases on RoboDojo within its decision budget, 80% on RoboTwin 2.0, and 88% on LIBERO-Pro, and uses substantially fewer tokens than with an existing har (source: https://arxiv.org/abs/2612.45193v1)
  - 2.0 reported value — With ORA, an open-weight model solves 40% of the cases on RoboDojo within its decision budget, 80% on RoboTwin 2.0, and 88% on LIBERO-Pro, and uses substantially fewer tokens than with an existing har (source: https://arxiv.org/abs/2612.45193v1)
  - 88 reported value (%) — With ORA, an open-weight model solves 40% of the cases on RoboDojo within its decision budget, 80% on RoboTwin 2.0, and 88% on LIBERO-Pro, and uses substantially fewer tokens than with an existing har (source: https://arxiv.org/abs/2612.45193v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present ORA, an open and modular robot-use harness, and study what the harness should provide and at what level of abstraction the model should act.; We find that open models need calibrated 3D measurements, but can process them with their own code when perception tools are missing.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
