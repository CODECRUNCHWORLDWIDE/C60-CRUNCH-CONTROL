# Exercise 3 — Cancel a nonlinearity by feedback

**Goal:** turn a nonlinear plant linear with control.

## Tasks

1. Take the pendulum with a torque input: `θ̈ = −(g/ℓ)sin(θ) + u`. Design feedback linearization `u = (g/ℓ)sin(θ) + v` so the system becomes `θ̈ = v` at all angles.
2. Design a linear controller `v = −k₁(θ − θ_ref) − k₂θ̇` (or LQR on the double integrator) and command the pendulum to *any* target angle, including inverted, from *any* start. Show it works globally, unlike the Week-7 local balancer.
3. **Break it:** give your cancellation a wrong `g/ℓ` (30% error) so `φ` isn't fully canceled. Show the residual nonlinearity degrading performance.
4. Add an actuator saturation and show large targets that demand more torque than available break the cancellation.

## Deliverable

A notebook where feedback linearization commands the pendulum to arbitrary angles globally, plus demonstrations of how model error and saturation break it. Exact control, honestly bounded.
