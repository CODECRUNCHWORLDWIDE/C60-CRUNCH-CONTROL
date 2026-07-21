# Exercise 1 — Read stability from the poles

**Goal:** predict behavior from pole locations, then confirm.

## Tasks

1. For the mass-spring-damper, form the denominator `m·s² + b·s + k` and compute its poles with `np.roots` for three dampings: `b = 0` (undamped), `b = 0.4` (light), `b = 4` (heavy, with `m=1, k=2`).
2. For each, classify by pole location: stable/marginal/unstable, oscillatory or not, underdamped/critically/overdamped.
3. Simulate each system's response to an initial displacement and confirm your classification matches the trajectory (oscillates forever / rings down / no overshoot).
4. Plot all three pole sets on the complex plane, marked.

## Deliverable

A notebook pairing each pole plot with the matching time response, and a one-line prediction (written *before* simulating) for each that the simulation confirms.
