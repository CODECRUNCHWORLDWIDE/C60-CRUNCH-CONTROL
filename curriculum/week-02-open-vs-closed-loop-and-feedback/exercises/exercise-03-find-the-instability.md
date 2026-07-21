# Exercise 3 — Push the gain until it breaks

**Goal:** witness feedback destabilizing a stable plant.

## Tasks

1. Add a measurement delay to your closed loop: the controller uses `x₁` from `lag` time-steps ago (store a short history buffer).
2. With a fixed delay, sweep `Kp` from small to large. For each, simulate a step response and record whether it (a) settles smoothly, (b) rings but decays, or (c) diverges.
3. Find the approximate `Kp` at which the response goes from decaying to growing — the stability boundary for that delay.
4. Increase the delay and repeat. Does the critical `Kp` go up or down? Explain the relationship between delay and the gain limit.

## Deliverable

A notebook with step responses at three gains (stable, marginal, unstable) and one sentence on how delay changed the critical gain. You've now *seen* the trade the rest of the course manages.
