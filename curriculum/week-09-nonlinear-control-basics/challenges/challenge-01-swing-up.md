# Challenge 1 — Swing up the pendulum with energy control

Balancing an inverted pendulum (Week 7) assumes it starts near upright. Getting it *there* from hanging down is a genuinely nonlinear problem.

1. Design an **energy-based swing-up** controller: pump energy into the pendulum (drive it with the sign of `θ̇·cos(θ)`) until its total energy matches the energy of the upright equilibrium.
2. Then **switch** to your Week-7 linear balancer once the pendulum is near upright (within the linear region you characterized).
3. Simulate the full maneuver: hanging → swinging up → caught and balanced. Tune the switch condition so the handoff is smooth.
4. Write up: why can't a single linear controller do this, and what makes the swing-up fundamentally nonlinear?

**Deliverable:** the two-phase swing-up-and-balance controller working in simulation, plus your analysis. This is a classic benchmark and a beautiful example of combining nonlinear and linear control.
