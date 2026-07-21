# Week 8 — Quiz

Ten questions. Answer key below.

**1. A Luenberger observer estimates the state by:**

- A. Running a model of the plant and correcting it with L·(y − Cx̂)
- B. Differentiating the input
- C. Solving the Riccati equation once
- D. Measuring every state directly

**2. The observer's estimation error e = x − x̂ evolves as:**

- A. ė = Ce
- B. ė = (A − BK)e
- C. ė = (A − LC)e
- D. ė = Ae

**3. Designing the observer gain L is equivalent to pole placement on:**

- A. The dual/transposed system (Aᵀ, Cᵀ)
- B. The closed loop A − BK
- C. The input matrix
- D. The system (A, B)

**4. An observer can be built if and only if the system is:**

- A. Linear only
- B. Controllable
- C. Observable
- D. Stable

**5. The Kalman filter is best described as:**

- A. A random-guess estimator
- B. A pole-placement method
- C. A nonlinear controller
- D. The optimal observer under Gaussian process and measurement noise

**6. In the Kalman filter, the process noise covariance Q represents:**

- A. Sensor jitter
- B. How much you distrust the model (disturbances, model imperfection)
- C. The controller gain
- D. The pole locations

**7. In the Kalman filter, a large measurement noise covariance R makes the filter:**

- A. Trust the sensor more
- B. Diverge
- C. Ignore the model
- D. Trust the model more and apply a smaller correction

**8. The Kalman filter's two steps each cycle are:**

- A. Sort and filter
- B. Predict (advance model, grow uncertainty) and update (correct with measurement, shrink uncertainty)
- C. Forward and backward
- D. Encode and decode

**9. The separation principle states that for observer-based feedback:**

- A. Estimation and control cannot be combined
- B. Only LQR works
- C. The observer must be slower than the controller
- D. The closed-loop poles are the union of the controller poles and the observer poles, so K and L can be designed independently

**10. Combining LQR with a Kalman filter yields:**

- A. LQG — the optimal output-feedback controller for a linear Gaussian system
- B. An open-loop controller
- C. A nonlinear observer
- D. A PID controller

---

## Answer key

1. **A. Running a model of the plant and correcting it with L·(y − Cx̂)** — The observer predicts with the model and corrects using the innovation, the measurement-prediction mismatch.
2. **C. ė = (A − LC)e** — Subtracting the observer from the plant gives error dynamics governed by A − LC; L is chosen to make it stable.
3. **A. The dual/transposed system (Aᵀ, Cᵀ)** — Because (A − LC)ᵀ = Aᵀ − CᵀLᵀ, choosing L is placing controller poles on the transposed system — the duality.
4. **C. Observable** — You can only reconstruct state that leaves a fingerprint in the outputs — the observability condition.
5. **D. The optimal observer under Gaussian process and measurement noise** — It's the linear estimator minimizing mean-squared error, with an optimally recomputed gain each step.
6. **B. How much you distrust the model (disturbances, model imperfection)** — Large Q means the model drifts, so the filter leans more on the measurement.
7. **D. Trust the model more and apply a smaller correction** — A noisy sensor (large R) gets a small Kalman gain, so the estimate relies more on the model prediction.
8. **B. Predict (advance model, grow uncertainty) and update (correct with measurement, shrink uncertainty)** — Predict propagates x̂ and P through the model; update fuses the measurement via the Kalman gain.
9. **D. The closed-loop poles are the union of the controller poles and the observer poles, so K and L can be designed independently** — The controller and observer eigenvalues don't interact, so the two designs separate cleanly.
10. **A. LQG — the optimal output-feedback controller for a linear Gaussian system** — LQR (optimal control) plus Kalman (optimal estimation), joined by separation, is Linear Quadratic Gaussian control.
