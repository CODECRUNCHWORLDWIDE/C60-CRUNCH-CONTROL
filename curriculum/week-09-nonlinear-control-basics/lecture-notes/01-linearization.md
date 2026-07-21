# Lecture 1 — Equilibria, Jacobians, and linearization

Nonlinear systems `ẋ = f(x, u)` don't obey superposition, so transfer functions and eigenvalue-of-A analysis don't directly apply. The workhorse fix: near a chosen operating point, approximate `f` by its tangent — a linear system — and reuse everything from Weeks 4–8. It's the single most-used technique in practical nonlinear control.

## Equilibria: where the system rests

An **equilibrium** is a state where the system stops moving: `f(x*, u*) = 0`, so `ẋ = 0`. The pendulum has two: hanging down (`θ = 0`) and balanced up (`θ = π`). Finding equilibria is step one — they're the candidate operating points, and a nonlinear system can have *several* (unlike a linear system's single one), which is itself a purely nonlinear phenomenon.

## Linearizing: the Jacobian

Near an equilibrium, write the state as `x = x* + δx` (a small deviation) and Taylor-expand `f`, keeping only the linear term. The result is a linear system in the deviation:

```
δẋ ≈ A·δx + B·δu
```

where `A` and `B` are the **Jacobian matrices** — the partial derivatives of `f` evaluated at the equilibrium:

```
A = ∂f/∂x |(x*, u*)          B = ∂f/∂u |(x*, u*)
```

Each entry `Aᵢⱼ = ∂fᵢ/∂xⱼ` is how the i-th state's rate responds to the j-th state, at the operating point. This `A` is exactly the state matrix you've used all course — now obtained by differentiation instead of read off a linear equation.

## Example: the pendulum

For `θ̈ = −(g/ℓ)sin(θ) − (b/mℓ²)θ̇`, linearizing about `θ = 0` uses `sin(θ) ≈ θ`, giving a stable `A` (both eigenvalues left-half-plane — the pendulum settles hanging down). About `θ = π`, `sin` linearizes to `−δθ`, flipping a sign and giving a **positive** eigenvalue — the inverted equilibrium is unstable, exactly as you found in Week 5.

```python
import numpy as np
def jacobian(f, x_eq, u_eq, eps=1e-6):
    n = len(x_eq)
    A = np.zeros((n, n))
    f0 = f(x_eq, u_eq)
    for j in range(n):
        dx = np.zeros(n); dx[j] = eps
        A[:, j] = (f(x_eq + dx, u_eq) - f0) / eps   # numerical partial derivative
    return A
```

## The crucial caveat: it's only local

Linearization is valid **only near the operating point**. The pendulum linearization about upright works for small tilts and fails once the angle is large (`sin(θ) ≠ θ`). The **region of validity** is a real, finite neighborhood you must respect — the Week-7 balancer only catches the pendulum from small initial tilts. Part of honest nonlinear control is *knowing and stating* that region, not pretending the linear controller works globally.

## The workflow

For most practical nonlinear control: (1) find the equilibrium you want to operate at, (2) linearize with the Jacobian, (3) design a linear controller (LQR, pole placement, PID) on the linearization, (4) *validate on the full nonlinear model* and characterize the region where it works. Steps 1–3 are Weeks 4–8; step 4 is the honesty this week adds.

```mermaid
flowchart TD
  A["Find equilibrium f equals 0"] --> B["Linearize with Jacobian A"]
  B --> C["Design linear controller LQR pole placement or PID"]
  C --> D["Validate on full nonlinear model"]
  D --> E["Identify region of validity"]
```
*The four-step workflow for controlling a nonlinear system via its linearization.*

**Takeaway:** find equilibria (f = 0), linearize with the Jacobian A = ∂f/∂x, and reuse all your linear tools — but only locally. The linearization is a tangent, valid in a finite neighborhood you must identify and respect. Always validate on the full nonlinear system.
