# Exercise 3 — Integrate by hand, then check against solve_ivp

**Goal:** connect the integration math to code and see Euler's error with your own eyes.

## Tasks

1. Implement `simulate_euler` from Lecture 3. Simulate the mass-spring-damper (`m=1, b=0.4, k=2`) released from `x₁=1, x₂=0`, with `u=0`, for 20 seconds at `dt=0.05`.
2. Plot position versus time. Confirm it oscillates and decays to zero.
3. Now simulate the *same* system with `solve_ivp`. Overlay both trajectories on one plot.
4. Re-run Euler with `dt=0.5` (ten times bigger). Overlay it. Describe how it diverges from the accurate solution — does it decay too slowly, or gain energy?

## Deliverable

A notebook with an overlay plot of Euler (`dt=0.05`), Euler (`dt=0.5`), and `solve_ivp`. Two sentences on what step size did to accuracy. If big-`dt` Euler *grows*, you've seen numerical instability — the lesson.
