# Lecture 1 — P, I, and D: what each term is for

PID is three simple ideas added together. The control signal is:

```
u(t) = Kp·e(t)  +  Ki·∫e(t)dt  +  Kd·de(t)/dt
```

where `e = r − y` is the error. Each term answers a different question about the error: how big is it *now* (P), how long has it *persisted* (I), and how fast is it *changing* (D). Understand them one at a time.

```mermaid
flowchart LR
  E["Error e of t"] --> P["Proportional term"]
  E --> I["Integral term"]
  E --> D["Derivative term"]
  P --> SUM["Sum"]
  I --> SUM
  D --> SUM
  SUM --> U["Control signal u of t"]
```
*The same error feeds three independent terms whose outputs sum into one control signal.*

## Proportional — react to the present

`Kp·e` pushes in proportion to the current error. It's the workhorse: it provides the bulk of the corrective effort and sets the basic speed of response. Alone, it's fast but leaves steady-state error and rings if too strong — exactly what you saw in Week 2. Think of P as "how hard do I care about being wrong right now."

## Integral — erase the past

`Ki·∫e dt` accumulates the error over time. Here's the magic: as long as *any* error persists, the integral keeps growing, so the push keeps increasing, until the error is driven to *exactly* zero. This is what kills the steady-state error that proportional control can't. The integral term is the memory that says "we've been a little low for a while — push harder until we're not."

The cost: integral action adds lag (it responds to accumulated history, not the present) and can cause overshoot and oscillation if too aggressive. It also introduces **windup**, the subject of Lecture 3.

## Derivative — anticipate the future

`Kd·de/dt` responds to how fast the error is changing. If the error is shrinking rapidly (you're approaching the setpoint fast), the derivative term is negative and *eases off the push* before you overshoot. It's the anticipatory brake — it adds damping, letting you use a higher `Kp` without ringing. Think of D as "we're closing in fast, start letting up."

The cost: derivatives amplify noise (a jittery `y` has a wildly jittery slope), so D must be used carefully, often filtered, and sometimes not at all.

## The division of labor

- **P** sets responsiveness. Too little: sluggish. Too much: oscillatory.
- **I** removes steady-state error. Too little: permanent offset. Too much: overshoot and slow oscillation.
- **D** adds damping and speed. Too little: more overshoot. Too much: noise amplification and jitter.

## Why PID dominates

PID needs no model of the plant — just the measured error. That model-independence is why it runs pumps, ovens, motors, and drones worldwide. Its limitation is that model-free means it can't anticipate a plant it doesn't know; for hard multi-variable or constrained problems you'll want the model-based methods of Weeks 7–10. But for a huge fraction of real loops, well-tuned PID is the right answer.

```python
u = Kp*e + Ki*integral + Kd*derivative
```

**Takeaway:** P reacts to present error, I erases persistent error by accumulating it, D anticipates by reacting to the error's rate of change. Together they cover the three failure modes of proportional-only control.
