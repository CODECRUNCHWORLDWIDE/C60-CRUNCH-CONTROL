# Lecture 1 — Sampling and discretizing the loop

A digital controller doesn't see the continuous signal — it sees **samples**, snapshots taken every `T` seconds (the **sample period**; `1/T` is the **sample rate**). Between samples it holds its last output constant. Understanding this sample-and-hold reality is the foundation of digital control.

## The sample-and-hold loop

A real digital control loop each period `T` does:
1. **Sample** the sensor: read `y[k]` at time `t = kT` (an analog-to-digital conversion).
2. **Compute** the control `u[k]` from `y[k]` and the controller's state.
3. **Hold** `u[k]` on the actuator (a digital-to-analog conversion) — constant until the next update. This is the **zero-order hold (ZOH)**.
4. **Wait** for the next tick.

```mermaid
flowchart TD
  A["Sample sensor at t equals kT"] --> B["Compute control u of k"]
  B --> C["Hold u of k on actuator - zero-order hold"]
  C --> D["Wait for next tick"]
  D --> A
```
*The four-step sample-compute-hold-wait cycle repeats every period T.*

So the actuator sees a *staircase* — piecewise-constant, updated every `T`. This is fundamentally different from the smooth continuous input your designs assumed.

## Discretizing the plant

To design or simulate in discrete time, convert the continuous plant `ẋ = Ax + Bu` to a discrete model `x[k+1] = A_d x[k] + B_d u[k]` that gives the *exact* state at the next sample, assuming ZOH input. The exact formulas involve the matrix exponential:

```
A_d = e^(A·T)              B_d = (∫₀ᵀ e^(A·τ) dτ) B
```

You don't compute these by hand — SciPy does it:

```python
from scipy.signal import cont2discrete
A_d, B_d, C_d, D_d, _ = cont2discrete((A, B, C, D), T, method='zoh')
```

`A_d` and `B_d` exactly capture how the continuous plant evolves over one sample period under a held input. Simulating `x[k+1] = A_d x[k] + B_d u[k]` is then exact at the sample instants — no integration error.

## Discretizing a controller

A continuous controller (a PID, or `u = −Kx`) must also be discretized to run on the clock. For PID, that's the discrete integral and derivative you already built in Week 3 (`integral += e·T`, `derivative = (e − e_prev)/T`). For more general controllers, the same `cont2discrete` methods apply. Common discretization methods — **ZOH**, **Tustin (bilinear)**, **forward/backward Euler** — differ in how faithfully they preserve the continuous behavior; Tustin is a popular choice for controllers because it maps stability correctly.

## Why discretization can bite

Discretizing introduces approximation and, crucially, an effective **half-sample delay** on average (the held input lags the ideal continuous one). If sampling is fast relative to the dynamics, these effects are negligible and your continuous design 'just works' digitally. If sampling is slow, the approximation and delay degrade performance and can destabilize a loop that was fine in continuous time — the subject of the next lecture.

**Takeaway:** a digital loop samples the sensor, computes, and holds the actuator output constant (zero-order hold) each period T. Discretize the plant exactly with A_d = e^(AT), B_d via cont2discrete; discretize the controller too. Fast sampling makes the continuous design work digitally; slow sampling introduces delay and approximation that can destabilize.
