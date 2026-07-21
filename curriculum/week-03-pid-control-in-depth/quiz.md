# Week 3 — Quiz

Ten questions. Answer key below.

**1. In a PID controller, the integral term's main job is to:**

- A. Eliminate steady-state error by accumulating persistent error
- B. Anticipate future error
- C. Speed up the initial response
- D. Amplify sensor noise

**2. The derivative term contributes:**

- A. Damping and anticipation by responding to the error's rate of change
- B. Elimination of windup
- C. The bulk of the corrective effort
- D. Steady-state accuracy

**3. Integral windup occurs when:**

- A. The actuator saturates while error persists, so the integral grows excessively
- B. Kp is negative
- C. The derivative is too small
- D. The reference is zero

**4. A standard fix for integral windup is to:**

- A. Remove the proportional term
- B. Sample faster
- C. Pause or clamp integration while the actuator is saturated
- D. Increase Kd

**5. Derivative kick is caused by:**

- A. Measurement noise
- B. Actuator saturation
- C. A sudden change in the reference producing a huge instantaneous de/dt
- D. A slow sample rate

**6. Differentiating the measurement y instead of the error e avoids derivative kick because:**

- A. y never changes
- B. It doubles the gain
- C. It removes the D term
- D. Between setpoint changes, dy/dt gives the same damping without spiking on reference steps

**7. Why do many industrial loops use PI (no derivative)?**

- A. Derivative is illegal
- B. PI is always more accurate
- C. Unfiltered derivative amplifies sensor noise badly
- D. Integral is unnecessary

**8. Discrete-time PID approximates the integral as:**

- A. integral = e / dt
- B. integral = Kp · e
- C. integral = e − e_prev
- D. integral += e · dt (a running sum of error times time step)

**9. The chief advantage of PID over model-based controllers is that it:**

- A. Is provably optimal
- B. Requires no model of the plant, just the measured error
- C. Handles constraints optimally
- D. Never goes unstable

**10. For a plant with a large pure transport delay, PID typically must be:**

- A. Detuned (lower gains), because delay narrows the stable gain range
- B. Replaced by open loop
- C. Tuned with very high gains
- D. Run without the integral term

---

## Answer key

1. **A. Eliminate steady-state error by accumulating persistent error** — The integral grows while any error persists, driving the steady-state error to exactly zero.
2. **A. Damping and anticipation by responding to the error's rate of change** — By reacting to how fast the error changes, D eases off before overshoot, adding damping.
3. **A. The actuator saturates while error persists, so the integral grows excessively** — A saturated actuator can't reduce the error, so the integral keeps accumulating and causes large overshoot later.
4. **C. Pause or clamp integration while the actuator is saturated** — Anti-windup stops the integral from accumulating when the command is already at the actuator limit.
5. **C. A sudden change in the reference producing a huge instantaneous de/dt** — A step in the reference makes the error jump, spiking the derivative term; the fix is to differentiate the measurement instead.
6. **D. Between setpoint changes, dy/dt gives the same damping without spiking on reference steps** — Since e = r − y with r constant except at changes, using −dy/dt gives identical damping but no kick on reference steps.
7. **C. Unfiltered derivative amplifies sensor noise badly** — Differentiation magnifies high-frequency noise, so D is often dropped or heavily filtered unless its damping is truly needed.
8. **D. integral += e · dt (a running sum of error times time step)** — The integral is accumulated as a sum of rectangular areas: each tick adds current error times the sample time.
9. **B. Requires no model of the plant, just the measured error** — PID acts on the error alone, which is why it's deployable on almost any loop without a plant model.
10. **A. Detuned (lower gains), because delay narrows the stable gain range** — Delay erodes stability margins, forcing conservative gains; this is a known limitation motivating model-based methods.
