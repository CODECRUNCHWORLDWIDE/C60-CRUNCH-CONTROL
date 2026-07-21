# Lecture 2 — The Kalman filter: optimal estimation under noise

The Luenberger observer picks `L` by placing poles — but how fast *should* it be when the sensor is noisy and the model imperfect? The **Kalman filter** answers optimally: it's the observer whose gain `L` minimizes the estimation error variance, computed from how noisy the process and sensor actually are. It is one of the most consequential algorithms ever written — it guided Apollo to the Moon.

## The noisy model

The Kalman filter assumes the system has two noise sources:

```
ẋ = Ax + Bu + w      w = process noise  (model imperfection, disturbances), covariance Q
y  = Cx + v          v = measurement noise (sensor jitter),               covariance R
```

- **Q** (process noise covariance) — how much you *distrust the model*. Large Q = the model drifts, trust the measurement more.
- **R** (measurement noise covariance) — how much you *distrust the sensor*. Large R = the sensor is noisy, trust the model more.

(Note: these Q, R are *not* the LQR Q, R — same letters, different meaning. Here they're noise covariances. This clash is a classic source of confusion; keep them straight.)

## The predict-update cycle

The Kalman filter runs in two steps each tick. In discrete time:

**Predict** — advance the estimate and its uncertainty using the model:
```
x̂ = A·x̂ + B·u                    # predicted state
P  = A·P·Aᵀ + Q                   # predicted error covariance (uncertainty grows)
```

**Update** — correct using the measurement, weighted by the optimal gain:
```
K = P·Cᵀ·(C·P·Cᵀ + R)⁻¹          # Kalman gain (the optimal L)
x̂ = x̂ + K·(y − C·x̂)             # corrected state (innovation weighted by K)
P  = (I − K·C)·P                  # updated covariance (uncertainty shrinks)
```

`P` is the **error covariance** — the filter's own estimate of how uncertain it is. It grows during predict (the model drifts) and shrinks during update (the measurement informs). The **Kalman gain K** automatically balances model and measurement: if `R` is large (noisy sensor), `K` is small and the filter leans on the model; if `Q` is large (bad model), `K` is large and it leans on the sensor.

```mermaid
stateDiagram-v2
  [*] --> Predict
  Predict --> Update: measurement y arrives
  Update --> Predict: next tick
  Predict: advance x-hat and P using the model
  Update: correct x-hat and P using gain K
```
*The Kalman filter alternates predict, uncertainty grows, and update, uncertainty shrinks, every tick.*

## Why it's optimal

Among all linear estimators, the Kalman filter minimizes the mean-squared estimation error — provably, given the noise is Gaussian. It's the Luenberger observer with the *best possible* `L`, recomputed each step from the current uncertainty. The steady-state Kalman gain even solves a Riccati equation — the exact dual of the LQR Riccati equation from Week 7. Estimation and control are the same math, mirrored.

```python
# steady-state Kalman gain via the dual Riccati solve
from scipy.linalg import solve_continuous_are
P = solve_continuous_are(A.T, C.T, Qn, Rn)
L = P @ C.T @ np.linalg.inv(Rn)
```

## Tuning Q and R honestly

You rarely know the true noise covariances. Tuning them is the real work: measure your sensor's noise to set `R` (that one you *can* characterize — collect data and compute its variance), then adjust `Q` until the filter tracks well without chasing noise. Setting `Q`/`R` dishonestly — pretending the sensor is cleaner than it is — makes a filter that looks great in simulation and fails on hardware. Characterize your sensor for real.

**Takeaway:** the Kalman filter is the optimal observer under Gaussian noise, running predict (model advances, uncertainty grows) and update (measurement corrects, uncertainty shrinks). The Kalman gain balances model-trust against sensor-trust via Q (process noise) and R (measurement noise). It's the dual of LQR. Characterize your real sensor to set R.
