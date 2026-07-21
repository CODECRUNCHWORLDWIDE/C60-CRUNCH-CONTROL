# Exercise 2 — Build a Kalman filter

**Goal:** optimally fuse a noisy sensor with a model.

## Tasks

1. Take the mass-spring-damper with a *noisy* position sensor (add Gaussian noise to the measurement) and small process noise.
2. Implement the discrete Kalman filter predict-update cycle from Lecture 2, tracking both the state estimate `x̂` and covariance `P`.
3. Characterize the sensor: compute the variance of your added noise and use it to set `R`. Set `Q` (process noise) small at first.
4. Plot: the noisy measurement, the true state, and the Kalman estimate. Show the filter smoothing the noisy sensor and recovering the unmeasured velocity. Compare its error to a naive observer with a fixed L.

## Deliverable

A notebook where the Kalman filter tracks the true state through sensor noise, beating a fixed-gain observer. Show what raising Q or R does to the estimate's smoothness vs. lag.
