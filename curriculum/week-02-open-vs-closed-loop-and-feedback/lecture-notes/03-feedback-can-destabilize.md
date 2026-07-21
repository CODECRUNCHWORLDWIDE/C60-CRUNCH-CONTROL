# Lecture 3 — Feedback's dark side: delay, gain, and instability

Feedback is powerful enough to make a stable plant unstable. Understanding *why* — before you have the frequency-domain tools to predict it exactly — protects you from a whole class of dangerous bugs.

## The mechanism: correction arrives late

In a perfect world, feedback would correct instantly and more gain would always be better. In the real world there is always **delay**: the sensor takes time to report, the computer takes time to compute, the actuator takes time to respond, and the plant itself has inertia. So the controller is always acting on slightly *old* information.

Now imagine high gain plus delay. The mass is below the setpoint, so the controller pushes hard up. By the time the push takes effect, the mass has already reached the setpoint — but the controller, acting on old data, is *still pushing up*, so it overshoots. Now it's above, so it pushes hard down, overshoots again. Each overshoot is bigger than the last: the loop **oscillates with growing amplitude** — instability.

## Seeing it in simulation

Take proportional control on the mass-spring-damper and add a small time delay to the measurement (the controller sees `y` from `τ` seconds ago). Sweep `Kp` upward:

- Low `Kp`: smooth approach, maybe a little overshoot.
- Medium `Kp`: noticeable ringing that still decays.
- High `Kp`: ringing that *grows* — the output diverges. The plant was perfectly stable on its own; feedback destabilized it.

```mermaid
stateDiagram-v2
  [*] --> LowGain
  LowGain: Low gain smooth approach
  MediumGain: Medium gain ringing decays
  HighGain: High gain ringing grows unstable
  LowGain --> MediumGain: increase Kp
  MediumGain --> HighGain: increase Kp further
  HighGain --> [*]: output diverges
```
*Sweeping the same delayed loop from low to high gain walks the system from stable through decaying ringing to outright instability.*

```python
# a crude delay: controller acts on the output from `lag` steps ago
u = Kp * (r - y_history[i - lag])
```

## Why gain and delay conspire

The intuition: delay turns a *corrective* push into a *destabilizing* one when the push arrives at the wrong moment in the oscillation. More gain makes each mistimed push stronger. There's a critical combination of gain and delay beyond which the loop is unstable — Week 4 gives you the tools (poles, and later margins) to *predict* that boundary instead of discovering it by blowing up your simulation.

## The engineering takeaway you must internalize

**More feedback is not always better.** A closed loop has a stability limit, and pushing gain past it doesn't make the system "more controlled" — it makes it uncontrolled in a new, worse way. Every controller you design from here on must be checked for stability, not just for whether it tracks the reference in one lucky run. This is why the course's ethics rule #1 is "prove stability before you ship."

## Noise, the other cost

Even without instability, high gain amplifies **measurement noise**: `u = Kp·e` means a noisy `y` produces a noisy `u`, which shakes the actuator and wastes energy. So the gain ceiling is set by *both* stability and noise — a real design lives below both.

**Takeaway:** feedback plus delay plus high gain equals oscillation and, past a limit, instability. A stable plant can be destabilized by its own controller. "More gain" is a trade against stability and noise, not a free win — always check stability.
