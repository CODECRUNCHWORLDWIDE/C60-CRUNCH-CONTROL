# Week 11 — Quiz

Ten questions. Answer key below.

**1. A zero-order hold means the digital controller:**

- A. Holds each computed control output constant until the next update
- B. Samples continuously
- C. Uses no memory
- D. Ignores the sensor

**2. The exact discretization of ẋ = Ax + Bu over a sample period T uses:**

- A. A_d = A·T
- B. A_d = A + T
- C. A_d = A⁻¹
- D. A_d = e^(A·T) (the matrix exponential)

**3. The Nyquist theorem requires sampling at least:**

- A. Twice the highest frequency in the signal, to avoid aliasing
- B. Ten times the bandwidth
- C. Once per second
- D. The plant's natural frequency

**4. For good control (not just reconstruction), a common sample-rate guideline is:**

- A. Exactly at Nyquist
- B. Equal to the settling time
- C. As slow as possible
- D. 10 to 30 times the closed-loop bandwidth

**5. A discrete-time system is stable when all its poles are:**

- A. On the imaginary axis
- B. Inside the unit circle (|z| < 1)
- C. In the left half-plane
- D. Positive

**6. A continuous pole s maps to a discrete pole via:**

- A. z = e^(sT)
- B. z = s + T
- C. z = s·T
- D. z = 1/s

**7. Sampling a continuous-stable controller too slowly can:**

- A. Only improve performance
- B. Remove aliasing
- C. Destabilize the loop, because the sample-and-hold delay erodes stability margin
- D. Never affect stability

**8. Computational delay in a digital controller:**

- A. Erodes stability margin and should be modeled (often as one sample of delay)
- B. Eliminates quantization
- C. Improves stability margin
- D. Has no effect

**9. Quantization from a finite-resolution ADC/DAC typically causes:**

- A. Faster response
- B. Aliasing
- C. A noise floor and possible hunting (small limit cycle) around the setpoint
- D. Perfect tracking

**10. On a fixed-point microcontroller, a special concern versus float is:**

- A. Nothing changes
- B. The sample rate
- C. Coefficient rounding shifting poles, plus accumulation drift and overflow
- D. Anti-aliasing

---

## Answer key

1. **A. Holds each computed control output constant until the next update** — Between updates the actuator sees a piecewise-constant staircase — the last computed value held for one period.
2. **D. A_d = e^(A·T) (the matrix exponential)** — The ZOH-exact discrete state matrix is the matrix exponential of A·T; SciPy's cont2discrete computes it.
3. **A. Twice the highest frequency in the signal, to avoid aliasing** — Below 2× the highest frequency, high frequencies alias into low ones irrecoverably.
4. **D. 10 to 30 times the closed-loop bandwidth** — Sampling well above Nyquist keeps the sample-and-hold delay small so the continuous design transfers cleanly.
5. **B. Inside the unit circle (|z| < 1)** — The z-plane analog of left-half-plane stability is magnitude less than one — inside the unit circle.
6. **A. z = e^(sT)** — The mapping z = e^(sT) sends stable continuous poles (negative real part) to |z| < 1.
7. **C. Destabilize the loop, because the sample-and-hold delay erodes stability margin** — Under-sampling adds effective delay that reduces margin, potentially pushing a pole outside the unit circle.
8. **A. Erodes stability margin and should be modeled (often as one sample of delay)** — The time to compute and apply the control acts as delay, reducing margin — model and, if needed, compensate it.
9. **C. A noise floor and possible hunting (small limit cycle) around the setpoint** — Rounding to discrete levels injects a small nonlinear error, so the controller can hunt within a few least-significant bits.
10. **C. Coefficient rounding shifting poles, plus accumulation drift and overflow** — Finite word length rounds stored gains (shifting poles) and can cause the integral to drift or overflow without careful scaling.
