# Challenge 2 — When does Euler fail?

Forward Euler is the simplest integrator and it breaks in instructive ways. Find its limits empirically.

1. Take an **undamped** mass-spring (`b=0`), which should oscillate forever at constant amplitude (energy conserved).
2. Simulate it with forward Euler at several step sizes. Track total energy (kinetic + potential) over time and plot it. You should see energy *drift* — Euler is not energy-conserving.
3. Implement one better method — either RK4 by hand, or the "semi-implicit Euler" trick (update velocity first, then use the *new* velocity to update position). Show its energy behavior versus forward Euler on the same plot.
4. Write up: for a controls simulation that must run for a long time, why does integrator choice matter, and what would you use?

**Deliverable:** the energy-drift comparison plot and your analysis. Knowing your simulator's failure modes is knowing whether to trust its answer.
