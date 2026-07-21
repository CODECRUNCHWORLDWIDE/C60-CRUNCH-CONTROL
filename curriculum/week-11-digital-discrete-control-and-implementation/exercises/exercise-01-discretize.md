# Exercise 1 — Discretize a plant and controller

**Goal:** move a continuous design onto a clock correctly.

## Tasks

1. Take the mass-spring-damper and discretize it with `cont2discrete((A, B, C, D), T, method='zoh')` for a sample period `T` you choose (start fast, e.g. 20× the natural frequency).
2. Simulate the discrete model `x[k+1] = A_d x[k] + B_d u[k]` and confirm it matches the continuous `solve_ivp` trajectory at the sample instants.
3. Discretize your Week-7 state-feedback controller (or Week-3 PID) and run the closed loop entirely in discrete time with zero-order hold.
4. Verify discrete stability: compute `eigvals(A_d − B_d K)` and confirm all poles are inside the unit circle (`|z| < 1`).

## Deliverable

A notebook where the discrete plant matches the continuous one at sample points and the discrete closed loop is stable (poles inside the unit circle). You've moved a design onto real sampling.
