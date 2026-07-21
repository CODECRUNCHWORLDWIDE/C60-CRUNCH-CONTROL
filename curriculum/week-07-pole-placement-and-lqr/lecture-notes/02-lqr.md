# Lecture 2 — The Linear Quadratic Regulator

LQR replaces "where should the poles go?" with "what do you care about?" You specify a cost that trades state error against control effort, and LQR computes the gain `K` that minimizes it — optimally placing the poles for you. It is the most important controller-design tool in this course.

## The cost function

LQR minimizes, over all future time, a **quadratic cost**:

```
J = ∫ ( xᵀQx  +  uᵀRu ) dt
```

- `xᵀQx` penalizes **state error** — being away from zero. `Q` (n×n, positive semi-definite) weights *which* states matter and how much.
- `uᵀRu` penalizes **control effort** — using the actuator. `R` (m×m, positive definite) weights how costly action is.

You're telling the controller: "keep the state small, but don't spend unlimited effort doing it." The ratio of `Q` to `R` sets the balance.

## The knobs: Q and R

- **Large Q (relative to R):** state error is expensive, so the controller works hard — fast, aggressive response, large `u`.
- **Large R:** control is expensive, so the controller is gentle — slow, smooth response, small `u`.
- **Q diagonal entries:** how much you care about *each* state. Penalize the pendulum angle heavily and the cart position lightly if balancing matters more than centering.

A common starting point (Bryson's rule) sets each diagonal weight to `1/(max acceptable value)²`, so each term is normalized by what you consider a large deviation.

## The solution: the Riccati equation

The optimal gain is `K = R⁻¹BᵀP`, where `P` solves the **continuous-time algebraic Riccati equation**:

```
AᵀP + PA − PBR⁻¹BᵀP + Q = 0
```

You do not solve this by hand — it's a matrix quadratic. SciPy solves it:

```python
from scipy.linalg import solve_continuous_are
P = solve_continuous_are(A, B, Q, R)
K = np.linalg.inv(R) @ B.T @ P
# closed loop:
poles = np.linalg.eigvals(A - B @ K)     # LQR placed these optimally
```

Four lines and you have an optimal, stabilizing controller. LQR *guarantees* the closed loop is stable (for a stabilizable system) — a property pole placement doesn't give you for free.

```mermaid
flowchart LR
  A["System A and B"] --> C["Solve Riccati equation"]
  Q["Weights Q and R"] --> C
  C --> P["Solution P"]
  P --> K["Gain K equals R inverse times B transpose times P"]
  K --> CL["Closed-loop poles of A minus BK"]
```
*From system model and cost weights, through the Riccati solve, to the optimal gain and the poles it produces.*

## Why LQR is so loved

- **It scales:** the same four lines work for 2 states or 200. No hand-placing poles.
- **It's principled:** you tune *meaningful* quantities (how much do I care about this state vs. this effort?), not abstract pole locations.
- **It's robust:** LQR controllers have famously good stability margins (guaranteed gain and phase margins in the classic single-input case).
- **It's optimal:** by construction, no linear controller does better on *your* cost.

## What LQR needs from you

Honesty about the trade. `Q` and `R` encode your real priorities and your real actuator limits. Setting `R` too small tells LQR the actuator is free, and it'll design a controller that commands impossible efforts. The design skill is choosing `Q` and `R` that reflect the *actual* system — then verifying `max|u|` stays within the actuator's limits.

**Takeaway:** LQR minimizes ∫(xᵀQx + uᵀRu)dt, computing the optimal gain K = R⁻¹BᵀP via the Riccati equation. Q weights state error, R weights control effort — you tune priorities, not poles. It scales, guarantees stability, and is optimal for your cost. Choose Q and R to reflect the real system.
