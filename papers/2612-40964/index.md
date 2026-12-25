# MoRA-World: A World Robots Can Practice In

- Paper: [2612.40964](https://arxiv.org/abs/2612.40964v1)
- Authors: Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes. Given this guidance and initial images, a video model built on MiniMax H3 predicts how objects in the scene respond to the robot's actions and renders synchronized head and wrist views. A shared action space for cross-embodiment control lets us pretrain MoRA-World on over 5,000 hours of manipulation video spanning seven robot platforms and human hands. A 3D viewpoint memory helps preserve scene details across revisits. We adapt the pretrained model for causal autoregressive generation and distill it to four denoising steps per video chunk, enabling live VR teleoperation at 24 fps. In closed-loop evaluation, a policy acts on the rendered views, and a physics engine updates the scene in response. For policy learning, we introduce One $\rightarrow$ Many $\rightarrow$ Photorealistic (OMP). A coding agent translates a single demonstration into a task program that plans motions for new layouts and replans after failures. OMP pairs each trajectory verified in simulation with observations rendered by MoRA-World. Across three tabletop and two mobile tasks, mean real-robot success rose from 18% for the baseline policies to 66% for policies trained or fine-tuned with OMP data. We hope this hybrid approach paves the way for robot learning at scale, turning limited real-world experience into a rich diversity of simulated interactions for policy learning and evaluation.

## Summary (pipeline, original wording)

_No summary generated._
