# Exercise 2 — Simulate in state space; verify poles two ways

**Goal:** confirm state space reproduces earlier results.

## Tasks

1. Simulate the mass-spring-damper as `ẋ = Ax + Bu` with forward Euler (or solve_ivp), released from an initial displacement. Confirm the trajectory matches your Week-1 result exactly.
2. Compute the poles as `eigvals(A)`. Separately, form the transfer-function denominator and compute its roots with `np.roots`. Confirm they're identical.
3. Use `scipy.linalg.expm` to compute the exact state at a few times via `expm(A·t) @ x0`, and confirm it matches your integrated trajectory (this checks your integrator).
4. Plot the response and mark the poles on the complex plane.

## Deliverable

A notebook showing the state-space simulation matching Week 1, and poles agreeing between `eigvals(A)` and `np.roots`. The matrix exponential check confirms your integrator is honest.
