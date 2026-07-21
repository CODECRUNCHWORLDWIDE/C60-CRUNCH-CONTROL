# Week 9 — Nonlinear control basics

> **Goal:** by Sunday you can analyze a nonlinear system's equilibria and their stability, linearize about an operating point to reuse everything from Weeks 4–8, reason about stability with Lyapunov functions when linearization isn't enough, and apply feedback linearization to cancel known nonlinearities.

Everything so far assumed **linearity** — that doubling the input doubles the response. Real systems break that: a pendulum's `sin(θ)`, an actuator's saturation, aerodynamic drag's `v²`, friction's dead zone. This week meets nonlinearity head-on. The first and most practical tool is **linearization** — approximate the nonlinear system by a linear one near an operating point and reuse all your linear machinery, valid in a neighborhood. When that neighborhood isn't big enough, **Lyapunov theory** proves stability without solving the equations, and **feedback linearization** cancels known nonlinearities exactly. This is the bridge from textbook control to the messy systems you'll actually meet.

## Learning objectives

By the end of this week, you will be able to:

- **Find** the equilibria of a nonlinear system and classify their local stability via the Jacobian.
- **Linearize** a nonlinear system about an operating point and quantify the region where the approximation holds.
- **Apply** a Lyapunov function to prove stability without solving the differential equations.
- **Use** feedback linearization to cancel a known nonlinearity and control the result linearly.
- **Recognize** nonlinear phenomena — multiple equilibria, limit cycles, finite escape — that linear intuition misses.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Equilibria, Jacobians, and linearization](lecture-notes/01-linearization.md)
2. [Lecture 2 — Lyapunov stability: proving it without solving it](lecture-notes/02-lyapunov-stability.md)
3. [Lecture 3 — Feedback linearization and other nonlinear tools](lecture-notes/03-feedback-linearization.md)

**Exercises**

1. [Exercise 1 — Find equilibria and linearize](exercises/exercise-01-equilibria-and-linearize.md)
2. [Exercise 2 — Prove stability with a Lyapunov function](exercises/exercise-02-lyapunov.md)
3. [Exercise 3 — Cancel a nonlinearity by feedback](exercises/exercise-03-feedback-linearization.md)

**Challenges**

1. [Challenge 1 — Swing up the pendulum with energy control](challenges/challenge-01-swing-up.md)
2. [Challenge 2 — Find and analyze a limit cycle](challenges/challenge-02-limit-cycle.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 10.

## Deliverable

A notebook that takes a nonlinear plant (pendulum, or a system with a nonlinear spring/drag), finds and classifies its equilibria, linearizes about one, validates the linear approximation's region, and applies either a Lyapunov analysis or feedback linearization to control it beyond the linear region.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
