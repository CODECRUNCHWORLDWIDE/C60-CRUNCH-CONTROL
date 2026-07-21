# Exercise 1 — Put three systems in state-space form

**Goal:** fluency writing (A, B, C, D).

## Tasks

1. Write the mass-spring-damper as (A, B, C, D) with position as the output. Confirm A is 2×2, B is 2×1, C is 1×2.
2. Write the series RLC circuit (states: charge, current) in state-space form with the capacitor voltage as output.
3. Write a **double integrator** (`ẍ = u`, i.e. a frictionless mass — the model of a cart's position under force) in state-space form. This tiny system is the workhorse of the next few weeks; know it cold.
4. For each, compute eigenvalues of A with `np.linalg.eigvals` and classify stability.

## Deliverable

A notebook with three (A, B, C, D) definitions, their eigenvalues, and a stability classification. Note the double integrator has both poles at the origin — marginally stable, and why that matters for control.
