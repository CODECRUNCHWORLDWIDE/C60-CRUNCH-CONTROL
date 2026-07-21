# Exercise 2 — Tune PID to a written specification

**Goal:** hit a real target, not just 'looks good'.

## Specification

For a unit step reference, achieve: **rise time < 1.0 s**, **overshoot < 10%**, **steady-state error < 2%**, settling within 3 s.

## Tasks

1. Write helper functions that compute rise time, percent overshoot, settling time, and steady-state error from a step-response trajectory.
2. Starting from a sensible PID, tune `Kp, Ki, Kd` by hand to meet all four spec numbers. Record what each adjustment did.
3. Report your final gains and the four measured metrics, showing each meets spec.
4. Write a short "tuning log": the sequence of changes you made and your reasoning at each step.

## Deliverable

A notebook that prints the four metrics for your final tuning, all within spec, plus the tuning log. Meeting a *written* spec — not eyeballing — is the professional skill.
