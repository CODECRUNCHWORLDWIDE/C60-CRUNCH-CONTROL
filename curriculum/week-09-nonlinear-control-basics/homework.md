# Week 9 — Homework

Nonlinearity is where real systems live. Solidify these tools before we add constraints with MPC next week.

## Tasks

- Derive the Jacobian A for the pendulum at both equilibria by hand and confirm the sign flip that makes the inverted one unstable.
- Explain in writing, with the ball-in-a-bowl picture, how a Lyapunov function proves stability without solving the dynamics.
- Extend your nonlinear mini-project to compare feedback linearization against a plain linearized LQR controller as the operating angle grows.
- Read the linearization/Lyapunov sections of a nonlinear-control primer (resources) and write three sentences on when to reach past linearization.

## Definition of done

A committed notebook that: finds and classifies the pendulum's equilibria via the Jacobian; characterizes the region where linearization holds; certifies stability of the down equilibrium with a Lyapunov function (V̇ ≤ 0, valid globally); and controls the pendulum beyond the linear region using either feedback linearization to command arbitrary angles or an energy-based swing-up handed off to a linear balancer — with the model-error and saturation limits documented.

Submit by committing your work to your course repo under `week-09/`.
