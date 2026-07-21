# Lecture 1 — What control is, and why modeling comes first

Control engineering is the discipline of making a dynamic system do what you want. A drone holds altitude in wind, a thermostat holds a room at 21°C, a cruise control holds 100 km/h up a hill. In every case something *wants* to drift — gravity, heat loss, a slope — and a controller pushes back. This course teaches you to design that push.

## The three objects

Every control problem has the same three pieces, and naming them cleanly now saves confusion for twelve weeks:

- **The plant** — the thing being controlled (the drone, the room, the car). It obeys physics you don't get to change.
- **The controller** — the logic you *do* design. It reads measurements and decides what command to send.
- **The signals** — the reference `r` (what you want), the output `y` (what you got), the error `e = r − y`, and the control input `u` (what the controller commands).

```mermaid
flowchart LR
  R["Reference r"] --> E["Error e"]
  Y["Output y"] --> E
  E --> C["Controller"]
  C --> U["Control input u"]
  U --> P["Plant"]
  P --> Y
```
*The feedback loop: the controller compares reference and output, then commands the plant.*

## Why modeling comes before control

You cannot control what you cannot predict. A controller is a bet about how the plant will respond to a command, and a bet needs a model. So Week 1 is entirely about turning physical systems into equations you can simulate. Everything after this — PID, state-space, LQR, Kalman, MPC — is a different strategy for choosing `u`, and every one of them is designed *against a model*.

## What a model is

A model is a differential equation (or a set of them) that says how the system's state changes over time. For a mass on a spring, the model is Newton's second law written for that mass. For a heating tank, it's an energy balance. The model is never perfect — it ignores friction you didn't measure, flex you can't see — and a running theme of the course is *designing controllers that work anyway*, because the model is approximate.

## Continuous time, for now

Physical systems evolve in continuous time: position is defined at every instant, not just on a clock tick. So we start with continuous differential equations `ẋ = f(x, u)`, where `ẋ` means "the time derivative of the state." Real controllers run on a digital computer that samples on a clock — we handle that reality in Week 11. Learning the continuous idea first is the right order: the discrete version is an approximation of it.

## The honesty rule starts now

Because control code moves real things, "it ran without error" is never enough. From day one, hold yourself to: *can I show the trajectory, and does it match what physics predicts?* A simulation that gives a physically impossible answer (energy appearing from nowhere, a stable spring that never stops) is telling you the model or the integrator is wrong. Trust the physics, debug the code.

**Takeaway:** control = plant + controller + signals, and it all rests on a model. This week you build the model and the simulator; every later week designs the controller that acts on it.
