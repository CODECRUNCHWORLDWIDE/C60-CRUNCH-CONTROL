# Lecture 1 — The receding-horizon idea

Model predictive control is, at heart, one intuitive idea applied relentlessly: *look ahead, plan the best sequence of moves, take the first one, then look ahead again.* It's exactly how you drive a car — you plan the next few seconds, act on the immediate step, and continuously re-plan as the road unfolds.

## The three-step loop

At each control instant, MPC does this:

1. **Predict:** using the model `ẋ = f(x, u)` and the *current measured state*, predict how the plant will respond to a candidate sequence of future control moves over a **horizon** of `N` steps.
2. **Optimize:** find the control sequence `u₀, u₁, …, u_{N−1}` that minimizes a cost (tracking error + effort) over that horizon, subject to the dynamics and all constraints.
3. **Apply and recede:** apply *only the first move* `u₀` to the plant. Discard the rest. At the next instant, measure the new state and repeat the whole thing over a horizon shifted one step forward.

That shifting-forward is why it's called **receding horizon** — the planning window always extends the same distance into the future, sliding along with time.

```mermaid
flowchart LR
  A["Measure current state"] --> B["Predict over horizon N"]
  B --> C["Optimize control sequence"]
  C --> D["Apply first move u0"]
  D --> E["Discard rest of sequence"]
  E --> A
```
*The receding-horizon loop: predict, optimize, apply only the first move, then repeat with a fresh measurement.*

## Why apply only the first move?

If you optimized a whole sequence, why throw most of it away? Because by the next step you have a *new measurement* — reality has moved, maybe not exactly as the model predicted (disturbances, model error). Re-optimizing with fresh state closes the loop: MPC is feedback, not open-loop planning. The plan is a means to choose a good *current* action, and next step you'll make a better plan with better information.

## The cost function

Like LQR, MPC minimizes a quadratic cost, but over the *finite* horizon:

```
J = Σ_{k=0}^{N-1} ( xₖᵀ Q xₖ  +  uₖᵀ R uₖ )  +  x_Nᵀ P x_N
```

The sum is stage cost over the horizon; the last term `x_Nᵀ P x_N` is a **terminal cost** weighting the state at the horizon's end (often set to the LQR cost-to-go, to approximate the infinite horizon and help stability). `Q` and `R` play the same roles as in LQR — state error vs. effort.

## The connection to LQR

Here's a clarifying fact: **unconstrained** MPC with a quadratic cost and a linear model, in the limit of an infinite horizon, *is exactly LQR*. MPC generalizes LQR in two ways that matter enormously: it uses a *finite* horizon (so it's computable each step), and — the real payoff — it can impose **constraints** the LQR formula simply cannot express. Everything MPC adds over LQR flows from those two differences.

## The cost MPC pays

MPC solves an *optimization problem every single control step*, in real time, fast enough to keep up with the plant. That's expensive — historically it was confined to slow processes (chemical plants, minutes per step) and only recently reached fast systems (drones, milliseconds per step) as solvers and hardware improved. The horizon length `N` directly sets both the quality (longer sees further) and the cost (longer is slower to solve) — a central trade-off.

**Takeaway:** MPC predicts over a receding horizon, optimizes the control sequence subject to constraints, applies only the first move, and re-optimizes with fresh measurements each step. Unconstrained infinite-horizon MPC is LQR; MPC's power is handling constraints and re-planning on new data — at the price of solving an optimization every step.
