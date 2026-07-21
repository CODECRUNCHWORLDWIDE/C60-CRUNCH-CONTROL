# Lecture 2 — Proportional feedback and the error signal

The simplest closed-loop controller is **proportional**: command an effort proportional to the error. It's the P in PID, and understanding it deeply makes next week easy.

## The rule

```
e = r − y            # error: where you want to be minus where you are
u = Kp · e           # push harder the further off you are
```

`Kp` is the **proportional gain**. Big error → big push; zero error → no push. It's exactly how you'd steer a car back to the lane center: the further you've drifted, the more you turn the wheel.

## What proportional control does well

Feed this into the mass-spring-damper and simulate. With a modest `Kp`, a step in the reference makes the mass move toward the new setpoint. Increase `Kp` and it moves *faster* and gets *closer* — because a given remaining error now produces a bigger corrective push.

## The steady-state error problem

Here's the catch that motivates the whole PID structure. At steady state the mass stops, so `ẍ = ẋ = 0`, and the spring equation says `k·x = u = Kp·(r − x)`. Solve for `x`:

```
x = Kp·r / (k + Kp)
```

That is *not* equal to `r` unless `Kp` is infinite. Proportional control alone leaves a permanent **steady-state error** — it gets close but never exactly to the target, because it needs *some* error to produce *any* push, and holding the mass against the spring requires a nonzero push. Cranking `Kp` shrinks the error but never kills it, and (next lecture) too much `Kp` causes oscillation.

```python
Kp = 5.0
def deriv_closed(x, r):
    x1, x2 = x
    u = Kp * (r - x1)                       # proportional feedback
    return np.array([x2, (u - b*x2 - k*x1)/m])
```

## The gain is a design knob, not a magic number

Choosing `Kp` is your first real control-design decision. Too small: sluggish, big steady-state error. Too large: fast but oscillatory, and eventually unstable. There is no universally correct value — it depends on what you want (fast? smooth? accurate?) and on the plant. Learning to *reason* about that trade, not memorize a number, is the point.

## Where the other terms come from (preview)

The steady-state error motivates the **integral** term (accumulate error over time so even a tiny persistent error eventually builds enough push to kill itself). The oscillation-when-fast problem motivates the **derivative** term (anticipate — ease off as you approach the target). That's PID, and now you can see *why* each term exists before you meet the formula.

```mermaid
flowchart TD
  P["Proportional term Kp times e"] --> S["Leaves steady state error"]
  P --> O["Rings if gain too high"]
  S --> I["Motivates integral term"]
  O --> Dv["Motivates derivative term"]
  I --> PID["Full PID controller"]
  Dv --> PID
```
*Proportional control's two shortcomings are exactly what the I and D terms are built to fix.*

**Takeaway:** proportional feedback `u = Kp·e` pushes in proportion to the error. It's simple and effective but leaves a steady-state error and rings if the gain is too high — the two problems that the I and D terms of PID exist to solve.
