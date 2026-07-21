# Challenge 2 — Design Q and R for a real specification

LQR's Q and R aren't arbitrary — they encode real engineering limits. Design them from a spec.

1. Take the inverted pendulum with a *real* constraint: the cart track is 1 m long (so |cart position| ≤ 0.5 m) and the motor delivers at most a known force (so |u| ≤ u_max).
2. Use Bryson's rule as a starting point: set each Q diagonal to 1/(max acceptable state)² and R to 1/(max acceptable u)².
3. Simulate a recovery from a realistic disturbance and check whether the cart stays on the track and the motor stays within limits. If not, adjust Q/R and iterate.
4. Document the final Q, R, and the verified constraints (max cart excursion, max force used) from simulation.

**Deliverable:** the constraint-driven Q/R design and simulation evidence that all physical limits are respected. This is LQR as real engineering — respecting the actuator and the human, per the course ethics.
