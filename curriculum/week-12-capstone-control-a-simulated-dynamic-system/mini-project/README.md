# Mini-Project — The Capstone

## Brief

Take one simulated dynamic system from a physical model to a validated, documented, trustworthy control solution — end to end. This is the whole course, proven on a system you chose and can defend.

## Requirements

1. **Framing:** a plant you can model and simulate, a control goal, and a numeric specification (settling, overshoot, steady-state error, disturbance rejection) *with* its operating conditions (disturbances, noise, actuator/state limits, model-error tolerance).
2. **Model:** dynamics derived from physics, simulated and validated (equilibria, energy, integrator sanity — Week 1), with a feasibility analysis (controllability/observability — Week 6).
3. **Controller:** an appropriate, *justified* choice (PID, LQR, observer-based/LQG, or MPC) designed and tuned to meet the spec on the nominal plant, with state estimation if the full state isn't measured, and nonlinear handling if needed.
4. **Honest validation:** performance under disturbances, noise, ±20–30% model error, saturation, and initial conditions you did *not* tune against — a spec-vs-achieved table across scenarios, plus a stress-tested operating envelope and named failure modes.
5. **Stability:** a real argument — closed-loop poles (left half-plane or inside the unit circle), margins where applicable, and the valid region for a nonlinear plant.
6. **Digital check:** discretized and validated against realistic sampling/delay (Week 11), or a clear statement of scope if simulation-only.
7. **Communication:** a reproducible repo (pinned deps, entry points, saved artifacts) and a README + design report leading with results and documenting the envelope and failure modes.

## Definition of done

Someone can clone your repo, follow the README, reproduce your headline result, see the specification met under conditions it wasn't tuned against, read the closed-loop poles that prove stability, and find an honest account of exactly where your controller fails.

## What you're proving

Everything. Twelve weeks ago you asked what a differential equation had to do with a moving thing; now you can take a dynamic system from a physical model, through feasibility, controller design, optimal and predictive control, state estimation, nonlinear handling, and digital implementation, to a validated, documented, trustworthy control solution — and defend every choice in it, including where it breaks. That's a control engineer.
