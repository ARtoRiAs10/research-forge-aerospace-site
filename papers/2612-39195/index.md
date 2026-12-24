# OpenXNav: A Generalist Physical Agent for Any Open-World Navigation

- Paper: [2612.39195](https://arxiv.org/abs/2612.39195v1)
- Authors: Han Zheng, Zhe Chen, Yijian Li, Guli Zhang, Kaixuan Wang, Xiaozhi Chen, Shaojie Shen, Ming Yang, Tong Qin
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2944
- Topics: Guidance, Navigation & Control, Aerodynamics & CFD

## Abstract

How much navigational intelligence must we build into a robot, and how much do foundation models already possess? We introduce OpenXNav, a generalist physical agent for open-world navigation across any environments and any tasks. Without predefined task categories or explicit subtask decomposition, the model decides what information to seek and where to move. It uses a history of panoramic views and robot poses as context, queries digital maps and guides motion through pixel goals. Across 16 field trials totalling 5.270 km, the robot navigated at night using daytime photographs, independently found and read a site map to locate multiple buildings, negotiated stairs, escalators, lifts and footbridges, navigated metro stations, boarded a bus and completed a 1.723-km indoor-outdoor meal delivery. Foundation models already exhibit strong semantic generalization. Overengineering agent harnesses or skills constrains the model's inherent intelligence. Appropriate context, digital tools and physical interfaces unlock this intelligence for various open-world navigation.

## Summary (pipeline, original wording)

- **Problem:** How much navigational intelligence must we build into a robot, and how much do foundation models already possess?
- **Method:** We introduce OpenXNav, a generalist physical agent for open-world navigation across any environments and any tasks.
- **Key result:** Across 16 field trials totalling 5.270 km, the robot navigated at night using daytime photographs, independently found and read a site map to locate multiple buildings, negotiated stairs, escalators, lifts and footbridges, navigated metro stations, boarded a bus and completed a 1.723-km indoor-outdoor meal delivery.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39195v1
- **Key numbers:**
  - 16 reported value — Across 16 field trials totalling 5.270 km, the robot navigated at night using daytime photographs, independently found and read a site map to locate multiple buildings, negotiated stairs, escalators,  (source: https://arxiv.org/abs/2612.39195v1)
  - 5.27 reported value — Across 16 field trials totalling 5.270 km, the robot navigated at night using daytime photographs, independently found and read a site map to locate multiple buildings, negotiated stairs, escalators,  (source: https://arxiv.org/abs/2612.39195v1)
  - 1.723 reported value — Across 16 field trials totalling 5.270 km, the robot navigated at night using daytime photographs, independently found and read a site map to locate multiple buildings, negotiated stairs, escalators,  (source: https://arxiv.org/abs/2612.39195v1)

## Buildability

- Method family: kalman_navigation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (kalman_navigation)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (kalman_navigation)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: How much navigational intelligence must we build into a robot, and how much do foundation models already possess?; We introduce OpenXNav, a generalist physical agent for open-world navigation across any environments and any tasks.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template kalman_navigation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
