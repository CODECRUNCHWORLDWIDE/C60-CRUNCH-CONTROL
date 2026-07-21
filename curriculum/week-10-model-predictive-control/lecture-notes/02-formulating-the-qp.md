# Lecture 2 — Formulating and solving the MPC optimization

To build MPC you turn the receding-horizon idea into a concrete optimization problem the computer solves each step. For a linear plant with a quadratic cost and linear constraints, that problem is a **quadratic program (QP)** — a well-understood, fast-to-solve class. This lecture builds it.

## Predicting the horizon

Start from the discrete-time model `x_{k+1} = A x_k + B u_k`. Given the current state `x₀` and a sequence of inputs, the future states are determined by rolling the model forward:

```
x₁ = A x₀ + B u₀
x₂ = A x₁ + B u₁ = A² x₀ + AB u₀ + B u₁
...
```

Every future state is a linear function of `x₀` and the input sequence. You can stack these into matrices so the whole predicted state trajectory is one matrix expression in the decision variables (the inputs) — but for a first implementation, it's clearest to keep the states and inputs as explicit variables and let the optimizer enforce the dynamics as equality constraints.

## The decision variables and cost

The **decision variables** are the future inputs `u₀ … u_{N−1}` (and, in the explicit form, the predicted states `x₁ … x_N`). The **cost** is the quadratic `J` from Lecture 1 — a quadratic function of these variables. Quadratic cost + linear dynamics constraints = a QP.

## Constraints: MPC's whole point

This is what MPC adds. You append linear constraints:

- **Input constraints:** `u_min ≤ uₖ ≤ u_max` — the actuator's real limits (a valve 0–100%, a motor's max torque).
- **State constraints:** `x_min ≤ xₖ ≤ x_max` — keep-out regions, a cart on a finite track, a tank that mustn't overflow.
- **Rate constraints:** `|u_{k+1} − uₖ| ≤ Δu_max` — how fast the actuator can change.

The optimizer finds the best control sequence that *satisfies all of these*. LQR cannot do this — its formula produces a gain with no notion of a limit; you'd have to clip its output, which is suboptimal and can cause instability. MPC bakes the limits into the optimization, so it plans *around* them.

```mermaid
flowchart TD
  A["Decision variables u0 to uN-1 and x1 to xN"] --> D["QP solver"]
  B["Quadratic cost: tracking error plus effort plus terminal cost"] --> D
  C["Constraints: dynamics, input limits, state limits, rate limits"] --> D
  D --> E["Optimal sequence u0 to uN-1"]
  E --> F["Apply u0 only"]
```
*Everything that feeds the quadratic program each step: cost, dynamics, and limits combine into one solve.*

## Solving it

Use a QP solver. `scipy.optimize.minimize` works for a first version; dedicated QP solvers (`cvxpy` with OSQP, or `quadprog`) are far faster and cleaner for real use:

```python
import cvxpy as cp
u = cp.Variable((N, m)); x = cp.Variable((N+1, n))
cost = 0; constr = [x[0] == x0]
for k in range(N):
    cost += cp.quad_form(x[k], Q) + cp.quad_form(u[k], R)
    constr += [x[k+1] == A @ x[k] + B @ u[k]]     # dynamics
    constr += [u[k] >= u_min, u[k] <= u_max]       # actuator limits
    constr += [x[k] >= x_min, x[k] <= x_max]       # state limits
cost += cp.quad_form(x[N], P)                       # terminal cost
cp.Problem(cp.Minimize(cost), constr).solve()
u_apply = u.value[0]                                # apply only the first move
```

## The closed loop

Wrap that in the receding-horizon loop: measure `x`, solve the QP, apply `u.value[0]`, advance the plant one step, repeat. That's a complete MPC controller. Each iteration re-solves with the latest measured state — feedback through optimization.

## Practical notes

- **Warm-starting:** seed each solve with the previous solution shifted by one; it's nearly right, so the solver converges fast.
- **Solve time:** the QP must finish within one sample period. Shorter horizons and efficient solvers keep it real-time.
- **Units and scaling:** badly scaled Q/R or constraints make the QP ill-conditioned; normalize.

**Takeaway:** MPC becomes a quadratic program — quadratic cost in the future inputs/states, with the dynamics and all limits as linear constraints. A QP solver finds the constrained-optimal sequence each step; you apply the first move and recede. The constraints are exactly what LQR can't express and MPC exists to handle.
