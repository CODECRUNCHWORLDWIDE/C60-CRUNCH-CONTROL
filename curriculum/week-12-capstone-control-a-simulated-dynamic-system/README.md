# Week 12 — Capstone: control a simulated dynamic system

> **Goal:** by Sunday you have taken one simulated dynamic system from a physical model through controller design and tuning to honest validation — proving, with plots and a stability argument, that it meets a specification under disturbances, noise, and actuator limits it was not tuned against.

This is the course, proven. You'll take one dynamic system — an inverted pendulum, a quadrotor's altitude and attitude, a DC motor, a two-tank level system, a cruise controller, anything you're drawn to — and build a complete, trustworthy control solution end to end. Model it (W1, W5), test feasibility (W6), design and tune a controller (W3, W4, W7, W10), estimate hidden state if needed (W8), handle nonlinearity (W9), and validate it digitally and honestly (W11). The deliverable is a repository someone else can clone, run, and *trust* — with plots that prove your specification is met and a written account of exactly where your controller would fail. That last part isn't a footnote; it's the mark of an engineer.

## Learning objectives

By the end of this week, you will be able to:

- **Frame** a control problem: a plant, a specification with numbers, and the disturbances and limits it must handle.
- **Design** an appropriate controller (PID, LQR, observer-based, or MPC) and justify the choice against the plant.
- **Tune** it to meet the specification, documenting the reasoning behind every gain and weight.
- **Validate** honestly: on a plant with disturbances, noise, and actuator limits it was not tuned against, with a stability argument.
- **Communicate** the result: a reproducible repo, plots that prove the spec, and a named operating envelope with failure modes.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Scoping a control project you can finish and trust](lecture-notes/01-scoping-the-capstone.md)
2. [Lecture 2 — Validating honestly and proving stability](lecture-notes/02-validation-and-stability.md)
3. [Lecture 3 — Shipping a control project others can trust](lecture-notes/03-shipping-and-communicating.md)

**Exercises**

1. [Exercise 1 — Frame the problem and model the plant](exercises/exercise-01-frame-and-model.md)
2. [Exercise 2 — Design and tune the controller](exercises/exercise-02-design-and-tune.md)
3. [Exercise 3 — Validate honestly and package it](exercises/exercise-03-validate-and-ship.md)

**Challenges**

1. [Challenge 1 — Beat a baseline, provably](challenges/challenge-01-beat-a-baseline.md)
2. [Challenge 2 — Demo and defend](challenges/challenge-02-demo-and-defend.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 12.

## Deliverable

A committed, reproducible repository containing a modeled plant, a justified and tuned controller, a validation suite proving the specification under disturbance/noise/saturation it wasn't tuned against, a stability argument (poles/margins), and a README that leads with the results and the honest limitations.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
