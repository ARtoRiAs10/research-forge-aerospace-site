# Differentiable Predictive Control for Greenhouse Climate: A Comparison with Nonlinear MPC

- Paper: [2612.39260](https://arxiv.org/abs/2612.39260v1)
- Authors: Soumo Emmanuel Arnaud, Athanasios Polydoros
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Greenhouse cultivation supports year-round food production but requires substantial energy and CO2 to regulate indoor climate. Nonlinear model predictive control (MPC) trades crop growth against these resources, but solves a nonlinear program online at every step. Differentiable predictive control (DPC) instead trains an explicit neural policy offline by backpropagating the economic closed-loop cost through a differentiable model, here a neural ODE identified from plant data, so online control reduces to one policy evaluation (0.35 ms against 0.4 s). How much performance is lost on the true plant when the model is learned, and how it can be recovered, are largely unexplored. To our knowledge, this is the first application of DPC to greenhouse climate control. In closed-loop simulations of lettuce cultivation, the policy came within 13-18 percent of the cost of an exact-model MPC on its learned model, but cost two to three times as much on the plant: optimizing against the learned model drives the policy onto the active humidity constraint as the model sees it, where identification error becomes violation. Tightening the humidity limit in training by twice the one-step model error and training on episodes no longer than the MPC horizon lowered the cost by 42-59 percent and the model-plant gap to 1-5 percent, whereas either alone left a gap of 15-104 percent. The policy then cost 17-19 percent more than the exact-model MPC with the same tightening, but 22-26 percent less than the same MPC using the learned model, which re-optimizes onto the model constraint almost every step. With equal tightening, the MPC remained cheaper up to four times the nominal sensor noise. On seven unseen weather years, the policy kept crop yield within 1 percent of the MPC, but its humidity violations increased. An explicit policy can exploit a learned model more robustly than an MPC.

## Summary (pipeline, original wording)

_No summary generated._
