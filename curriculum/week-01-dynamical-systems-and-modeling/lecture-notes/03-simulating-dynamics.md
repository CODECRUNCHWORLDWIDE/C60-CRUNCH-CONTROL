# Lecture 3 — Integrating the model: Euler by hand, then a real solver

You have `ẋ = f(x, u)`. That tells you the *slope* of the state at any instant, not the state itself. To get a trajectory — position versus time — you must **integrate**: start at `x(0)` and step forward. This lecture builds the simplest integrator by hand so a simulation is never a black box.

## Forward Euler: the idea in one line

If you know where you are (`x`) and which way you're moving (`ẋ = f(x, u)`), then a tiny time `dt` later you're approximately at:

```
x(t + dt) ≈ x(t) + dt · f(x(t), u(t))
```

"New state = old state + slope × small step." That's the whole method. Loop it and you have a trajectory:

```python
def simulate_euler(deriv, x0, u_func, dt, T):
    steps = int(T / dt)
    xs, ts = [x0], [0.0]
    x = np.array(x0, float)
    for i in range(steps):
        t = i * dt
        x = x + dt * deriv(x, u_func(t))
        xs.append(x.copy()); ts.append((i + 1) * dt)
    return np.array(ts), np.array(xs)
```

```mermaid
flowchart TD
  A["Start at x0 time 0"] --> B["Compute slope using deriv of x and u"]
  B --> C["Update x equals x plus dt times slope"]
  C --> D["Advance time by dt"]
  D --> E{"More steps remaining"}
  E -- Yes --> B
  E -- No --> F["Trajectory x of t"]
```
*The forward Euler loop: repeatedly step the state forward using the current slope.*

## Euler is simple and wrong (a little)

Forward Euler assumes the slope is constant across the whole step `dt`. It isn't — the slope changes as `x` moves. So Euler accumulates error, and the error grows if `dt` is too big: an undamped spring simulated with large `dt` will *gain* energy and spiral outward, which is physically impossible. The fix is a smaller `dt` or a smarter integrator.

## Smarter integrators, and why to use one

Runge-Kutta methods (RK4 is the workhorse) sample the slope several times per step and combine them, getting far more accuracy for the same `dt`. You don't have to write RK4 — SciPy has it:

```python
from scipy.integrate import solve_ivp
sol = solve_ivp(lambda t, x: deriv(x, u_func(t)),
                [0, T], x0, max_step=0.01, dense_output=True)
```

`solve_ivp` adapts its step size to hit an error tolerance, so it's both accurate and efficient. Rule of thumb for this course: **build Euler once by hand to understand integration, then use `solve_ivp` for real work.**

## Reading the trajectory

Plot position and velocity versus time. For a damped spring released from `x=1` at rest, you should see position oscillate and decay toward zero — the transient — and then sit at zero — the steady state. If it doesn't decay, either your damping is zero or your integrator is adding energy. If it blows up, your `dt` is too large or a sign is flipped. The plot is your truth check.

## Sanity checks you should always run

- **Equilibrium:** with `u=0`, does the system settle where physics says (spring at rest at `x=0`)?
- **Energy:** with damping, total energy should only decrease. If it grows, the integrator is lying.
- **Step size:** halve `dt` and re-run. If the trajectory changes a lot, `dt` was too big.

**Takeaway:** integration turns the slope `ẋ` into a trajectory `x(t)`. Euler is "old state + slope × dt" — build it once, then trust `solve_ivp`. Always sanity-check against physics: equilibrium, energy, and step size.
