# Week 8 — Observers & the Kalman filter

> **Goal:** by Sunday you can build a Luenberger observer that reconstructs a system's full state from limited measurements, understand it as the dual of pole placement, and build a Kalman filter that optimally fuses a noisy sensor with a model — then combine an observer with your Week-7 controller.

Week 7's full-state feedback assumed you could measure *every* state. You usually can't — a drone doesn't directly sense its velocity, a motor doesn't report its internal flux. So you **estimate** the hidden state from the outputs you *do* measure, using a model. The **Luenberger observer** does this for clean signals; the **Kalman filter** does it optimally when both the sensor and the model are noisy. This is the estimation half of control, the exact dual of Week 6–7's steering half, and combining an observer with a controller (the **separation principle**) gives you output-feedback control of systems you can only partially see.

## Learning objectives

By the end of this week, you will be able to:

- **Build** a Luenberger observer that estimates the full state from measured outputs and a model.
- **Place** the observer's error-dynamics poles, using the duality with controller pole placement.
- **Explain** the Kalman filter as the optimal observer under Gaussian process and measurement noise.
- **Implement** the Kalman filter's predict-update cycle and tune it via the noise covariances Q and R.
- **Combine** an observer with a state-feedback controller and state the separation principle.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — The Luenberger observer: estimating hidden state](lecture-notes/01-luenberger-observer.md)
2. [Lecture 2 — The Kalman filter: optimal estimation under noise](lecture-notes/02-kalman-filter.md)
3. [Lecture 3 — Combining observer and controller: output feedback](lecture-notes/03-separation-principle.md)

**Exercises**

1. [Exercise 1 — Build a Luenberger observer](exercises/exercise-01-build-observer.md)
2. [Exercise 2 — Build a Kalman filter](exercises/exercise-02-kalman-filter.md)
3. [Exercise 3 — Output feedback via separation](exercises/exercise-03-observer-plus-controller.md)

**Challenges**

1. [Challenge 1 — Tune a Kalman filter for a real trade-off](challenges/challenge-01-tune-kalman.md)
2. [Challenge 2 — When the Kalman filter's assumptions break](challenges/challenge-02-broken-assumptions.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 9.

## Deliverable

A notebook that builds a Luenberger observer for a partially measured plant (e.g. estimate velocity from position only), then a Kalman filter fusing a noisy sensor with the model, and finally an observer-based output-feedback controller — with plots of true vs. estimated state and estimation error converging to zero.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
