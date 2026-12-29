# ABot-Sim 0: From Sim-Ready 3D Assets to Real-World Robotic Manipulation

- Paper: [2612.45318](https://arxiv.org/abs/2612.45318v1)
- Authors: Yumin Liu, Zeyu Shen, Zhiming Sun, Luyang Tang, Zijian Wang, Xu Yan, Xinran Zhang, Zheng Zhang, Jiawei Zhang, Zhongxu Sun, Yongchang Zhang, Wenjie Chang, Zhan Li, Yunwei Zhang, Yu Liu, Jiaqi Chen, Yilun Chen, Haozhe Shi, Kai Tao, Zheng Wu, Kangning Liu, Zengye Ge, Junnan Lai, Yue Zheng, Jianwei He, Yue Chen, Zeqian Ye, Lili Yang, Xiaolong Xu, Mingchao Sun, Hongyu Pan, Mu Xu, Jian Zhang, Baoquan Chen, Ning Guo
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #56 · Score: 0.2961
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Learning manipulation policies that generalize across objects and environments requires diverse interaction data at scale. Real-world data collection is costly due to the substantial robot time, skilled labor, and repeated scene setup involved. Simulation offers a scalable alternative through the reuse and reconfiguration of virtual environments, but effective policy transfer depends on how well these environments capture task-relevant visual and physical characteristics. We introduce Abot Sim 0, a unified simulation platform for robotic manipulation that integrates interactive environment construction, scalable demonstration generation, and policy evaluation. We construct objects and indoor environments using a component-based approach that preserves fine-grained geometric and visual details while supporting part-level interaction and flexible scene reconfiguration. As part of this work, we release a curated collection of 3,520 3D object models and 34 editable indoor environments. We complement VR-based teleoperation with an automated pipeline that uses task programs written and validated by an agent to generate diverse manipulation trajectories at scale. Our experiments span three primary manipulation tasks and two robot platforms. Using only simulated demonstrations for task-specific fine-tuning, we achieve real-world success rates exceeding 90% on both Shelf Stocking and Shelf Picking. With the number of real-world demonstrations held fixed, adding simulated demonstrations improves success rates across all three tasks.

## Summary (pipeline, original wording)

- **Problem:** Learning manipulation policies that generalize across objects and environments requires diverse interaction data at scale.
- **Method:** We introduce Abot Sim 0, a unified simulation platform for robotic manipulation that integrates interactive environment construction, scalable demonstration generation, and policy evaluation.
- **Key result:** We introduce Abot Sim 0, a unified simulation platform for robotic manipulation that integrates interactive environment construction, scalable demonstration generation, and policy evaluation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45318v1
- **Key numbers:**
  - 520 reported value — As part of this work, we release a curated collection of 3,520 3D object models and 34 editable indoor environments. (source: https://arxiv.org/abs/2612.45318v1)
  - 34 reported value — As part of this work, we release a curated collection of 3,520 3D object models and 34 editable indoor environments. (source: https://arxiv.org/abs/2612.45318v1)
  - 90 reported value (%) — Using only simulated demonstrations for task-specific fine-tuning, we achieve real-world success rates exceeding 90% on both Shelf Stocking and Shelf Picking. (source: https://arxiv.org/abs/2612.45318v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce Abot Sim 0, a unified simulation platform for robotic manipulation that integrates interactive environment construction, scalable demonstration generation, and policy evaluation.; We construct objects and indoor environments using a component-based approach that preserves fine-grained geometric and visual details while supporting part-level interaction and flexible scene reconfiguration.; As part of this work, we release a curated collection of 3,520 3D object models and 34 editable indoor environments.; We complement VR-based teleoperation with an automated pipeline that uses task programs written and validated by an agent to generate diverse manipulation trajectories at scale.; Using only simulated demonstrations for task-specific fine-tuning, we achieve real-world success rates exceeding 90% on both Shelf Stocking and Shelf Picking.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
