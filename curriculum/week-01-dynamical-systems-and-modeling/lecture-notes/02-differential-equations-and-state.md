# Lecture 2 — From physics to a differential equation to state form

Let's model the canonical plant of this whole course: the **mass-spring-damper**. A mass `m` on a spring (stiffness `k`) with a damper (friction `b`), pushed by a force `u`. It is the "hello world" of dynamics, and almost every mechanical system reduces to it locally.

## Newton gives the equation

Sum the forces on the mass. The spring pulls back proportional to displacement (`−k·x`), the damper resists motion proportional to velocity (`−b·ẋ`), and you push with `u`. Newton's second law, force = mass × acceleration:

```
m·ẍ = u − b·ẋ − k·x
```

That is a **second-order** differential equation: the highest derivative is `ẍ` (acceleration). It fully describes the motion — given a starting position, a starting velocity, and the force over time, the future is determined.

## Why we rewrite it in first-order form

Numerical solvers, and all of state-space control (Week 5 onward), want **first-order** equations: `ẋ = f(x, u)`, only first derivatives. The trick is to *define the state as everything you need to know the future*. For the mass-spring-damper, that's position **and** velocity. So define a state vector:

```
x₁ = position
x₂ = velocity
```

Then the derivatives are:

```
ẋ₁ = x₂                              (velocity is the derivative of position)
ẋ₂ = (u − b·x₂ − k·x₁) / m           (Newton, solved for acceleration)
```

One second-order equation became two first-order equations. This is *always* possible: an n-th order system becomes n first-order equations by stacking the value and its first n−1 derivatives into the state.

```mermaid
flowchart TD
  A["Newtons second law"] --> B["One second order equation in x double dot"]
  B --> C["Define state as position and velocity"]
  C --> D["Two first order equations"]
  D --> E["State function x dot equals f of x and u"]
```
*Turning Newton's second-order equation into first-order state-space form.*

## The state is the memory

The **state** is the smallest set of numbers that, together with future inputs, determines future behavior. Position alone isn't enough — a spring at `x=0` moving fast behaves nothing like a spring at `x=0` at rest. You need velocity too. That "smallest sufficient memory" idea is the heart of state-space thinking, and we'll lean on it hard from Week 5.

## In code

```python
import numpy as np
m, b, k = 1.0, 0.4, 2.0
def deriv(x, u):
    x1, x2 = x
    return np.array([x2, (u - b*x2 - k*x1) / m])
```

`deriv` is the model — hand it a state and an input, it returns how the state is changing. That function *is* the plant, and every simulator in this course calls it.

**Takeaway:** physics gives you a differential equation; rewrite it as `ẋ = f(x, u)` by making the state the system's full memory (value and its derivatives). That function is the plant you'll control.
