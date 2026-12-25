# Multivariable Post-Training Robustness Inheritance Certification for Neural Network Controllers

- Paper: [2612.41403](https://arxiv.org/abs/2612.41403v1)
- Authors: Sebastián Madrigal; Antonio Visioli; Orlando Arrieta, Ramon Vilanova
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Neural network controllers can accurately reproduce the nominal closed-loop behavior of conventional controllers, yet behavioral imitation does not ensure preservation of the robustness properties of the original feedback system. This work develops a post-training framework for certifying multivariable robustness inheritance in neural network control. Extending a previously established single-loop formulation, input and output side multiloop balanced-disk robustness channels are derived for frozen local-affine neural controllers in general multiple-input multiple-output (MIMO) feedback systems. The resulting uncertainty representation is embedded in a norm-bounded full-block description, from which a teacher-referenced robustness-inheritance condition is obtained through an Integral Quadratic Constraint (IQC) formulation and an equivalent bounded-real Linear Matrix Inequality (LMI). The proposed certificate provides guaranteed input and output side inherited robustness margins without modifying the trained neural controller. The framework is evaluated on a nonlinear three-tank process using a structured MIMO teacher with decentralized regulation and dynamic decoupling. Component-level and complete neural-controller replacement are considered under batch supervised learning and enhanced scheduled sampling. The results show that controllers with closely matched nonlinear closed-loop behavior can exhibit markedly different levels of inherited multivariable robustness, highlighting the limitations of trajectory-level agreement as an indicator of robustness preservation.

## Summary (pipeline, original wording)

_No summary generated._
