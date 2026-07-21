# Lecture 3 — Tuning as moving the poles

Here's the payoff that turns tuning from guesswork into design: a controller *changes the closed-loop poles*, and you can decide where you want them, then solve for the gains that put them there. This is the intuition behind formal pole placement (Week 7) and behind every deliberate tuning decision.

## The controller reshapes the denominator

Consider proportional control on the spring. The closed loop, worked through, has characteristic equation:

```
m·s² + b·s + (k + Kp) = 0
```

Compare to the open loop `m·s² + b·s + k = 0`. Raising `Kp` increased the constant term, which raises `ωn = √((k+Kp)/m)` — the system got *faster* — but left the `b·s` term alone, so `ζ = b/(2√(m(k+Kp)))` *dropped* — it got *less damped*. That's the mathematical reason proportional gain trades speed for overshoot, seen directly in the poles.

## Adding derivative moves the damping

Now add derivative control. The `Kd·ẋ` term adds to the `b·s` coefficient:

```
m·s² + (b + Kd)·s + (k + Kp) = 0
```

Derivative gain increases the `s` coefficient — it directly increases damping. So `Kd` is your damping knob and `Kp` is your speed knob, and now you can see *why* in the characteristic polynomial. PID tuning is literally placing this quadratic's roots.

## Designing to a spec, by poles

Suppose you want ζ = 0.7 and ωn = 3 rad/s (from a settling-time and overshoot spec). The target characteristic polynomial is:

```
s² + 2·ζ·ωn·s + ωn²  =  s² + 4.2·s + 9
```

Match coefficients with `m·s² + (b+Kd)·s + (k+Kp) = 0` (divide through by `m`):

```
(b + Kd)/m = 4.2   →  Kd = 4.2·m − b
(k + Kp)/m = 9      →  Kp = 9·m − k
```

Two equations, two gains — solved directly. No trial and error. You *specified* the response and *computed* the controller. That's model-based design in miniature.

```python
zeta, wn = 0.7, 3.0
Kp = wn**2 * m - k
Kd = 2*zeta*wn * m - b
```

## The limits of this trick

This clean solve works because the spring is second-order and PD gives us exactly two knobs for two pole locations. Real plants have more states, more poles, and you can't always reach every pole configuration — that's the **controllability** question (Week 6) and the general **pole placement** method (Week 7). But the core idea never changes: *decide where the poles should be, then find the gains that put them there.*

## Verify, always

Computing gains from a target is a prediction. Simulate the closed loop and measure the actual overshoot and settling time. If they match your ζ/ωn targets, your model and math are right. If not, your model is missing something — and finding out *what* is the real learning.

```mermaid
flowchart TD
  A["Spec - target zeta and omega n"] --> B["Target characteristic polynomial"]
  B --> C["Match coefficients to closed loop equation"]
  C --> D["Solve for Kp and Kd"]
  D --> E["Simulate closed loop"]
  E --> F{"Overshoot and settling time match spec"}
  F -->|"yes"| G["Design done"]
  F -->|"no"| H["Model missing something - investigate"]
```
*The model-based tuning loop: spec to gains to verification.*

**Takeaway:** a controller reshapes the closed-loop characteristic polynomial, so tuning is choosing pole locations. Kp sets speed (ωn), Kd sets damping (ζ). Specify ζ and ωn from your spec, match coefficients, solve for the gains — then verify by simulation. This is the seed of all model-based control.
