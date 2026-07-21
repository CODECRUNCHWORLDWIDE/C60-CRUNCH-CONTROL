# Exercise 1 — Watch open loop fail

**Goal:** feel, concretely, why open loop is fragile.

## Tasks

1. Take your Week-1 mass-spring-damper. Design an **open-loop** command that, according to your model, should hold the mass at position `r = 1`: since equilibrium is `x = u/k`, use the constant `u = k·r`.
2. Simulate with the *correct* model and confirm the mass settles at `x = 1`. Open loop works when the model is perfect.
3. Now break the model: simulate with the true stiffness 30% higher than the value you used to compute `u` (`k_true = 1.3·k`). Where does the mass settle? Is it at `r = 1`?
4. Add a constant disturbance force (a steady "wind") and show the open-loop controller never corrects for it.

## Deliverable

A notebook showing open loop hitting the target under a perfect model, and *missing* it under model error and disturbance. Two sentences naming exactly why it can't correct.
