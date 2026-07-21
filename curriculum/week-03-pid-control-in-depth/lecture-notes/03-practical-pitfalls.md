# Lecture 3 — The traps: windup, derivative kick, and noise

A textbook PID and a PID you'd trust on real hardware differ in three fixes. Skip them and your controller works in the notebook and misbehaves in the field. This lecture is where PID becomes real engineering.

## Integral windup

Every real actuator **saturates** — a motor has a maximum torque, a valve is at most fully open. Suppose the setpoint jumps far and the plant can't keep up: the error stays large and positive for a long time, so the integral term grows and grows — "winding up" to a huge value. When the plant finally reaches the setpoint, that enormous accumulated integral is still pushing, so the system massively **overshoots** and takes forever to recover.

The fix, **anti-windup**: stop integrating when the actuator is saturated (or "clamp" the integral). One simple, robust version:

```python
u_unsat = Kp*e + Ki*self.integral + Kd*derivative
u = clip(u_unsat, u_min, u_max)          # actuator limit
if u == u_unsat:                          # only integrate when not saturated
    self.integral += e * self.dt
```

Anti-windup is not optional on any system whose actuator can saturate — which is every real system.

```mermaid
flowchart TD
  A["Compute unsaturated u"] --> B["Clip u to actuator limits"]
  B --> C{"Was u clipped"}
  C -->|"No"| D["Integrate error into integral"]
  C -->|"Yes"| E["Skip integration actuator saturated"]
  D --> F["Return u"]
  E --> F
```
*Anti-windup only accumulates the integral when the actuator is not saturated.*

## Derivative kick

The derivative term is `Kd·de/dt`. When the *reference* changes suddenly (an operator types a new setpoint), the error jumps instantly, so `de/dt` is momentarily enormous — a huge spike in `u`, the "derivative kick," that can slam the actuator.

The fix: take the derivative of the **measurement**, not the error. Since `e = r − y` and `r` is constant except at setpoint changes, `de/dt = −dy/dt` between changes. Differentiating `y` instead of `e` gives the same damping without kicking on reference steps:

```python
derivative = -(y - self.y_prev) / self.dt      # derivative on measurement
```

## Derivative noise amplification

Differentiation amplifies high-frequency noise: if `y` has small fast jitter, `dy/dt` has large jitter. Raw derivative action on a noisy sensor produces a violently noisy command. The fix is a **low-pass filter** on the derivative (a "filtered derivative"), which trades a little responsiveness for a lot less noise:

```python
# filtered derivative: blend new estimate with the old (alpha in (0,1))
d_raw = -(y - self.y_prev) / self.dt
self.d_filt = alpha*self.d_filt + (1-alpha)*d_raw
derivative = self.d_filt
```

Many industrial loops run **PI only** (no derivative) precisely because unfiltered D is so noise-sensitive; D earns its place only when you need the extra damping and can filter it.

## The full picture

A production-grade PID has: anti-windup on the integral, derivative-on-measurement, and a filtered derivative. None of these change the three-term idea — they make it survive contact with real actuators and real sensors.

**Takeaway:** windup (fix: pause integration when saturated), derivative kick (fix: differentiate the measurement, not the error), and derivative noise (fix: low-pass filter the derivative) are the three things that turn a toy PID into a trustworthy one. A PID without anti-windup is not ready for hardware.
