# Agentic Robotic Ultrasound with an LLM Coding Agent

- Paper: [2612.37225](https://arxiv.org/abs/2612.37225v1)
- Authors: Joonho Seo, Seongbo Shim, Deokgi Jeong
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Autonomous robotic ultrasound has relied on organ-specific imitation-learning policies or predesigned scan procedures, so data collection and training, or procedure design, must be repeated whenever the target organ or examination purpose changes. This paper proposes agentic robotic ultrasound, in which a large language model (LLM) coding agent writes the control code itself, instead of calling prepared tools, and scans autonomously from natural-language instructions. A general-purpose coding agent without task-specific training or fine-tuning was given only shell access, together with a device description, safety rules, and task instructions in natural language. The agent mapped the anatomical terms in the instructions to positions and directions on the scan target, wrote perception, calibration, and force-control code to bring the probe into contact, and interpreted the ultrasound images to decide the next probe motion. Three tasks were evaluated on an upper-abdominal phantom: a caudal scan from the epigastrium, acquisition of the short- and long-axis views of the kidney, and the search for and revisit of a liver lesion. In 15 runs with the phantom repositioned before each run, the agent completed the tasks without user guidance and met the success criteria in 12 (80%). Because the agent states the reason for each scanning motion in natural language, a human can review and correct it verbally, and the resulting procedures and code are accumulated, after human approval, in a skill plugin for reuse in later tasks. This study shows that LLM-based robot control can extend beyond object manipulation to medical robotic tasks requiring both anatomical knowledge and contact control.

## Summary (pipeline, original wording)

_No summary generated._
