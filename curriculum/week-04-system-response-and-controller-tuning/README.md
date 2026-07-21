# Week 4 — System response & controller tuning

> **Goal:** by Sunday you can read a transfer function's poles to predict a system's response before simulating it, quantify a response with the standard metrics, and use that connection to tune a controller deliberately instead of by trial and error.

You've been tuning by feel. This week makes it a science. Every linear system's behavior is written in its **poles** — a handful of numbers that determine whether it's stable, how fast it responds, and how much it overshoots. You'll learn to read poles like a diagnosis, translate them into the metrics engineers actually specify (rise time, overshoot, settling time), and then *place* them where you want by choosing controller gains. This is the bridge from PID's trial-and-error to the model-based design of Weeks 5–7. The transfer function and the pole are the vocabulary the rest of the course speaks.

## Learning objectives

By the end of this week, you will be able to:

- **Compute** a transfer function from a differential equation and find its poles.
- **Predict** stability, speed, and overshoot from pole locations in the complex plane — before simulating.
- **Quantify** a step response with rise time, peak time, percent overshoot, settling time, and steady-state error.
- **Relate** the second-order parameters — natural frequency ωn and damping ratio ζ — to those metrics.
- **Tune** a controller by choosing where you want the closed-loop poles, then solving for the gains.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Transfer functions and poles](lecture-notes/01-transfer-functions-and-poles.md)
2. [Lecture 2 — Damping, natural frequency, and the shape of the response](lecture-notes/02-second-order-response.md)
3. [Lecture 3 — Tuning as moving the poles](lecture-notes/03-tuning-by-pole-placement.md)

**Exercises**

1. [Exercise 1 — Read stability from the poles](exercises/exercise-01-poles-and-stability.md)
2. [Exercise 2 — Predict metrics, then measure them](exercises/exercise-02-metrics-from-zeta.md)
3. [Exercise 3 — Compute controller gains from a target](exercises/exercise-03-design-the-gains.md)

**Challenges**

1. [Challenge 1 — When is a system 'really' second order?](challenges/challenge-01-dominant-poles.md)
2. [Challenge 2 — You can't have everything](challenges/challenge-02-spec-tradeoffs.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 5.

## Deliverable

A notebook that takes the mass-spring-damper, forms its transfer function, plots its poles, predicts the step-response metrics from ζ and ωn, then verifies the prediction against a simulation — and adjusts a controller gain to move the poles to a target damping.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
