# Exercise 2 — Add constraints and beat LQR's limits

**Goal:** show MPC doing what LQR cannot.

## Tasks

1. Add an **input constraint** `|u| ≤ u_max` to your MPC, with `u_max` small enough that LQR would want to exceed it.
2. Simulate both: LQR with its output naively clipped to `±u_max`, and MPC with the constraint built in. Command an aggressive setpoint change.
3. Show MPC produces a better response (less overshoot, no windup-like artifacts) because it *plans* for the limit, while clipped LQR overshoots or oscillates.
4. Add a **state constraint** (e.g. `|position| ≤ x_max`, a track limit) and show MPC keeping the state within bounds where clipped LQR blows through it.

## Deliverable

A notebook contrasting constrained MPC with clipped LQR on both an input and a state constraint, with MPC visibly respecting limits the clipped controller violates. This is MPC's reason to exist.
