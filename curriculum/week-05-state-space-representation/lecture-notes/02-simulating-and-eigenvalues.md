# Lecture 2 — Simulating state space, and poles as eigenvalues

With the system in matrix form, simulation is matrix arithmetic and stability analysis is an eigenvalue computation. This lecture connects the linear algebra you know to the control behavior you learned in Week 4.

## Simulating by matrix integration

The state equation `ẋ = Ax + Bu` plugs straight into the integrator from Week 1 — the derivative function is now a matrix-vector product:

```python
def deriv(x, u):
    return A @ x + B @ u          # matrix form of the dynamics

# forward Euler, unchanged from Week 1
x = x + dt * deriv(x, u)
```

Nothing conceptually new — but it now works for *any* number of states, because `A @ x` handles all the coupling automatically. Simulate the spring this way and you get the identical trajectory to Week 1, now in a form that scales.

## The big result: poles = eigenvalues of A

For the transfer function, poles were the denominator roots. In state space, the poles are the **eigenvalues of A**. This is not a coincidence — it's the same numbers by two routes. The eigenvalues of `A` are the roots of `det(sI − A) = 0`, which *is* the characteristic polynomial.

```python
poles = np.linalg.eigvals(A)      # same numbers np.roots gave from the denominator
```

For our spring, `eig(A)` returns `−0.2 ± 1.4j` — exactly the transfer-function poles from Week 4. The eigenvalues carry the same meaning: negative real part = stable, imaginary part = oscillation.

## The stability rule, restated

**A linear state-space system ẋ = Ax is stable if and only if every eigenvalue of A has a negative real part.** This is the single most-used fact in the rest of the course. Whenever you design a controller, you'll form the closed-loop `A` matrix and check its eigenvalues.

```mermaid
flowchart TD
  A["Compute eigenvalues of A"] --> B{"Do all eigenvalues have negative real part"}
  B -->|Yes| C["System is stable"]
  B -->|No| D["System is unstable or marginal"]
```
*Deciding stability from the eigenvalues of A.*

## Why eigenvalues *are* the modes

An eigenvalue `λ` with eigenvector `v` means `A·v = λ·v`: along direction `v`, the dynamics act like the scalar equation `ẋ = λx`, whose solution is `e^(λt)`. So each eigenvalue is a **mode** of the system — a natural motion that evolves as `e^(λt)`. The full response is a blend of these modes. Complex eigenvalues come in pairs and blend into a decaying oscillation. This is *why* eigenvalues govern behavior: they are the system's natural motions.

## The matrix exponential (the exact solution)

For a linear system with constant input, there's an exact solution: `x(t) = e^(At)·x(0)` (plus an input term). The **matrix exponential** `e^(At)` propagates the state forward exactly — no numerical integration error. SciPy computes it with `scipy.linalg.expm`. You don't need it constantly, but it's the reason linear systems are so analyzable: their future is a closed-form function of `A`.

```python
from scipy.linalg import expm
x_t = expm(A * t) @ x0            # exact state at time t (unforced)
```

**Takeaway:** simulate state space with `A @ x + B @ u`; it scales to any size. The poles are `eigvals(A)` — the same numbers as the transfer-function poles, carrying the same meaning. Stable ⇔ all eigenvalues have negative real parts. Eigenvalues are the system's natural modes, each evolving as e^(λt).
