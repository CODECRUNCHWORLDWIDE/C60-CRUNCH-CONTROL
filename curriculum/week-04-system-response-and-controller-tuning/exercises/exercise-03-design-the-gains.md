# Exercise 3 — Compute controller gains from a target

**Goal:** turn a spec into gains by matching coefficients.

## Tasks

1. Pick a target: ζ = 0.7 and ωn = 4 rad/s.
2. Using the PD closed-loop characteristic polynomial `m·s² + (b+Kd)·s + (k+Kp)`, solve for `Kp` and `Kd` that place the poles at the target (as in Lecture 3).
3. Simulate the closed loop with those gains and measure the actual ζ and ωn (from overshoot and settling). Confirm they match the target.
4. Now change the target to ζ = 1.0 (critically damped) and recompute; show the response no longer overshoots.

## Deliverable

A notebook that computes gains from two different targets and verifies each in simulation. You designed a controller by *specifying the response* — the whole point of the week.
