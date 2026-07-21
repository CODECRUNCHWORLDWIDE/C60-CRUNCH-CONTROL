# Exercise 1 — Build a Luenberger observer

**Goal:** estimate hidden state from partial measurement.

## Tasks

1. For the mass-spring-damper measuring **position only** (`C = [1, 0]`), confirm observability (Week 6), then design an observer gain `L` placing the error-dynamics poles (of `A − LC`) at, say, `−8 ± 8j` (faster than a typical controller).
2. Implement the observer `x̂̇ = Ax̂ + Bu + L(y − Cx̂)`. Start it from a *wrong* initial guess (e.g. `x̂ = [0, 0]` while the true state is `[1, 0]`).
3. Simulate the plant and observer together. Plot true velocity vs. estimated velocity — the state you never measured — and show the estimation error decaying to zero.
4. Move the observer poles slower and faster; show the convergence speed changes accordingly.

## Deliverable

A notebook where the observer reconstructs the unmeasured velocity from position alone, with the estimation error visibly converging to zero. You estimated what you couldn't measure.
