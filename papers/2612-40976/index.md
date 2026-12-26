# $η_0$: On the Emergence of Robot Use Capabilities in Agentic Models

- Paper: [2612.40976](https://arxiv.org/abs/2612.40976v1)
- Authors: Yifei Zhang, Zezheng Huai, Jinhao Wu, Yitong Chen, Yubang Wang, Yang Wang, Changyi Li, Yuhao Xu, Haocheng Xu, Jiahao Lu, Shicheng Fang, Sixian Li, Haozhe Zhang, Xuyang Ge, Lei Xiao, Pengfang Qian, Qiming Fan, Yikang Zhou, Jingjing Gong, Yang Gao, Jing Huo, Jie Tang, Hechang Chen, Yuxin Wang, Kai Lv, Xipeng Qiu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3746
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

We introduce $η_0$ (ETA0), a 27B agentic model for robot use. In the ETA System, $η_0$ controls simulated and physical robots through a shared interface called OpenETA. Given a goal, the model decides what to measure and how to move the robot, then uses the result of each motion to revise its plan. To study which capabilities emerge from simulated experience alone, we fine-tune the base model directly on 2,083 successful trajectories from 38 LIBERO tasks. This raises success on 24 RoboCasa kitchen tasks from 25.0% to 50.4%. On a physical Franka arm, the simulation-only variant finds a block moved mid-reach and places it in the tray in all five trials. After two passes over the recorded trajectories, this variant reaches 85.5% on LIBERO, close to the full model's 88.5%. Trained on both real and simulated data, $η_0$ completes 29 of 30 Franka trials and coordinates two arms on a Piper platform unseen during training. On LIBERO-Pro, $η_0$ succeeds in 81.0% of trials where the task changes, compared with published rates of 0.0-0.8% for three vision-language-action (VLA) models. We also observe one-shot skill transfer. After seeing the arm write the digit 2 once, $η_0$ writes ETA on a whiteboard without further training.

## Summary (pipeline, original wording)

- **Problem:** We introduce $η_0$ (ETA0), a 27B agentic model for robot use.
- **Method:** We introduce $η_0$ (ETA0), a 27B agentic model for robot use.
- **Key result:** We introduce $η_0$ (ETA0), a 27B agentic model for robot use.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $η_0$; $η_0$; $η_0$
- **Source:** https://arxiv.org/abs/2612.40976v1
- **Key numbers:**
  - 27 reported value (B) — We introduce $η_0$ (ETA0), a 27B agentic model for robot use. (source: https://arxiv.org/abs/2612.40976v1)
  - 083 reported value — To study which capabilities emerge from simulated experience alone, we fine-tune the base model directly on 2,083 successful trajectories from 38 LIBERO tasks. (source: https://arxiv.org/abs/2612.40976v1)
  - 38 reported value — To study which capabilities emerge from simulated experience alone, we fine-tune the base model directly on 2,083 successful trajectories from 38 LIBERO tasks. (source: https://arxiv.org/abs/2612.40976v1)
  - 24 reported value — This raises success on 24 RoboCasa kitchen tasks from 25.0% to 50.4%. (source: https://arxiv.org/abs/2612.40976v1)
  - 25.0 reported value (%) — This raises success on 24 RoboCasa kitchen tasks from 25.0% to 50.4%. (source: https://arxiv.org/abs/2612.40976v1)
  - 50.4 reported value (%) — This raises success on 24 RoboCasa kitchen tasks from 25.0% to 50.4%. (source: https://arxiv.org/abs/2612.40976v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce $η_0$ (ETA0), a 27B agentic model for robot use.; Given a goal, the model decides what to measure and how to move the robot, then uses the result of each motion to revise its plan.; To study which capabilities emerge from simulated experience alone, we fine-tune the base model directly on 2,083 successful trajectories from 38 LIBERO tasks.; We also observe one-shot skill transfer.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
