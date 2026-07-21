# Exercise 2 — Second order to state form

**Goal:** convert second-order systems to first-order state vectors fluently.

## Tasks

1. For the mass-spring-damper `m·ẍ = u − b·ẋ − k·x`, write the two-state form `ẋ₁ = ...`, `ẋ₂ = ...` with `x₁ = position`, `x₂ = velocity`. Implement `deriv(x, u)` returning a length-2 array.
2. For a series **RLC circuit** driven by voltage `u`, with `L·q̈ + R·q̇ + q/C = u` (charge `q`), define states `x₁ = q`, `x₂ = q̇` (current) and write the state form.
3. For a **pendulum** `θ̈ = −(g/ℓ)·sin(θ) − (b/m)·θ̇`, define `x₁ = θ`, `x₂ = θ̇` and write it. Note: this one is *nonlinear* (the `sin`). Flag which of your three systems are linear and which are not.

## Deliverable

A notebook with three `deriv` functions and a one-line comment on each saying whether it is linear or nonlinear, and why. Predicting linearity before simulating is the skill.
