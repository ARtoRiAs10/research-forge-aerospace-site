# Neural ODE-Based Economic Model Predictive Control for Greenhouse Climate Optimization

- Paper: [2612.39285](https://arxiv.org/abs/2612.39285v1)
- Authors: Soumo Emmanuel Arnaud, Athanasios Polydoros
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Economic nonlinear model predictive control (NMPC) of greenhouse climate relies on a coupled climate-crop prediction model. In this simulation study, the physics-based model in the NMPC was replaced by a neural ordinary differential equation (neural ODE) trained on data from a benchmark lettuce greenhouse model, and a latent neural ODE forecasts the weather from past observations. The constraint back-offs of the controller were tuned offline by backpropagating the closed-loop cost through the differentiable controller. Four configurations were compared: neural-ODE and exact model NMPC, each with and without tuned back-offs. They were tested on four staggered 40-day weather periods not used for training, with three weather forecasts and measurement noise up to eight times the standard sensor noise. Without noise, the neural-ODE NMPC reached an economic profit indicator (EPI) comparable to that of the exact-model NMPC, but its weighted objective was 37-74 percent higher, mainly because of humidity constraint violations; tuning the back-offs reduced this objective by 11-15 percent. Under standard sensor noise, the objective of the tuned neural-ODE NMPC increased by only 2-4 percent above its noise-free value, against 10-15 percent for the tuned exact-model NMPC. The tuned exact-model NMPC nevertheless kept the lower objective at every noise level and with every forecast. The learned weather forecast recovered 68-84 percent of the objective increase that persistence forecasting causes relative to a perfect forecast. These results indicate that a neural-ODE surrogate with tuned back-offs preserves the economic return of the exact-model NMPC and degrades less under measurement noise, but that its humidity prediction error still limits constraint satisfaction.

## Summary (pipeline, original wording)

_No summary generated._
