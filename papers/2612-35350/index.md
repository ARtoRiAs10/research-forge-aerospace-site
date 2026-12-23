# Project MoMaInf: Towards Scaling and Standardizing Sandbox Infrastructure for Embodied Agents

- Paper: [2612.35350](https://arxiv.org/abs/2612.35350v1)
- Authors: Congsheng Xu, Mingzhe Ye, Xiaoqian Wu, Zhihong Liu, Xiangcheng Liu, Chengrui Wu, Jianbo Zhou, Yaping Li, Yiqing Wang, Haotian He, Yi Yang, Yiyang Chen, Shuai Chen, Ziheng Xi, Jiacheng Li, Wei Xiao, Yiming Chen, Jiachun Jin, Zetong Zhou, Yifan Han, Zhe Shuai, Yitian Liu, Zhaohui Yang, Xinyan Le, Yanming Shao, Junting Chen, Zhongxi Chen, Zhixuan Liang, Qixuan Zhang, Jiawei Wang, Yihong Dong, Haonan Wang, Qi Zhang, Zhisheng Zheng, Wenchao Yue, Yao Mu, Zhijie Deng, Xiaokang Yang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.3057
- Topics: UAV & Autonomy, ML for Flight Dynamics, Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

Advances in foundation models show that embodied agents can move beyond tabletop manipulation to reason and act as a scene-level intelligence. Realizing this potential requires infrastructure that supports large-scale interaction with diverse environments and consistent evaluation across them. We present MoMaInf, a platform for building and running standardized simulation sandboxes for embodied agents. MoMaInf generates interactive scenes, transfers demonstrated skills across layouts, and automatically builds benchmarks from the interactions each scene supports. To increase throughput, sandboxes run independent physics simulations in parallel while sharing rendering resources. Shared specifications define what agents can observe, how they can act, and which physical events mark progress and success. We use these same events to annotate demonstrations, assign rewards, and evaluate policies. Two nested feedback loops connect policy learning with environment design. The inner loop supports agent-level self- improvement by alternating between autonomous interaction and reinforcement learning updates under fixed task definitions. For system-level self-improvement, we propose an outer loop that holds the policy fixed and uses a shared rubric to identify capability gaps during rollouts on different tasks and scenes. The system would generate scenes and tasks that target these gaps, then refine the agent and the system in the next round. With these effort, we building MoaMaInf aims to find possible route for embodied self-evolution and recursive self-improvement.

## Summary (pipeline, original wording)

- **Problem:** Advances in foundation models show that embodied agents can move beyond tabletop manipulation to reason and act as a scene-level intelligence.
- **Method:** We present MoMaInf, a platform for building and running standardized simulation sandboxes for embodied agents.
- **Key result:** To increase throughput, sandboxes run independent physics simulations in parallel while sharing rendering resources.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35350v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present MoMaInf, a platform for building and running standardized simulation sandboxes for embodied agents.; We use these same events to annotate demonstrations, assign rewards, and evaluate policies.; The inner loop supports agent-level self- improvement by alternating between autonomous interaction and reinforcement learning updates under fixed task definitions.; For system-level self-improvement, we propose an outer loop that holds the policy fixed and uses a shared rubric to identify capability gaps during rollouts on different tasks and scenes.; The system would generate scenes and tasks that target these gaps, then refine the agent and the system in the next round.; With these effort, we building MoaMaInf aims to find possible route for embodied self-evolution and recursive self-improvement.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
