# Week 7 — Pole placement & LQR

> **Goal:** by Sunday you can design a full-state-feedback controller u = −Kx, place the closed-loop poles anywhere (for a controllable system), and — when choosing pole locations gets hard — use the Linear Quadratic Regulator to compute the optimal gain from a cost function you specify.

Now you design real controllers. With the state available, **full-state feedback** `u = −Kx` lets you place every closed-loop pole exactly where you want — the culmination of Weeks 4–6. But on a multi-state system, *where* should the poles go? Guessing gets hard fast. The **Linear Quadratic Regulator (LQR)** answers it by optimization: you specify how much you care about state error versus control effort, and LQR computes the gain that minimizes that cost — automatically placing the poles optimally. This is the crown jewel of classical modern control, and it's what stabilizes the inverted pendulum you linearized in Week 5.

## Learning objectives

By the end of this week, you will be able to:

- **Design** a full-state-feedback controller u = −Kx and form the closed-loop matrix A − BK.
- **Place** the closed-loop poles at chosen locations for a controllable system (by hand and with scipy).
- **Formulate** the LQR problem: the quadratic cost with weighting matrices Q and R.
- **Compute** the optimal LQR gain by solving the Riccati equation, and interpret Q and R as design knobs.
- **Stabilize** an unstable plant (the inverted pendulum) with full-state feedback and verify it in simulation.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Full-state feedback and pole placement](lecture-notes/01-full-state-feedback.md)
2. [Lecture 2 — The Linear Quadratic Regulator](lecture-notes/02-lqr.md)
3. [Lecture 3 — Tracking references and rejecting steady disturbances](lecture-notes/03-tracking-and-integral-action.md)

**Exercises**

1. [Exercise 1 — Design a pole-placement controller](exercises/exercise-01-place-poles.md)
2. [Exercise 2 — Design an LQR controller and tune Q, R](exercises/exercise-02-lqr-design.md)
3. [Exercise 3 — Stabilize the inverted pendulum](exercises/exercise-03-balance-the-pendulum.md)

**Challenges**

1. [Challenge 1 — Pole placement vs. LQR, head to head](challenges/challenge-01-pole-placement-vs-lqr.md)
2. [Challenge 2 — Design Q and R for a real specification](challenges/challenge-02-q-r-design.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 8.

## Deliverable

A notebook that stabilizes the inverted-pendulum-on-a-cart (or a comparable unstable plant) two ways — by pole placement and by LQR — compares the two designs' responses and control effort, and shows how changing Q and R reshapes the LQR solution.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
