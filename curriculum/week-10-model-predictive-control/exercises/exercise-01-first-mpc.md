# Exercise 1 — Build an unconstrained MPC and match LQR

**Goal:** the receding-horizon loop, verified against known LQR.

## Tasks

1. Discretize the double integrator (`x_{k+1} = A_d x_k + B_d u_k`) with a chosen sample time.
2. Formulate the finite-horizon quadratic cost with `Q`, `R`, and a terminal cost `P` (use the LQR `P` from `solve_discrete_are`). Solve it with `cvxpy` (or `scipy.optimize`) *without* constraints.
3. Implement the receding-horizon loop: measure state, solve, apply the first move, advance, repeat. Simulate a regulation to zero from a displaced start.
4. **Verify:** with no constraints and a long horizon, confirm the MPC closed-loop response matches the LQR controller (`u = −Kx`) from Week 7 — they should be nearly identical.

## Deliverable

A notebook where unconstrained MPC reproduces LQR, confirming your receding-horizon machinery is correct before you add the constraints that make MPC special.
