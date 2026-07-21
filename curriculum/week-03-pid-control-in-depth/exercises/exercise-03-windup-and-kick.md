# Exercise 3 — Reproduce and fix windup and derivative kick

**Goal:** make the two classic PID pathologies happen, then cure them.

## Tasks

1. **Windup:** add an actuator limit (`clip(u, -5, 5)`). Command a large setpoint step so the actuator saturates for a while. Show the naive PID massively overshooting due to a wound-up integral. Then add anti-windup (pause integration when saturated) and show the overshoot cured.
2. **Derivative kick:** with derivative-on-error, apply a step change in the *reference* and capture the spike in `u`. Switch to derivative-on-measurement and show the spike gone, with identical damping otherwise.
3. Overlay before/after `u` and `y` for both fixes.

## Deliverable

A notebook with before/after plots for windup and for derivative kick. Two sentences each on why the fix works. These are the fixes that make PID field-ready.
