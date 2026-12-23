# Body-of-Thought: Benchmarking Agentic Programming with Whole-body Physical Reasoning

- Paper: [2612.37604](https://arxiv.org/abs/2612.37604v1)
- Authors: Bowen Li, Ziyong Ma, Yifan Lin, Jonathan Li, Zihan Wang, Carlton Cort, Mohammad Shaheer, Samuel J Chew, Xinyao Li, Mayank Mishra, Alexis Yihong Hao, Shibo Zhao, Yuheng Qiu, Wenshan Wang, Deva Ramanan, Shaswot Shresthamali, Narishige Abe, Guanya Shi, Sebastian Scherer
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

While large language model (LLM)-based coding agents show promise in robotic manipulation, their whole-body physical reasoning capabilities remain poorly understood. We introduce Body-of-Thought (BoT), an integrated benchmark (BoTBench) and deployment framework (BoTSys) examining how coding agents rely on control abstractions at training time and adapt via real-world execution feedback at test time. BoTBench comprises 20 humanoid task domains involving coupled spatial, geometric, and dynamic constraints, non-prehensile manipulation, and tool use. Evaluating agents under a fixed budget across varying access to tools, abstractions, and simulator source code, we find they can compose whole-body skills with strong motion controllers and show promise in synthesizing new, end-to-end controllers. Yet, physical generalization and contact-rich interaction remain challenging. On hardware, BoTSys, a modular ROS2 stack for the Unitree G1, closes the physical generalization gap by using real feedback to iteratively guide simulation refinement, solution revision, and redeployment. Hardware experiments show that this iterative test-time refinement is critical for long-horizon whole-body reasoning in the real world.

## Summary (pipeline, original wording)

_No summary generated._
