# Week 5 — Quiz

Ten questions. Answer key below.

**1. In the state-space form ẋ = Ax + Bu, y = Cx + Du, the matrix A represents:**

- A. How inputs drive the states
- B. The direct input-to-output feedthrough
- C. Which states the sensor measures
- D. The internal dynamics: how states influence each other's rates of change

**2. The matrix C in state-space form specifies:**

- A. The state derivatives
- B. The eigenvalues
- C. Which states (or combinations) the outputs/sensors see
- D. The input coupling

**3. The poles of a state-space system are:**

- A. The eigenvalues of A
- B. The rank of D
- C. The entries of C
- D. The eigenvalues of B

**4. A state-space system ẋ = Ax is stable if and only if:**

- A. B has full rank
- B. Every eigenvalue of A has a negative real part
- C. A is symmetric
- D. D is zero

**5. Compared to transfer functions, state space handles multi-input/multi-output systems by:**

- A. Simply widening B (more columns) and C (more rows); the method is unchanged
- B. Only working for SISO
- C. Requiring a separate transfer function per pair
- D. Ignoring the coupling

**6. An eigenvalue λ of A with eigenvector v corresponds to a natural mode that evolves as:**

- A. λ·t
- B. sin(λ) only
- C. a constant
- D. e^(λt) along the direction v

**7. Two different (A, B, C, D) realizations related by a coordinate transform x = Tz have:**

- A. The same eigenvalues and the same input-output behavior
- B. Different transfer functions
- C. Different eigenvalues and different behavior
- D. No relationship

**8. The double integrator ẍ = u in state-space form has poles:**

- A. One unstable, one stable
- B. Complex with large imaginary parts
- C. Both at the origin (marginally stable)
- D. Both in the left half-plane

**9. The matrix exponential expm(A·t) applied to x0 gives:**

- A. An approximation only
- B. The eigenvalues of A
- C. The exact unforced state at time t
- D. The transfer function

**10. Linearizing the pendulum around the upright (inverted) equilibrium yields an A with:**

- A. All negative eigenvalues (stable)
- B. Zero eigenvalues
- C. Purely imaginary eigenvalues
- D. A positive real eigenvalue (unstable)

---

## Answer key

1. **D. The internal dynamics: how states influence each other's rates of change** — A is the system matrix encoding the coupling of the states — the internal dynamics.
2. **C. Which states (or combinations) the outputs/sensors see** — y = Cx + Du, so C maps the internal state to what you actually measure.
3. **A. The eigenvalues of A** — Poles are the roots of det(sI − A) = 0, which are exactly the eigenvalues of A.
4. **B. Every eigenvalue of A has a negative real part** — Each eigenvalue λ contributes e^(λt); stability needs all real parts negative.
5. **A. Simply widening B (more columns) and C (more rows); the method is unchanged** — MIMO just changes matrix sizes, not the method — the key scalability advantage over transfer-function matrices.
6. **D. e^(λt) along the direction v** — Along an eigenvector, the dynamics reduce to ẋ = λx, whose solution is e^(λt).
7. **A. The same eigenvalues and the same input-output behavior** — A coordinate change gives A' = T⁻¹AT, which preserves eigenvalues and the transfer function.
8. **C. Both at the origin (marginally stable)** — Its A matrix has both eigenvalues at zero — no restoring force or damping, so it's marginally stable.
9. **C. The exact unforced state at time t** — For linear systems the unforced solution is exactly x(t) = e^(At)·x(0).
10. **D. A positive real eigenvalue (unstable)** — The inverted pendulum is unstable; linearization reveals a positive eigenvalue, meaning a growing mode.
