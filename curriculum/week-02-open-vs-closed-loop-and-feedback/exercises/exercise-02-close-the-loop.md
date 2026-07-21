# Exercise 2 — Close the loop and reject the disturbance

**Goal:** show feedback fixing what open loop couldn't.

## Tasks

1. Replace the open-loop command with proportional feedback: `u = Kp·(r − x₁)`. Pick a `Kp` that gives a reasonable response (try a few).
2. Repeat Exercise 1's broken scenarios: 30% stiffness error and a constant disturbance. Show the closed loop drives the mass much closer to `r = 1` in both.
3. Measure the **steady-state error** (final `x₁` minus `r`) for `Kp = 1, 5, 20`. Confirm it shrinks as `Kp` grows but never reaches zero.
4. Plot open-loop vs. closed-loop response to the disturbance on one figure.

## Deliverable

A notebook where feedback visibly rejects the disturbance and tolerates the model error, plus a small table of steady-state error vs. `Kp`. Note that error shrinks but persists — the motivation for integral action next week.
