# Exercise 3 — Build and simulate a MIMO system

**Goal:** experience state space's multi-input/output advantage.

## Tasks

1. Model **two masses coupled by a spring** (masses `m₁, m₂`, coupling stiffness `kc`, each on its own ground spring). Define the 4-state vector (two positions, two velocities) and write the 4×4 A, the B (two inputs — a force on each mass), and C (two outputs — both positions).
2. Simulate: push mass 1 only, and watch mass 2 start moving through the coupling. Plot both positions.
3. Compute the four eigenvalues of A. Identify the two oscillation frequencies (the coupled modes).
4. Show that trying to write this as SISO transfer functions would require four separate `Gᵢⱼ(s)` — argue in a sentence why state space is cleaner here.

## Deliverable

A notebook with the 4-state coupled system simulated, both positions plotted showing energy transfer, and the four eigenvalues identified. This is your first real multi-state plant.
