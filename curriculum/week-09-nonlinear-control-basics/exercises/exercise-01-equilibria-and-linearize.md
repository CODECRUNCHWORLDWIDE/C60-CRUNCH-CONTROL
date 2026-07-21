# Exercise 1 — Find equilibria and linearize

**Goal:** the core nonlinear workflow.

## Tasks

1. For the pendulum `θ̈ = −(g/ℓ)sin(θ) − (b/mℓ²)θ̇`, find all equilibria analytically (where does `f = 0`?). You should find θ = 0 (down) and θ = π (up), each with zero velocity.
2. Write a numerical Jacobian function (from Lecture 1) and compute `A` at each equilibrium. Confirm: down is stable (eigenvalues left-half-plane), up is unstable (a positive eigenvalue).
3. Simulate the full nonlinear pendulum released from small and large initial angles near the *down* equilibrium. Show the linearization predicts the small-angle response well and the large-angle response poorly.
4. Quantify the region of validity: how large an initial angle before the linear prediction's error exceeds, say, 10%?

## Deliverable

A notebook with both equilibria classified via the Jacobian, and a quantified region of validity for the down-equilibrium linearization. You've reused linear tools on a nonlinear plant — with honest bounds.
