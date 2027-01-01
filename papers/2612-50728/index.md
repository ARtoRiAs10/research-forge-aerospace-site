# LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees

- Paper: [2612.50728](https://arxiv.org/abs/2612.50728v1)
- Authors: Yoshihiro Sato, Sunhwi Kang, Katsushi Ikeuchi
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3861
- Topics: Aerodynamics & CFD

## Abstract

End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment. Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tree. Because earlier LLMs could not reliably compose long-horizon trees from fine-grained skills, Operation Builder required macro-skills (task-cohesions) whose operand parameters were learned from human demonstrations via Learning from Observation (LfO). Leveraging recent Vision-Language Models (VLMs), we propose LFO-Behavior Tree Generator (LFO-BTG) as the next-generation evolution of this paradigm. Rather than maintaining TSS, we adopt the open execution engine of Graph-as-Policies (GaP) solely as a deterministic runtime for typed Directed Acyclic Graphs (workflow.json), replacing GaP's multi-stage inference engine with a single model-agnostic VLM agent. The executed skills come from our first-principles LfO skill library (SKILL.md), grounded in LfO 2.0: grasping skills from Yoshikawa's closure theory (3 categories) and manipulation skills from Kuhn-Tucker contact-state transitions (12 skills). Experiments show modern VLMs can directly compose these principled skills for tasks such as bottle transfer and pick-handover-insert without human demonstrations. Through video-based closed-loop self-debugging, a single VLM agent combines skill refinement and graph operand updates, completing a three-subgraph workflow in 2-3 turns (1-2 minutes) versus 27 API calls for GaP's native generator. A T-shirt folding study highlights where human-in-the-loop intervention remains useful for deformable objects. Code and skills: https://github.com/katsushi-ikeuchi/LFO-BTG

## Summary (pipeline, original wording)

- **Problem:** End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment.
- **Method:** Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tree.
- **Key result:** The executed skills come from our first-principles LfO skill library (SKILL.md), grounded in LfO 2.0: grasping skills from Yoshikawa's closure theory (3 categories) and manipulation skills from Kuhn-Tucker contact-state transitions (12 skills).
- **Claimed novelty:** The executed skills come from our first-principles LfO skill library (SKILL.md), grounded in LfO 2.0: grasping skills from Yoshikawa's closure theory (3 categories) and manipulation skills from Kuhn-Tucker contact-state transitions (12 skills).
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** A T-shirt folding study highlights where human-in-the-loop intervention remains useful for deformable objects.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50728v1
- **Key numbers:**
  - 2.0 reported value — The executed skills come from our first-principles LfO skill library (SKILL.md), grounded in LfO 2.0: grasping skills from Yoshikawa's closure theory (3 categories) and manipulation skills from Kuhn-T (source: https://arxiv.org/abs/2612.50728v1)
  - 12 reported value — The executed skills come from our first-principles LfO skill library (SKILL.md), grounded in LfO 2.0: grasping skills from Yoshikawa's closure theory (3 categories) and manipulation skills from Kuhn-T (source: https://arxiv.org/abs/2612.50728v1)
  - 27 reported value — Through video-based closed-loop self-debugging, a single VLM agent combines skill refinement and graph operand updates, completing a three-subgraph workflow in 2-3 turns (1-2 minutes) versus 27 API ca (source: https://arxiv.org/abs/2612.50728v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tree.; Leveraging recent Vision-Language Models (VLMs), we propose LFO-Behavior Tree Generator (LFO-BTG) as the next-generation evolution of this paradigm.; Rather than maintaining TSS, we adopt the open execution engine of Graph-as-Policies (GaP) solely as a deterministic runtime for typed Directed Acyclic Graphs (workflow.json), replacing GaP's multi-stage inference engine; The executed skills come from our first-principles LfO skill library (SKILL.md), grounded in LfO 2.0: grasping skills from Yoshikawa's closure theory (3 categories) and manipulation skills from Kuhn-Tucker contact-state 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
