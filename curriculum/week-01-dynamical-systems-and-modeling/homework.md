# Week 1 — Homework

Consolidate Week 1. These take a couple of focused hours and prepare Week 2's leap to feedback.

## Tasks

- Derive the state-form equations for the RLC circuit and the pendulum from scratch, on paper, without looking at the notes.
- Write a one-paragraph plain-English explanation of 'state' you could give a smart 12-year-old — use the spring's position-and-velocity example.
- Extend your mini-project to compute and plot total mechanical energy over time; confirm it decreases monotonically with damping.
- Read the SciPy solve_ivp documentation (in resources) and list three arguments (e.g. method, max_step, rtol) and what each controls.

## Definition of done

A committed notebook that models the mass-spring-damper in state form, integrates it with both hand-written Euler and solve_ivp, plots position and velocity for a released-from-rest initial condition, and includes the three physics sanity checks (equilibrium, energy decreasing, step-size convergence) — with no controller yet.

Submit by committing your work to your course repo under `week-01/`.
