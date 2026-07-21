# Lecture 1 — The Luenberger observer: estimating hidden state

You measure `y = Cx` but you need all of `x` for full-state feedback. An **observer** is a copy of the system, running in software, that estimates `x̂` and corrects itself using the measurement. It's one of the most elegant ideas in control.

## The naive idea, and why it's not enough

You could just run a model in parallel: `x̂̇ = Ax̂ + Bu`, feeding it the same input `u`. If the model were perfect and you knew the exact initial state, `x̂` would track `x`. But you don't know `x(0)`, and the model isn't perfect — so `x̂` drifts from `x` with no way to correct. You're not *using the measurement*.

## The observer: correct with the measurement

Add a correction proportional to the **measurement error** — the difference between what you actually measure and what your estimate *predicts* you'd measure:

```
x̂̇ = A·x̂ + B·u + L·(y − C·x̂)
      [ predict ]     [ correct using measurement ]
```

`y − Cx̂` is the **innovation**: how surprised the estimate is by the real measurement. `L` (the **observer gain**, n×p) decides how strongly to trust the measurement versus the model. If the estimate predicts the right output, the correction is zero; if it's off, the correction nudges `x̂` toward consistency.

```mermaid
flowchart LR
  U["Input u"] --> MODEL["Model advances x-hat"]
  MODEL --> XHAT["Estimate x-hat"]
  XHAT --> PRED["Predicted output C x-hat"]
  Y["Measured output y"] --> INNOV["Innovation y minus C x-hat"]
  PRED --> INNOV
  INNOV --> GAIN["Gain L"]
  GAIN --> MODEL
```
*The observer loop: predict with the model, then correct with the innovation weighted by gain L.*

## The error dynamics

Define the estimation error `e = x − x̂`. Subtract the observer equation from the plant equation:

```
ė = (A − LC)·e
```

Beautiful: the error evolves by its *own* linear system with matrix `A − LC`. If you choose `L` so that `A − LC` has stable eigenvalues (negative real parts), the error **decays to zero** — the estimate converges to the true state, regardless of the initial guess. You choose *how fast* by placing those eigenvalues.

## Choosing L: the duality with pole placement

Look at `A − LC` versus Week 7's `A − BK`. They're transposes in structure: `(A − LC)ᵀ = Aᵀ − CᵀLᵀ`. So placing observer poles is *exactly* placing controller poles on the dual system `(Aᵀ, Cᵀ)`. This is the Week-6 duality made concrete:

```python
from scipy.signal import place_poles
# design L by placing controller poles on the transposed (dual) system
L = place_poles(A.T, C.T, desired_observer_poles).gain_matrix.T
```

And it works **if and only if the system is observable** — Week 6's gate, now for estimation.

## How fast should the observer be?

Rule of thumb: make the observer **faster than the controller** — place its poles 2–5× further left than the controller's. Then the estimate converges before the controller relies on it. But too fast an observer has high `L`, which amplifies measurement noise (the estimate chases every jitter). That noise-vs-speed trade is exactly what the Kalman filter resolves optimally, next lecture.

**Takeaway:** an observer runs a model and corrects it with L·(y − Cx̂), the innovation. The error obeys ė = (A − LC)e; choose L to make it stable and fast. Designing L is pole placement on the dual (Aᵀ, Cᵀ), possible iff observable. Make the observer faster than the controller, but not so fast it chases noise.
