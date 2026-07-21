# Exercise 2 — Prove stability with a Lyapunov function

**Goal:** certify stability without solving the equations.

## Tasks

1. For the damped pendulum, use total mechanical energy `V = ½mℓ²θ̇² + mgℓ(1 − cos θ)` as a Lyapunov candidate. Confirm it's positive definite near the down equilibrium.
2. Compute `V̇ = (∂V/∂x)·f` symbolically or numerically and show it equals `−b·θ̇²/(...)` ≤ 0 — energy only decreases.
3. Conclude asymptotic stability of the down equilibrium for *all* angles (a global result linearization can't give). Verify by simulating from large initial angles — all trajectories reach the bottom.
4. For a *linear* stable system, solve the Lyapunov equation `AᵀP + PA = −Q` with `scipy.linalg.solve_lyapunov` and confirm `P` is positive definite (so `V = xᵀPx` certifies stability).

## Deliverable

A notebook with the pendulum Lyapunov proof (V̇ ≤ 0) and the linear Lyapunov-equation certificate. You proved stability from the equations alone — no trajectories needed for the proof.
