# Week 12 — Quiz

Ten questions — a capstone-readiness check. Answer key below.

**1. The most common capstone failure is:**

- A. Writing too much documentation
- B. Too simple a controller
- C. Scoping the project too big or vague to finish and validate
- D. Using SciPy

**2. Before designing a controller, you should write:**

- A. A numeric specification and the operating conditions (disturbances, noise, limits) it must handle
- B. The README
- C. The observer gains
- D. The final report

**3. A controller that meets its spec only on the single scenario it was tuned on is:**

- A. Ready to ship
- B. Fully validated
- C. Overfit to that scenario, not validated
- D. Provably stable

**4. To prove a linear closed loop is stable, you should show:**

- A. That one simulation settled
- B. The cost is low
- C. The plant is nonlinear
- D. The closed-loop poles are in the left half-plane (or inside the unit circle, if discrete)

**5. Validating on a plant with ±20–30% parameter error tests:**

- A. The sample rate
- B. Robustness to model error, since a real plant is never exactly the design model
- C. The README quality
- D. Observability

**6. Documenting a controller's operating envelope and failure modes is:**

- A. Optional garnish
- B. Only for MPC
- C. A sign of weakness to hide
- D. Essential — a control system with known limits is trustworthy; one with unknown limits is a hazard

**7. Getting a crude end-to-end pipeline running early is valuable because it:**

- A. Wastes time
- B. De-risks the whole project by proving the structure before you perfect any part
- C. Replaces validation
- D. Avoids needing a model

**8. A reproducible capstone repository requires:**

- A. Pinned dependencies, clear entry points, and saved artifacts so others can reproduce your result
- B. Only a single plot
- C. Nothing beyond the code
- D. A screenshot

**9. When choosing between MPC and a well-tuned PID for the capstone, MPC is justified when:**

- A. Hard actuator/state constraints genuinely bind and you have an adequate model and compute
- B. The plant is a simple unconstrained motor
- C. You want the least code
- D. Always

**10. An honestly-analyzed capstone where a simple PID matched the fancy controller is:**

- A. Grounds to fake a better result
- B. A failure to hide
- C. A legitimate, valuable finding worth reporting honestly
- D. Proof the plant is broken

---

## Answer key

1. **C. Scoping the project too big or vague to finish and validate** — Scope for a project you can take all the way to validated and trustworthy, not one that maximizes ambition.
2. **A. A numeric specification and the operating conditions (disturbances, noise, limits) it must handle** — Without a numeric spec and its conditions, you can't know when you're done or what to validate against.
3. **C. Overfit to that scenario, not validated** — Honest validation requires performance on disturbances, noise, and model errors the controller was not tuned against.
4. **D. The closed-loop poles are in the left half-plane (or inside the unit circle, if discrete)** — Pole locations are the proof; a single settling trajectory is evidence, not a stability guarantee.
5. **B. Robustness to model error, since a real plant is never exactly the design model** — Controllers that only work on their nominal model are fragile; real plants always differ from the model.
6. **D. Essential — a control system with known limits is trustworthy; one with unknown limits is a hazard** — Naming where it fails is the most useful, and most ethical, thing you can hand the next engineer.
7. **B. De-risks the whole project by proving the structure before you perfect any part** — A working skeleton confirms the pipeline; you then improve the controller and harden it from a known-good base.
8. **A. Pinned dependencies, clear entry points, and saved artifacts so others can reproduce your result** — Someone else must be able to clone it and regenerate your headline result with minimal friction.
9. **A. Hard actuator/state constraints genuinely bind and you have an adequate model and compute** — MPC earns its complexity where constraints matter; on a simple unconstrained loop, PID is the better, cheaper choice.
10. **C. A legitimate, valuable finding worth reporting honestly** — Discovering the plant didn't need more, and saying so, demonstrates real engineering judgment and honesty.
