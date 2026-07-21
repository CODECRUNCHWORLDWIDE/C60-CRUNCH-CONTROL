# Exercise 3 — Stabilize the inverted pendulum

**Goal:** control an unstable plant — the classic hard problem.

## Tasks

1. Take the inverted-pendulum-on-a-cart linearized about the upright equilibrium (4 states: cart position, cart velocity, pole angle, pole angular velocity). Confirm it's **unstable** (a positive eigenvalue) and **controllable**.
2. Design an LQR controller to balance it. Choose `Q` penalizing the pole angle heavily (falling over is worst) and the cart position lightly; choose `R` reflecting motor effort.
3. Simulate the *linear* closed loop from a small initial tilt and show the pole returns upright.
4. Then simulate the controller on the *full nonlinear* pendulum from a small tilt and show it still balances (within the linear region). Find roughly how large an initial tilt it can recover from before the linear controller fails.

## Deliverable

A notebook that balances the inverted pendulum with LQR, on both the linear and nonlinear models, and reports the recovery envelope. Stabilizing an unstable plant is the payoff of seven weeks.
