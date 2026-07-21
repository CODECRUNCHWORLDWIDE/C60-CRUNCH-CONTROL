# Mini-Project — Nonlinear Control of the Pendulum, Beyond the Linear Region

## Brief

Take a genuinely nonlinear plant beyond where linear tools alone can reach. You'll analyze it honestly (equilibria, linearization region, Lyapunov certificate) and then control it globally with a nonlinear method — the transition from textbook to real-world control.

## Requirements

1. **Equilibrium analysis:** find the pendulum's equilibria, compute the Jacobian at each, and classify stability (down stable, up unstable), confirming numerically.
2. **Region of validity:** quantify how far from the down equilibrium the linearization stays accurate (e.g. within 10% up to some angle), and state it honestly.
3. **Lyapunov certificate:** use mechanical energy as a Lyapunov function to prove the down equilibrium is asymptotically stable for *all* angles, and verify with large-angle simulations.
4. **Nonlinear control — choose one:**
   - **Feedback linearization:** cancel the `sin(θ)` term to command the pendulum to arbitrary angles (including inverted) from any start; or
   - **Swing-up + balance:** energy-based swing-up handed off to your Week-7 linear balancer near upright.
5. **Honest limits:** demonstrate how a 30% model error in the canceled term, and an actuator saturation, degrade or break your nonlinear controller — and state the operating envelope.

## Stretch

- Do *both* nonlinear controllers and compare their robustness to model error.
- Analyze the Van der Pol limit cycle (Challenge 2) as a second nonlinear system.

## What you're proving

You can handle systems where superposition fails: linearize and reuse your linear toolkit within a stated region, certify stability globally with Lyapunov theory, and reach beyond the linear region with feedback linearization or swing-up — while being honest about where your model-hungry nonlinear controller breaks. This is the judgment real nonlinear systems demand.
