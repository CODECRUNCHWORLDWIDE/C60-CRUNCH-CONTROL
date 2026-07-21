# Lecture 2 — Lyapunov stability: proving it without solving it

Linearization tells you about stability *near* an equilibrium. To prove stability over a *large* region — or for a system whose linearization is inconclusive — you need **Lyapunov's method**, which proves stability without ever solving the differential equations. It's one of the most powerful ideas in all of control.

## The energy intuition

Think of a ball in a bowl. It has energy (height + motion); friction dissipates it; so the energy only decreases, and the ball must settle at the bottom. You concluded the ball is stable *without solving its trajectory* — just by noting its energy always decreases toward a minimum. Lyapunov's method generalizes exactly this: find a scalar "energy-like" function that only decreases, and stability follows.

## The Lyapunov function

A **Lyapunov function** `V(x)` is a scalar function of the state that behaves like energy:
1. `V(x) > 0` everywhere except `V(0) = 0` at the equilibrium — a bowl with its bottom at the equilibrium (positive definite).
2. Its rate of change along the system's trajectories, `V̇(x)`, is `≤ 0` — the energy never increases.

If such a `V` exists, the equilibrium is **stable**. If `V̇ < 0` strictly (energy always *strictly* decreases), it's **asymptotically stable** — trajectories actually converge to the equilibrium.

```mermaid
flowchart TD
  A["Pick candidate V of x"] --> B{"Is V positive definite"}
  B -- No --> F["Try a different V"]
  B -- Yes --> C{"Is V dot non positive"}
  C -- No --> F
  C -- Yes --> D{"Is V dot strictly negative"}
  D -- No --> E["Stable"]
  D -- Yes --> G["Asymptotically stable"]
```
*Checking a candidate Lyapunov function: positive definite V plus non-positive V dot certifies stability, strict negativity upgrades it to asymptotic stability.*

## Computing V̇ without solving

The key trick: you get `V̇` by the chain rule, using the *dynamics*, never the solution:

```
V̇ = (∂V/∂x) · ẋ = (∂V/∂x) · f(x, u)
```

You substitute `f` (which you know) for `ẋ`. So `V̇` is a function of `x` you can evaluate and check the sign of — no trajectory required. That's the magic: stability from the equations alone.

## Example: the damped pendulum

Use total mechanical energy as `V`: `V = ½mℓ²θ̇² + mgℓ(1 − cos θ)` (kinetic + potential, zero at the bottom). Compute `V̇` using the pendulum's dynamics and the damping term makes it `V̇ = −b·θ̇² ≤ 0` — energy strictly decreases whenever the pendulum moves. So the hanging equilibrium is asymptotically stable, proven for *all* angles, not just small ones. Linearization could never give you that global reach.

## Finding V is the hard part

Lyapunov's method is powerful but not automatic: there's no general recipe for *finding* a `V`. For mechanical systems, physical energy is the natural first guess. For others, a quadratic form `V = xᵀPx` (with `P` positive definite) is standard — and for linear systems, `P` comes from solving the **Lyapunov equation** `AᵀP + PA = −Q`, which is guaranteed solvable exactly when `A` is stable. So even the linear stability you already know is a special case of Lyapunov.

```python
from scipy.linalg import solve_lyapunov
P = solve_lyapunov(A.T, -Q)      # V = xᵀPx proves stability if P is positive definite
```

## Why it matters for control

Lyapunov isn't just analysis — it's a *design* tool. You can design a controller by choosing `u` to *make* `V̇` negative (control-Lyapunov functions), guaranteeing stability by construction. This underlies much of modern nonlinear and adaptive control. For this course, the key skill is using a Lyapunov function to *certify* stability over a region your linearization can't reach.

**Takeaway:** a Lyapunov function V is an energy-like scalar that's positive and whose rate V̇ = (∂V/∂x)·f is non-positive along trajectories — proving stability without solving the equations. Physical energy is the natural first candidate; for linear systems V = xᵀPx from the Lyapunov equation. It certifies stability where linearization can't reach.
