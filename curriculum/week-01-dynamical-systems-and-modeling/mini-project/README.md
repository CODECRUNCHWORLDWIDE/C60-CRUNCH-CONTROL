# Mini-Project — A Trustworthy Mass-Spring-Damper Simulator

## Brief

Build a small, honest simulator for the mass-spring-damper — the plant you will control for much of this course — and prove it behaves the way physics says. No feedback yet; this is about earning trust in your model and your integrator.

## Requirements

1. **Model:** implement `deriv(x, u)` for `m·ẍ = u − b·ẋ − k·x` in two-state form (`position`, `velocity`). Pick physical parameters (e.g. `m=1, b=0.4, k=2`).
2. **Two integrators:** a hand-written forward-Euler loop and a `solve_ivp` call. Simulate the system released from `x=1` at rest with `u=0` for long enough to settle.
3. **Plots:** position vs. time and velocity vs. time, with Euler and `solve_ivp` overlaid so any discrepancy is visible.
4. **Sanity checks:** (a) with `u=0` the system settles at `x=0`; (b) total mechanical energy is non-increasing with damping; (c) halving `dt` in Euler changes the trajectory negligibly (convergence).
5. **Write-up:** a short markdown cell stating the natural frequency and whether the system is under-, over-, or critically damped, and how you can tell from the plot.

## Stretch

- Add a constant force `u` and show the new equilibrium shifts to `x = u/k`. Derive that and confirm it in simulation.
- Replace the linear spring with a nonlinear one (`−k·x³`) and observe how the response changes.

## What you're proving

You can turn physics into a simulated plant you *trust*. Every controller you build for the next eleven weeks acts on a model like this one — and because you validated this one against physics, you'll never confuse a simulator artifact for a control result.
