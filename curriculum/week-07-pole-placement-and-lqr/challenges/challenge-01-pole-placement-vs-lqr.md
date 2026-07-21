# Challenge 1 — Pole placement vs. LQR, head to head

Two ways to design the same controller — compare them honestly.

1. For the inverted pendulum (or another 4-state plant), design a controller *both* ways: (a) pole placement at hand-chosen locations, (b) LQR with Q/R you choose.
2. Tune the LQR Q/R until its closed-loop poles roughly match your hand-placed ones. Is it easy or hard to hit specific poles by tuning Q/R?
3. Compare the two controllers on: response speed, overshoot, control effort, and robustness (perturb the plant parameters 20% and see which degrades more).
4. Write up: when would you reach for pole placement, and when for LQR? (Consider: number of states, whether you have specific pole targets, whether you care about optimality and margins.)

**Deliverable:** the two designs, the comparison across four criteria, and your recommendation. Both are tools; knowing when each fits is the judgment.
