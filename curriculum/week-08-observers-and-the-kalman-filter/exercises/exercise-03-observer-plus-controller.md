# Exercise 3 — Output feedback via separation

**Goal:** combine estimation and control.

## Tasks

1. Take a plant where you can't measure the full state (e.g. the inverted pendulum measuring only cart position and pole angle, not the velocities).
2. Design a state-feedback controller `K` (LQR or pole placement) *and* an observer `L` (or Kalman filter) independently.
3. Combine them: `u = −K·x̂`, with the observer producing `x̂` from `y` and `u`. Simulate the closed loop.
4. **Verify the separation principle:** compute the eigenvalues of the full combined system and confirm they equal the union of the controller poles and the observer poles.

## Deliverable

A notebook with a working output-feedback controller (only outputs measured) that stabilizes the plant, plus numerical confirmation that the closed-loop poles are the controller and observer poles combined. Separation, proven.
