# Exercise 1 — Build a PID class and control the plant

**Goal:** a working, reusable PID.

## Tasks

1. Implement the `PID` class from Lecture 2 (`step(r, y)` returning `u`, carrying `integral` and `e_prev`).
2. Control your mass-spring-damper to a step reference `r = 1`. Start with `Kp = 5, Ki = 0, Kd = 0` (pure P) and confirm the Week-2 steady-state error.
3. Add integral action (`Ki` up from 0) and show the steady-state error vanishing. Note any overshoot it introduces.
4. Add derivative action (`Kd` up from 0) and show it reducing overshoot and settling time.

## Deliverable

A notebook with one plot per stage (P, then PI, then PID) showing the error's steady-state offset disappear with I and the overshoot shrink with D. Label what each term did.
