# Week 10 — Model predictive control (MPC)

> **Goal:** by Sunday you can formulate and solve a model predictive control problem — predicting the plant over a horizon, optimizing the control sequence subject to constraints, applying the first move, and repeating — and explain why MPC is the method of choice when actuator and state limits matter.

LQR (Week 7) is optimal — but it assumes the actuator can deliver whatever it commands and the state can go anywhere. Real systems have hard limits: a valve is at most fully open, a car can't exceed a lane, a battery has a max current. **Model predictive control** is the method that handles constraints head-on. Each step it uses the model to *predict* the future over a horizon, *optimizes* the control sequence to minimize a cost while respecting all constraints, applies only the *first* move, then re-optimizes at the next step with fresh measurements. It's LQR that can say 'no' to the impossible — and it runs everything from oil refineries to self-driving cars. This week you build one.

## Learning objectives

By the end of this week, you will be able to:

- **Formulate** the MPC optimization: predict over a horizon, minimize a cost, subject to dynamics and constraints.
- **Explain** the receding-horizon idea — optimize a sequence, apply the first move, repeat — and why it works.
- **Solve** the MPC quadratic program each step with a numerical optimizer, and apply it in closed loop.
- **Impose** actuator (input) and state constraints, and show MPC respecting limits LQR would violate.
- **Reason** about the trade-offs: horizon length, computational cost, feasibility, and stability.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — The receding-horizon idea](lecture-notes/01-receding-horizon.md)
2. [Lecture 2 — Formulating and solving the MPC optimization](lecture-notes/02-formulating-the-qp.md)
3. [Lecture 3 — Horizon, feasibility, and stability](lecture-notes/03-tradeoffs-and-stability.md)

**Exercises**

1. [Exercise 1 — Build an unconstrained MPC and match LQR](exercises/exercise-01-first-mpc.md)
2. [Exercise 2 — Add constraints and beat LQR's limits](exercises/exercise-02-add-constraints.md)
3. [Exercise 3 — Explore horizon and infeasibility](exercises/exercise-03-horizon-and-feasibility.md)

**Challenges**

1. [Challenge 1 — MPC a plant where constraints truly bind](challenges/challenge-01-mpc-a-real-plant.md)
2. [Challenge 2 — MPC under model error and disturbance](challenges/challenge-02-robust-mpc.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 11.

## Deliverable

A notebook that implements MPC for a constrained plant (e.g. the double integrator or a tank with input and state limits), solving the constrained optimization each step, applying the first control move, and demonstrating it honoring constraints that unconstrained LQR would violate — with plots of state, control, and the active constraints.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
