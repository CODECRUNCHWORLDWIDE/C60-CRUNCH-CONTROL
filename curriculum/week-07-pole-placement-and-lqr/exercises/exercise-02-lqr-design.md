# Exercise 2 — Design an LQR controller and tune Q, R

**Goal:** compute the optimal gain and feel the Q/R knobs.

## Tasks

1. For the double integrator, set `Q = diag([1, 1])` and `R = [[1]]`. Solve the Riccati equation with `solve_continuous_are`, form `K = R⁻¹BᵀP`, and simulate.
2. Confirm the closed loop is stable (`eigvals(A − BK)` all negative real parts).
3. **Sweep Q/R:** increase `Q` (or decrease `R`) by 100× and show the response gets faster and `u` larger. Then the reverse. Plot responses and control efforts side by side.
4. Compare your LQR closed-loop poles to where you *manually* placed them in Exercise 1 — where did LQR choose to put them?

## Deliverable

A notebook showing LQR responses for three Q/R ratios with their control efforts, and a note comparing LQR's chosen poles to hand placement. You tuned priorities, and LQR placed the poles.
