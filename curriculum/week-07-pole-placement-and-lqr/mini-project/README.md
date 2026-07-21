# Mini-Project — Balance an Inverted Pendulum, Two Ways

## Brief

Stabilize the canonical unstable plant — an inverted pendulum on a cart — with full-state feedback, designed two ways, and make it track a cart-position reference with zero steady-state error. This is the capstone of the modern-control core (Weeks 5–7).

## Requirements

1. **Analysis:** confirm the linearized inverted pendulum is unstable (positive eigenvalue) and controllable (Week 6 test) — the preconditions.
2. **Pole placement:** design `u = −Kx` placing the closed-loop poles at deliberately chosen locations (justify them with ζ/ωn reasoning). Verify eigenvalues and simulate a recovery.
3. **LQR:** design an LQR controller with `Q` and `R` chosen to reflect real priorities (angle matters most) and limits (motor effort). Solve the Riccati equation, verify stability, simulate.
4. **Comparison:** compare the two controllers on response, effort, and robustness to a 20% parameter error.
5. **Tracking + integral:** extend the LQR design to track a commanded cart position, with integral action (LQI) giving zero steady-state error under a constant disturbance.
6. **Nonlinear validation:** run the final controller on the *full nonlinear* pendulum and report the recovery envelope (largest tilt it can catch) and that physical constraints (track length, force limit) are respected.

## Stretch

- Design Q and R from Bryson's rule against real track-length and motor-force limits (Challenge 2).
- Add a swing-up phase (energy control) to raise the pendulum from hanging before the linear balancer catches it — a taste of Week 9's nonlinear control.

## What you're proving

You can take an unstable, multi-state plant from "can I even control this?" (controllability) through optimal design (LQR) to a tracking controller that works on the true nonlinear system within a documented envelope — and choose deliberately between pole placement and LQR. This is modern control, end to end.
