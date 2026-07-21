# Week 6 — Quiz

Ten questions. Answer key below.

**1. A system is controllable if:**

- A. The inputs can drive the state from any point to any other in finite time
- B. It is stable
- C. It has no oscillation
- D. Its output can be measured

**2. The controllability matrix is:**

- A. [C; CA; CA²; …; CAⁿ⁻¹]
- B. [B AB A²B … Aⁿ⁻¹B]
- C. A⁻¹B
- D. det(sI − A)

**3. A system is observable if:**

- A. The full internal state can be reconstructed from the measured outputs
- B. A is invertible
- C. It has full input rank
- D. It can be steered anywhere

**4. The observability matrix is:**

- A. [B AB A²B …]
- B. [C; CA; CA²; …; CAⁿ⁻¹] stacked vertically
- C. CB
- D. the identity

**5. The duality between controllability and observability states that:**

- A. Every system has both or neither
- B. Observability implies controllability
- C. They are unrelated
- D. (A, C) is observable iff (Aᵀ, Cᵀ) is controllable

**6. Controllability is the precondition for:**

- A. Arbitrary pole placement (Week 7)
- B. Numerical integration
- C. Stability of the open loop
- D. Measuring the output

**7. Observability is the precondition for:**

- A. Actuator sizing
- B. State estimation / observer design (Week 8)
- C. Open-loop control
- D. Choosing a sample rate

**8. Stabilizability is the weaker condition that:**

- A. Every unstable mode is controllable (unstable modes can at least be contained)
- B. The system is observable
- C. D is nonzero
- D. All modes are controllable

**9. A common fix for an uncontrollable system is to:**

- A. Lower the sample rate
- B. Increase the gain
- C. Add another actuator (a new column in B)
- D. Remove a sensor

**10. A system with rank(𝒞) = n but a tiny smallest singular value of 𝒞 is:**

- A. Perfectly controllable
- B. Unobservable
- C. Unstable
- D. Technically controllable but weakly so — moving that mode needs impractically large gains

---

## Answer key

1. **A. The inputs can drive the state from any point to any other in finite time** — Controllability is about whether the actuators can steer the full state anywhere.
2. **B. [B AB A²B … Aⁿ⁻¹B]** — Stack B and its repeated products with A horizontally; full row rank n means controllable.
3. **A. The full internal state can be reconstructed from the measured outputs** — Observability is whether the sensors leave enough of a fingerprint to recover the whole state.
4. **B. [C; CA; CA²; …; CAⁿ⁻¹] stacked vertically** — Stack C and its repeated left-products with A vertically; full column rank n means observable.
5. **D. (A, C) is observable iff (Aᵀ, Cᵀ) is controllable** — Observability is exactly controllability of the transposed system — the mirror symmetry of control.
6. **A. Arbitrary pole placement (Week 7)** — You can place the closed-loop poles anywhere only if the system is controllable.
7. **B. State estimation / observer design (Week 8)** — You can only reconstruct state that leaves a trace in the measurements.
8. **A. Every unstable mode is controllable (unstable modes can at least be contained)** — You don't need to shape harmless stable modes; you must be able to control the unstable ones.
9. **C. Add another actuator (a new column in B)** — A new input can give the previously unreachable mode a handle, restoring controllability.
10. **D. Technically controllable but weakly so — moving that mode needs impractically large gains** — Near-uncontrollability means full rank in theory but negligible real control authority over one direction.
