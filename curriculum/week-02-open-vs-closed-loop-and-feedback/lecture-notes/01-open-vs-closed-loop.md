# Lecture 1 — Open loop vs. closed loop: the fundamental choice

There are exactly two ways to make a plant do what you want, and the difference between them is whether the controller looks at the result.

## Open loop: command and hope

An **open-loop** controller decides its command `u` from the reference `r` alone, never looking at the actual output `y`. A microwave running for 60 seconds is open loop — it doesn't measure whether your food is hot, it just runs the timer. A stepper motor commanded to turn 90° is open loop. It works *if and only if* your model is perfect and nothing disturbs the plant.

```python
# open loop: u depends only on what we want, not what we got
def open_loop_control(r):
    return k * r        # e.g. push proportional to desired position (needs exact model)
```

Open loop is cheap (no sensor) and simple, and it is *fragile*. If the load is heavier than expected, if a wind gusts, if the spring is stiffer than your model said — the open-loop controller never knows, and never corrects.

## Closed loop: measure and correct

A **closed-loop** controller measures the output `y`, computes the **error** `e = r − y` (how far off you are), and chooses `u` to shrink that error. A thermostat is closed loop — it measures the room temperature and heats until the error is gone. A cruise control measures speed and pushes harder on a hill.

```python
# closed loop: u responds to the actual error
def closed_loop_control(r, y):
    e = r - y
    return K * e        # push proportional to how wrong we currently are
```

The loop is: plant produces `y` → sensor measures it → controller computes `e = r − y` → controller sets `u` → `u` drives the plant → repeat. That returning arrow — the measurement coming back — is *feedback*, and it's the reason closed-loop control is robust.

```mermaid
flowchart LR
  A["Reference r"] --> B["Error e equals r minus y"]
  B --> C["Controller computes u"]
  C --> D["Plant"]
  D --> F["Sensor measures y"]
  F --> B
```
*The closed loop: the sensor's measurement feeds back into the error computation, closing the path from output back to controller.*

## What feedback actually buys you

Three concrete things open loop cannot do:
- **Disturbance rejection:** an unexpected push shows up in `y`, so `e` grows, so the controller pushes back. It corrects errors it never predicted.
- **Model-error tolerance:** you don't need a perfect model. Even a rough controller that responds to error will drive `y` toward `r`, because it keeps correcting.
- **Drift rejection:** slow changes (a warming resistor, a draining battery) show up as error and get corrected automatically.

## The catch (the whole rest of the course)

Feedback is not free. Because the controller reacts to measurements, it also reacts to **measurement noise** — a jittery sensor makes a jittery command. And because there's always a delay between acting and seeing the result, high feedback gain can cause the controller to over-correct, then over-correct the over-correction, and **oscillate into instability**. Managing that trade — enough feedback to be robust, not so much that it rings — is what PID tuning (Week 3), pole placement (Week 7), and everything after are *for*.

**Takeaway:** open loop commands from the reference alone and is fragile; closed loop measures the output and corrects the error, which buys robustness at the price of noise sensitivity and possible instability. Almost all real control is closed loop.
