# Week 4 — Homework

Make poles and metrics second nature before we generalize to state space next week.

## Tasks

- Derive ωn and ζ for the mass-spring-damper from scratch by matching its denominator to the canonical second-order form.
- Compute, by hand, the percent overshoot for ζ = 0.3, 0.5, 0.7, and 0.9, and memorize the ζ = 0.7 ≈ 5% landmark.
- Extend your mini-project to overlay the pole locations for three controller gains, showing them move as you change Kp and Kd.
- Read the second-order response section of the recommended text (resources) and write three sentences relating pole angle to overshoot.

## Definition of done

A committed notebook that: forms the mass-spring-damper transfer function and plots its poles; predicts step-response metrics from ζ and ωn; takes a written design spec (overshoot and settling targets), translates it to target poles, solves for PD gains by coefficient matching, and verifies in simulation that the closed loop meets the spec — with a predicted-vs-measured metrics table.

Submit by committing your work to your course repo under `week-04/`.
