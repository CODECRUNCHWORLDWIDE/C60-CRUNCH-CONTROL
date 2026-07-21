# Lecture 2 — Implementing PID in discrete time

Real controllers run on a computer that ticks at a fixed sample time `dt`. So the continuous integral and derivative become simple discrete approximations. Building this cleanly now pays off when we do proper digital control in Week 11.

## Discretizing the terms

- **Integral** — a running sum: `integral += e · dt`. Each tick adds the current error times the time step (a rectangle of area under the error curve).
- **Derivative** — a finite difference: `derivative = (e − e_prev) / dt`. The change in error divided by the time step.

## A clean PID class

```python
class PID:
    def __init__(self, Kp, Ki, Kd, dt):
        self.Kp, self.Ki, self.Kd, self.dt = Kp, Ki, Kd, dt
        self.integral = 0.0
        self.e_prev = 0.0
    def step(self, r, y):
        e = r - y
        self.integral += e * self.dt
        derivative = (e - self.e_prev) / self.dt
        u = self.Kp*e + self.Ki*self.integral + self.Kd*derivative
        self.e_prev = e
        return u
```

That's a working PID. Call `step(r, y)` every `dt` seconds with the current reference and measurement; it returns the command. The controller carries two pieces of memory between calls: the accumulated `integral` and the previous error `e_prev`.

## Using it on the plant

```python
pid = PID(Kp=8.0, Ki=6.0, Kd=3.0, dt=0.01)
x = np.array([0.0, 0.0])
for i in range(N):
    u = pid.step(r=1.0, y=x[0])            # controller sees position
    x = x + dt * deriv(x, u)               # plant advances one step
```

The loop is the whole of control: measure, compute command, apply, advance, repeat. Everything else in this course is a smarter `pid.step`.

```mermaid
flowchart LR
  A["Measure r and y"] --> B["Compute u with pid step"]
  B --> C["Apply u to plant"]
  C --> D["Advance plant one step"]
  D --> A
```
*The control loop repeats measure, compute, apply, advance every tick of dt.*

## The sample time matters

If `dt` is too large relative to the plant's dynamics, the discrete approximation of the integral and derivative gets crude and the loop can go unstable even with gains that would be fine in continuous time. Rule of thumb: sample at least 10–20× faster than the fastest dynamics you care about. Week 11 makes this precise; for now, keep `dt` small.

## Units and bookkeeping

`Kp`, `Ki`, `Kd` have different units, and their effective strength depends on `dt` through the integral and derivative. A common cleaner form folds `dt` into the gains or uses `Ki` in "per second" terms. Whatever convention you pick, be consistent — a surprising number of PID bugs are just a `dt` in the wrong place.

**Takeaway:** discrete PID is the continuous formula with `integral += e·dt` and `derivative = (e − e_prev)/dt`. A dozen lines gives a working controller; the loop is measure → compute → apply → advance. Keep the sample time small relative to the dynamics.
