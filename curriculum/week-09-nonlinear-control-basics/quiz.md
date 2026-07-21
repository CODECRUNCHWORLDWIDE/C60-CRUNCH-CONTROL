# Week 9 — Quiz

Ten questions. Answer key below.

**1. An equilibrium of a nonlinear system ẋ = f(x, u) is a point where:**

- A. the Jacobian is zero
- B. f(x*, u*) = 0, so the state stops changing
- C. f is maximized
- D. the input is largest

**2. Linearizing a nonlinear system about an equilibrium uses:**

- A. The transfer function directly
- B. The observability matrix
- C. The Riccati equation
- D. The Jacobian matrices A = ∂f/∂x and B = ∂f/∂u at that point

**3. The linearization of a system is valid:**

- A. Only in a finite neighborhood of the operating point
- B. Only for one input
- C. Only for stable systems
- D. Globally, everywhere

**4. A Lyapunov function V(x) proves stability by being:**

- A. Positive definite with a non-positive rate V̇ ≤ 0 along trajectories
- B. The transfer function
- C. Negative everywhere
- D. Equal to the input

**5. The rate V̇ along trajectories is computed as:**

- A. V squared
- B. the eigenvalues of A
- C. (∂V/∂x)·f(x, u), substituting the dynamics for ẋ
- D. The integral of V

**6. The great advantage of Lyapunov's method over linearization is that it can:**

- A. Prove stability over a large (even global) region, not just locally
- B. Compute the transfer function
- C. Be automated for any system
- D. Avoid needing a model

**7. Feedback linearization controls a nonlinear system by:**

- A. Ignoring the nonlinearity
- B. Adding measurement noise
- C. Placing observer poles
- D. Choosing u to cancel the known nonlinearity, leaving a linear system to control

**8. A key limitation of feedback linearization is that it:**

- A. Needs no model
- B. Only works for linear systems
- C. Requires an accurate model of the nonlinearity and can demand large control effort
- D. Cannot use LQR afterward

**9. Gain scheduling handles nonlinearity by:**

- A. Using one controller everywhere
- B. Avoiding feedback
- C. Canceling all nonlinearity exactly
- D. Designing linear controllers at several operating points and switching/blending between them

**10. A limit cycle is:**

- A. A type of pole
- B. A self-sustained isolated oscillation with no linear analog
- C. A stable equilibrium point
- D. A measurement error

---

## Answer key

1. **B. f(x*, u*) = 0, so the state stops changing** — At an equilibrium ẋ = 0, so the system rests there; nonlinear systems can have several.
2. **D. The Jacobian matrices A = ∂f/∂x and B = ∂f/∂u at that point** — The tangent approximation's state and input matrices are the Jacobians evaluated at the operating point.
3. **A. Only in a finite neighborhood of the operating point** — It's a tangent approximation; it degrades as the state moves away from the equilibrium, so its region must be respected.
4. **A. Positive definite with a non-positive rate V̇ ≤ 0 along trajectories** — An energy-like V that is positive and only decreases certifies the equilibrium is stable without solving the equations.
5. **C. (∂V/∂x)·f(x, u), substituting the dynamics for ẋ** — By the chain rule V̇ = (∂V/∂x)·ẋ, and you substitute the known f — no trajectory solution needed.
6. **A. Prove stability over a large (even global) region, not just locally** — A valid Lyapunov function certifies stability wherever its conditions hold, reaching far beyond the linear neighborhood.
7. **D. Choosing u to cancel the known nonlinearity, leaving a linear system to control** — With u = −φ + v the known nonlinearity φ cancels, exposing linear dynamics (e.g. a double integrator).
8. **C. Requires an accurate model of the nonlinearity and can demand large control effort** — It cancels φ with −φ, so model error leaves residual nonlinearity, and strong nonlinearities need large, possibly saturating effort.
9. **D. Designing linear controllers at several operating points and switching/blending between them** — It's the pragmatic middle ground: multiple local linear designs selected by the current operating condition.
10. **B. A self-sustained isolated oscillation with no linear analog** — Limit cycles are fixed-amplitude oscillations that nearby trajectories converge to — a purely nonlinear phenomenon.
