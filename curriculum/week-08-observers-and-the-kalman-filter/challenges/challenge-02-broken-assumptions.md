# Challenge 2 — When the Kalman filter's assumptions break

The Kalman filter is optimal *only* under its assumptions (linear model, Gaussian noise, known covariances). Break them and see what happens.

1. **Non-Gaussian noise:** feed the filter a sensor with occasional large outliers (not Gaussian). Show how a single outlier corrupts the estimate, and propose a fix (outlier rejection / gating on the innovation).
2. **Wrong model:** give the filter a model with a 30% parameter error versus the true plant. Show the estimate biases and discuss whether more process noise Q helps compensate.
3. **Nonlinear plant:** apply the linear Kalman filter to the *nonlinear* pendulum at large angles. Show it degrades, and name the fix (the Extended Kalman Filter linearizes the model at each step — a preview of nonlinear estimation).

**Deliverable:** demonstrations of each broken assumption and its symptom, with the named remedy. Knowing when your optimal estimator *isn't* optimal is the difference between trusting it blindly and trusting it wisely.
