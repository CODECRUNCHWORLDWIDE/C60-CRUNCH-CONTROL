# Week 2 — Quiz

Ten questions. Answer key below.

**1. An open-loop controller decides its command based on:**

- A. The reference r alone, without measuring the output
- B. The measured output y
- C. The disturbance
- D. The error e = r − y

**2. The single defining feature of closed-loop control is:**

- A. It measures the output and corrects the error
- B. It has no sensor
- C. It is always faster
- D. It uses more power

**3. Proportional control leaves a steady-state error because:**

- A. The reference is wrong
- B. The sensor is noisy
- C. It needs some nonzero error to produce any corrective push
- D. The plant is nonlinear

**4. Increasing the proportional gain Kp generally:**

- A. Slows the response and increases steady-state error
- B. Has no effect
- C. Always guarantees stability
- D. Speeds the response and reduces steady-state error, but risks oscillation

**5. Feedback can destabilize an otherwise stable plant primarily because of:**

- A. Too little gain
- B. Delay in the loop combined with high gain, causing mistimed over-correction
- C. The reference being too large
- D. Using SciPy

**6. Which failure can closed-loop control correct that open loop cannot?**

- A. An unmodeled disturbance
- B. A missing sensor
- C. A dead battery in the controller
- D. A syntax error

**7. Measurement noise is a cost of feedback because:**

- A. It slows the sensor
- B. The controller reacts to noise in y, producing a jittery command u
- C. It has no effect on u
- D. It only affects open loop

**8. For the mass-spring-damper under proportional control, the steady-state position is x = Kp·r/(k+Kp). As Kp → ∞ this approaches:**

- A. r
- B. 0
- C. r/k
- D. k

**9. If, holding gain fixed, you increase the loop delay, the critical gain for instability generally:**

- A. Decreases
- B. Stays the same
- C. Becomes infinite
- D. Increases

**10. The correct engineering attitude toward feedback gain is:**

- A. It is a trade-off bounded by stability and noise; choose a point deliberately
- B. More is always better
- C. It never matters
- D. Set it to the maximum the actuator allows

---

## Answer key

1. **A. The reference r alone, without measuring the output** — Open loop never looks at the actual output; it commands from the reference and hopes the model is right.
2. **A. It measures the output and corrects the error** — Closing the loop means feeding the measured output back to compute and reduce the error.
3. **C. It needs some nonzero error to produce any corrective push** — With u = Kp·e, zero error means zero push, so it can't hold against a restoring force without some residual error.
4. **D. Speeds the response and reduces steady-state error, but risks oscillation** — More gain means a stronger push for a given error: faster and more accurate, but eventually oscillatory or unstable.
5. **B. Delay in the loop combined with high gain, causing mistimed over-correction** — Delay makes corrections arrive late; with high gain those late pushes grow the oscillation until it diverges.
6. **A. An unmodeled disturbance** — A disturbance shows up in the measured output as error, which feedback pushes back against; open loop never sees it.
7. **B. The controller reacts to noise in y, producing a jittery command u** — Since u depends on the measured y, sensor noise passes straight into the control signal, especially at high gain.
8. **A. r** — Infinite gain would eliminate steady-state error, but infinite gain is unphysical and unstable, so error persists in practice.
9. **A. Decreases** — More delay means corrections are more mistimed, so a lower gain is enough to tip the loop into instability.
10. **A. It is a trade-off bounded by stability and noise; choose a point deliberately** — Real design picks a gain below both the stability limit and the noise-tolerance limit, matched to the goal.
