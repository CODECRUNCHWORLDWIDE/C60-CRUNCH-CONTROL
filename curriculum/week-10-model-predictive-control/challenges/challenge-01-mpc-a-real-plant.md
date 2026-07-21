# Challenge 1 — MPC a plant where constraints truly bind

Pick a plant whose constraints are the whole story and design MPC for it.

1. Model a **two-tank level system**: liquid flows into tank 1, from tank 1 to tank 2, and out — with a pump input constrained (0 ≤ flow ≤ max) and tank levels constrained (0 ≤ level ≤ full, mustn't overflow). Or use a similar constrained plant (a temperature process with a bounded heater, a battery charger with current limits).
2. Design MPC to track a level setpoint while respecting all constraints, including a setpoint change large enough that the pump saturates.
3. Compare against a well-tuned PI controller with anti-windup: show where MPC's constraint-awareness wins (e.g. smoother approach to a limit, no overflow) and, honestly, where PI is nearly as good and far cheaper.
4. Write up when the extra complexity of MPC is justified for this plant.

**Deliverable:** the constrained MPC, the PI comparison, and your justified recommendation. The lesson: MPC is powerful, but its complexity must earn its place against a good PID.
