# Week 8 — Homework

Estimation completes linear control. Nail it before we leave the comfort of linearity next week.

## Tasks

- Derive the observer error dynamics ė = (A − LC)e from the plant and observer equations, on paper.
- Explain in writing why the observer should generally be faster than the controller, and what limits how fast.
- Extend your Kalman mini-project to log and plot the error covariance P over time; show it settling to a steady-state value.
- Read the Kalman filter derivation in a primer (resources) and write three sentences on why it is the dual of LQR.

## Definition of done

A committed notebook that: builds a Luenberger observer reconstructing unmeasured state from limited outputs (error converging to zero); builds a Kalman filter fusing a characterized noisy sensor with the model; combines an observer/filter with a state-feedback controller into an output-feedback loop that stabilizes a partially sensed plant; and numerically verifies the separation principle (closed-loop poles = controller poles ∪ observer poles).

Submit by committing your work to your course repo under `week-08/`.
