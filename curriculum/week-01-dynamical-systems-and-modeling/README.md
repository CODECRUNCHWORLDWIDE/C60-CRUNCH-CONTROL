# Week 1 — Dynamical systems & modeling

> **Goal:** by Sunday you can write the differential equation for a simple mechanical or electrical system, put it in first-order (state) form, integrate it in Python, and read the resulting trajectory — with no black-box solver hiding the dynamics.

Welcome to **C60 · Crunch Control**. Before a single controller, we fix the thing every later week acts on: the **model**. Control is the art of making a system behave, and you cannot make something behave until you can describe how it moves on its own. This week has no feedback yet — it has the machinery that makes feedback meaningful: the differential equation, the state, and the numerical loop that turns math into a trajectory you can plot. Skip the rigor here and every later week inherits a plant you don't understand.

## Learning objectives

By the end of this week, you will be able to:

- **Derive** a differential equation for a mass-spring-damper and an RC/RL circuit from first principles.
- **Convert** a second-order equation into first-order state form `ẋ = f(x, u)` and explain why solvers want it that way.
- **Integrate** a system numerically with forward Euler by hand, then with `scipy.integrate.solve_ivp`, and compare them.
- **Classify** systems as linear/nonlinear, time-invariant/varying, and continuous/discrete — and say why it matters.
- **Read** a state trajectory: identify equilibrium, transient, and steady state on a plot.

## Prerequisites

- Python and NumPy basics.
- Calculus: you know what a derivative is.
- No prior controls experience assumed.

## This week

**Lectures**

1. [Lecture 1 — What control is, and why modeling comes first](lecture-notes/01-what-is-control.md)
2. [Lecture 2 — From physics to a differential equation to state form](lecture-notes/02-differential-equations-and-state.md)
3. [Lecture 3 — Integrating the model: Euler by hand, then a real solver](lecture-notes/03-simulating-dynamics.md)

**Exercises**

1. [Exercise 1 — Set up SciPy and model a falling body](exercises/exercise-01-setup-and-first-model.md)
2. [Exercise 2 — Second order to state form](exercises/exercise-02-state-form.md)
3. [Exercise 3 — Integrate by hand, then check against solve_ivp](exercises/exercise-03-euler-vs-solver.md)

**Challenges**

1. [Challenge 1 — Model a system from your own life](challenges/challenge-01-model-something-real.md)
2. [Challenge 2 — When does Euler fail?](challenges/challenge-02-integrator-showdown.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 2.

## Deliverable

A notebook that models a mass-spring-damper, writes it in state form, integrates it two ways (hand-rolled Euler and solve_ivp), and plots position and velocity versus time for a released-from-rest initial condition.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
