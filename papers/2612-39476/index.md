# Glassmaker: Reconstructing Complex Transparent Objects From Images

- Paper: [2612.39476](https://arxiv.org/abs/2612.39476v1)
- Authors: Yue Yin, Dylan Campbell
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Reconstructing transparent objects from posed images is challenging because refraction violates straight-line multi-view consistency. Even everyday objects, like a glass of white wine, can be complex, due to strong refraction, multiple transparent materials, and tinting. Here, internal interfaces are difficult to infer from appearance alone, and refracted rays are highly sensitive to small changes in geometry, making local optimization highly dependent on initialization and prone to converge to poor local minima. To address these challenges, we introduce Glassmaker, an agentic reconstruction method that fits transparent objects using a coarse-to-fine approach. First, silhouette-based reconstruction initializes the outer surface without relying on photometric consistency, and a vision-language model agent initializes the internal structures and materials, as well as proposing a low-dimensional set of geometry and material parameters. Second, we globally optimize these parameters to obtain a coarse object fit without getting trapped in local minima. Last, we locally optimize the mesh vertices with a photometric loss to refine the details. The method produces an editable 3D asset with explicit geometry and materials. The agent's interior initialization and object-specific parametrization enable reconstruction of complex transparent objects for which existing local optimization methods fail. On a large dataset, Glassmaker improves PSNR by 2.26 dB and reduces chamfer distance by a factor of 5.7 compared with the strongest competitor.

## Summary (pipeline, original wording)

_No summary generated._
