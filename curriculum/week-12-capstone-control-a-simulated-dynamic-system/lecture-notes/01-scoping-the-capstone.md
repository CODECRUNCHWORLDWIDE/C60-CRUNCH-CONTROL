# Lecture 1 — Scoping a control project you can finish and trust

The most common capstone failure is not a weak controller — it's a project scoped so large or vague it can't be finished or validated. This lecture is about choosing a project you can take all the way to *trustworthy*.

## Pick a plant you can model and simulate

Choose a system whose physics you can write down and simulate on your laptop. Good capstone plants share three traits: **known dynamics** (you can derive `ẋ = f(x, u)`), **a clear control goal** (balance it, track a setpoint, reject a disturbance), and **interesting-but-tractable difficulty** (unstable, nonlinear, constrained, or multi-variable — but not all four at maximum). Proven choices:

- **Inverted pendulum on a cart** — unstable, nonlinear, the classic. Balance and/or swing-up.
- **Quadrotor altitude + attitude** (planar) — multi-variable, coupled, a taste of real robotics.
- **DC motor speed/position** — clean, real, great for PID vs. LQR comparison and digital implementation.
- **Two-tank level system** — constrained, a natural fit for MPC.
- **Cruise control on a hill** — disturbance rejection, relatable, good for showing integral action.

## Write the specification first — with numbers

Before designing anything, write down what "working" means, quantitatively. A specification is numbers: settling time < X seconds, overshoot < Y%, steady-state error < Z, reject a disturbance of size D within time T, all while `|u| ≤ u_max` and `|state| ≤ limits`. Without a numeric spec, you can't know when you're done and neither can a reviewer. The spec is the contract your validation checks against.

## Decide what the controller must survive

Real specifications include the *conditions*: What disturbances act (wind, load changes, a bump)? How noisy is the sensor? What are the actuator limits? What model error should it tolerate? Name these up front — they define the validation you'll run, and designing while ignoring them is how simulators lie.

## Choose the controller to fit the plant

You now have a toolbox; pick deliberately:
- **PID** — unconstrained, single-variable, model-light. The right first choice for a motor or a simple loop; a strong baseline everywhere.
- **LQR / pole placement** — multi-state, you can measure the state (or estimate it), no hard constraints. The pendulum, the quadrotor.
- **Observer + LQR (LQG)** — as above but you can't measure the full state.
- **MPC** — hard constraints that genuinely bind, adequate model and compute. The tanks, a constrained motor.

```mermaid
flowchart TD
  A["Plant to control"] --> B{"Hard constraints bind"}
  B -->|Yes| C["MPC"]
  B -->|No| D{"Can measure full state"}
  D -->|No| E["Observer plus LQR - LQG"]
  D -->|Yes| F{"Single variable and model light"}
  F -->|Yes| G["PID"]
  F -->|No| H["LQR or pole placement"]
```
*Picking a controller family from what the plant actually demands.*

Justify your choice in writing. "I used LQR because the plant is a controllable 4-state system with full-state estimation and no hard constraints" is the sentence a reviewer wants.

## De-risk with a skeleton first

Get the *whole* pipeline working early on a simple version — model, a basic controller, one validation plot — before you perfect any part. A crude end-to-end loop that runs proves the structure; then you improve the controller, add estimation, harden for digital. This is the same de-risking discipline good engineers use everywhere.

**Takeaway:** choose a plant you can model and simulate, write a numeric specification *and* its operating conditions before designing, pick the controller that fits the plant (and justify it), and get a crude end-to-end pipeline running early. Scope for finished-and-validated, not maximal.
