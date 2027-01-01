# TANDEM: An MLLM-Guided Policy for Tactile-Informed Manipulation Beyond Demonstrations

- Paper: [2612.51071](https://arxiv.org/abs/2612.51071v1)
- Authors: Chang Su, Shuhe Huang, Zeyu Xia, Xiaolong Liu, Ranyi Yu, Dangdang Li, Chenyang Guo, Yifei Zhan, Hang Su, Daolin Ma, Jun Zhu
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

General-purpose multimodal large language models (MLLMs) offer spatial reasoning for manipulation beyond task demonstrations, unlocking new opportunities to generalize the fine-grained control capabilities of learned tactile policies. However, combining these capabilities requires resolving two challenges: direct MLLM corrections can introduce configurations unfamiliar to the execution policy, and high-level spatial guidance leaves contact-dependent actions unspecified. We introduce TANDEM, an MLLM-guided policy that aligns high-level guidance with learned manipulation skills and refines its execution through tactile feedback. Our goal-conditioned coordination mechanism enables the execution model to adapt MLLM-generated end-effector goals according to their confidence and its learned manipulation skills. To ground this guidance in physical contact, we jointly predict actions and future contact changes, using tactile feedback to refine actions as contact evolves. Across five tactile-dependent real-world tasks involving fragile objects, liquids, and tools, TANDEM achieves 58% average success under out-of-distribution conditions, compared with 32% for direct MLLM control and 2% for the strongest non-MLLM baseline. It also achieves the highest average in-distribution success of 80%, ranking first or jointly first on four of five tasks. Ablation studies on fine-grained tool manipulation show that TANDEM achieves 60% task success compared with 30% for a propose-and-select strategy and 20% for either model alone. In fragile-object manipulation, online tactile feedback doubles task success from 40% to 80%.

## Summary (pipeline, original wording)

_No summary generated._
