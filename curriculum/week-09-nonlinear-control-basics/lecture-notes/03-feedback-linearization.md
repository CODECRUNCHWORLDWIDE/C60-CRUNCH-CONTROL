# Lecture 3 — Feedback linearization and other nonlinear tools

Linearization *approximates* away nonlinearity; **feedback linearization** *cancels* it exactly. If you know the nonlinearity, you can use the controller to subtract it, leaving a clean linear system to control with your Week-7 tools. This lecture covers that plus the nonlinear phenomena you must recognize.

## The cancellation idea

Suppose a system is `ẍ = φ(x, ẋ) + u`, where `φ` is a known nonlinearity (gravity, a nonlinear spring). Choose the control input to *cancel* `φ` and *inject* the linear behavior you want:

```
u = −φ(x, ẋ) + v
```

Substituting: `ẍ = φ − φ + v = v`. The nonlinearity is gone — the system now looks like a double integrator `ẍ = v`, which you control with a simple linear law `v = −Kx` (Week 7). You've turned a nonlinear plant into a linear one by *feedback*.

```mermaid
flowchart LR
  V["Desired input v"] --> Sum["Controller u equals negative phi plus v"]
  X["Measured state x"] --> Phi["Compute phi of x"]
  Phi --> Sum
  Sum --> Plant["Nonlinear plant x double dot equals phi plus u"]
  Plant --> Out["Net result x double dot equals v"]
```
*Feedback linearization: the controller measures x, computes and subtracts the known nonlinearity phi, leaving a clean double integrator.*

## Example: the pendulum, exactly

For `θ̈ = −(g/ℓ)sin(θ) + u`, choose `u = (g/ℓ)sin(θ) + v`. Now `θ̈ = v` exactly, at *all* angles — no small-angle approximation. Design `v` with LQR and you can swing the pendulum anywhere, not just balance it near upright. This is **computed torque control**, the backbone of robot-arm control, where the controller cancels the arm's known gravity and inertia terms.

## The catches

Feedback linearization is powerful but demanding:
- **You must know the nonlinearity accurately.** You're canceling `φ` with `−φ`; if your model of `φ` is wrong, the cancellation is imperfect and residual nonlinearity remains. It's model-hungry, the opposite of PID's model-freedom.
- **It can demand large control effort.** Canceling a strong nonlinearity may need more actuator authority than you have — and a saturating actuator breaks the cancellation.
- **It requires the input to actually reach the nonlinearity** (a controllability-like condition, and the system must have no problematic internal dynamics).

## Gain scheduling: a practical middle ground

Between pure linearization (one operating point) and feedback linearization (exact cancellation) sits **gain scheduling**: linearize at *several* operating points, design a linear controller for each, and switch or blend between them based on the current state. A jet's autopilot uses different gains at different speeds and altitudes. It's how much of real aerospace and automotive control handles nonlinearity — pragmatic, not elegant, and very effective.

## Nonlinear phenomena to recognize

Linear intuition misses behaviors that only nonlinear systems show:
- **Multiple equilibria** — a nonlinear system can have several rest states (pendulum up and down); which one you converge to depends on where you start.
- **Limit cycles** — self-sustained oscillations at a fixed amplitude (a heartbeat, an oscillator circuit) that no linear system produces.
- **Finite escape time** — some nonlinear systems blow up to infinity in *finite* time, not just asymptotically.
- **Sensitivity to initial conditions (chaos)** — nearby starts diverging exponentially, making long-term prediction impossible.

Recognizing these tells you when linear tools are fundamentally insufficient and a genuinely nonlinear approach is required.

**Takeaway:** feedback linearization cancels a *known* nonlinearity (u = −φ + v) to expose a linear system you control normally — exact but model-hungry and effort-hungry. Gain scheduling (linearize at many points, switch gains) is the pragmatic real-world middle ground. Learn to recognize multiple equilibria, limit cycles, and chaos — signs that linear intuition has run out.
