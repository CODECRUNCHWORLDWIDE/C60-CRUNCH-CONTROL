# Week 7 — Quiz

Ten questions. Answer key below.

**1. Full-state feedback uses the control law:**

- A. u = −Ky
- B. u = K∫e dt
- C. u = −Kx, feeding back all states each with its own gain
- D. u = Kx

**2. With u = −Kx, the closed-loop system matrix is:**

- A. A − BK, whose eigenvalues are the closed-loop poles
- B. A − K
- C. A + BK
- D. AK

**3. Arbitrary pole placement with u = −Kx is possible if and only if:**

- A. R is large
- B. The output is measured
- C. The system is controllable
- D. The system is stable

**4. The LQR cost function J = ∫(xᵀQx + uᵀRu)dt trades off:**

- A. Speed vs. accuracy
- B. Poles vs. zeros
- C. State error (via Q) against control effort (via R)
- D. Time vs. frequency

**5. Increasing R relative to Q in LQR produces a controller that is:**

- A. More aggressive with larger control effort
- B. Identical
- C. Unstable
- D. Gentler, using less control effort, with a slower response

**6. The optimal LQR gain is K = R⁻¹BᵀP, where P solves:**

- A. The Lyapunov equation
- B. det(sI − A) = 0
- C. The algebraic Riccati equation AᵀP + PA − PBR⁻¹BᵀP + Q = 0
- D. the observability equation

**7. A key guarantee LQR provides that hand pole placement does not is:**

- A. Zero steady-state error automatically
- B. Zero control effort
- C. No need for a model
- D. A stable closed loop (for a stabilizable system) plus good margins

**8. To make full-state feedback track a nonzero reference, you add:**

- A. A feedforward term (u_ref or a reference gain N)
- B. A second sensor
- C. Measurement noise
- D. More gain

**9. To achieve zero steady-state tracking error despite model error or a constant disturbance, you:**

- A. Augment the state with the integral of the tracking error and design on the augmented system (LQI)
- B. Use open-loop control
- C. Increase R
- D. Remove the integral

**10. The main advantage of LQR over hand pole placement on a high-dimensional system is:**

- A. It ignores control effort
- B. It is always faster
- C. It scales — you tune meaningful weights Q, R instead of guessing many interacting pole locations
- D. It needs no matrices

---

## Answer key

1. **C. u = −Kx, feeding back all states each with its own gain** — Every state is fed back through the gain row K; the minus sign makes it restoring.
2. **A. A − BK, whose eigenvalues are the closed-loop poles** — Substituting the control law gives ẋ = (A − BK)x, so K sets the closed-loop eigenvalues.
3. **C. The system is controllable** — Controllability (Week 6) is exactly the condition for placing the closed-loop poles anywhere.
4. **C. State error (via Q) against control effort (via R)** — Q penalizes deviation of the state; R penalizes actuator use; their ratio sets the balance.
5. **D. Gentler, using less control effort, with a slower response** — A larger R makes control expensive, so LQR spends less effort and responds more slowly.
6. **C. The algebraic Riccati equation AᵀP + PA − PBR⁻¹BᵀP + Q = 0** — The continuous-time algebraic Riccati equation yields the P that defines the optimal gain.
7. **D. A stable closed loop (for a stabilizable system) plus good margins** — LQR is guaranteed-stabilizing with famously good gain/phase margins; arbitrary pole placement offers no such guarantee.
8. **A. A feedforward term (u_ref or a reference gain N)** — Pure u = −Kx regulates to zero; a feedforward/reference-gain term shifts the setpoint to the desired value.
9. **A. Augment the state with the integral of the tracking error and design on the augmented system (LQI)** — Integral action in the augmented state drives the steady-state error to exactly zero, like PID's I term.
10. **C. It scales — you tune meaningful weights Q, R instead of guessing many interacting pole locations** — For many states, choosing all pole locations by hand is guesswork; LQR turns it into weighting your real priorities.
