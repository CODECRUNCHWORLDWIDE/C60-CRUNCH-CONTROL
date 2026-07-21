# Exercise 2 — Design and tune the controller

**Goal:** a controller that meets the spec on the nominal plant.

## Tasks

1. Choose your controller (PID, LQR, observer-based, or MPC) and justify the choice against the plant in writing (Lecture 1's criteria).
2. Design it: gains, weights, observer, or MPC formulation, using the appropriate week's methods. If you can't measure the full state, add an observer or Kalman filter (Week 8).
3. Tune it to meet the specification on the nominal plant, keeping a tuning log of what each adjustment did and why.
4. Verify stability on the nominal design: closed-loop poles (and observer poles if applicable), and confirm the spec numbers are met with a spec-vs-achieved table.

## Deliverable

A designed, tuned controller meeting the spec on the nominal plant, with a justification, a tuning log, and a stability verification. The nominal design is the starting point; validation (next) is where it earns trust.
