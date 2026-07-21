# Mini-Project — Constrained MPC That Respects Real Limits

## Brief

Build a model predictive controller for a plant whose actuator and state limits actually matter, and prove it does what no controller before it in this course could: plan optimally *around hard constraints*. This is the most capable controller you'll build.

## Requirements

1. **Plant and discretization:** a constrained plant (double integrator with a track limit, a two-tank level system, or a bounded-heater thermal process), discretized to `x_{k+1} = A_d x_k + B_d u_k`.
2. **Receding-horizon MPC:** the finite-horizon quadratic cost (with an LQR terminal cost), solved as a QP each step with `cvxpy` or equivalent, applying only the first move and re-solving with fresh state.
3. **LQR verification:** with constraints off and a long horizon, confirm your MPC matches the Week-7 LQR response — proving the machinery is correct.
4. **Constraints:** impose input limits (`|u| ≤ u_max`) and state limits (a track or overflow bound). Demonstrate MPC respecting them where clipped LQR overshoots or violates them.
5. **Trade-offs:** show the horizon trade-off (a too-short horizon misbehaving, a long one costlier to solve — time it), and handle an infeasible situation with soft state constraints.
6. **Write-up:** state clearly when MPC is worth its cost for this plant versus a well-tuned PID with anti-windup.

## Stretch

- Add a constant unmeasured disturbance and augment the MPC to reject it with zero steady-state error (Challenge 2).
- Warm-start the QP with the previous shifted solution and measure the speedup.

## What you're proving

You can build the industry's most capable controller: one that predicts, optimizes, and — crucially — plans around the hard actuator and state limits that every real system has. You understand its trade-offs (horizon, feasibility, stability, compute) and, importantly, when *not* to reach for it. This is control that respects the actuator and the human, exactly as the course ethics demand.
