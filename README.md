# C60 · Crunch Control

> A free, open-source 12-week course that builds control systems from the differential equation up — modeling, feedback, PID, state-space, LQR, Kalman filtering, and MPC — every controller simulated by hand in Python before you trust it on anything that moves.

[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](LICENSE)
[![Python · NumPy · SciPy](https://img.shields.io/badge/stack-Python_·_NumPy_·_SciPy-6366F1.svg)](#stack)
[![Built in the open](https://img.shields.io/badge/built-in%20the%20open-6366F1.svg)](https://github.com/CODECRUNCHWORLDWIDE)

C60 is a Tier-2 control-systems course, sized long (12 weeks) because it goes the whole way — from "what is a differential equation and why does it describe a moving thing?" to designing, tuning, and validating PID, state-feedback, optimal (LQR), estimating (Kalman), and predictive (MPC) controllers. You will **simulate every system by hand** — integrating the dynamics yourself — before you reach for a black-box solver, so a step response is never a mystery. Everything is in **Python + NumPy + SciPy**, runs on a laptop, and pairs naturally with [C53 Crunch Nets](../C53-CRUNCH-NETS/) for learned dynamics, [C5 Crunch AI & Data Science](../C5-CRUNCH-AI-DATA-SCIENCE/) for the signals and data, and [C28 Crunch MLOps](../C28-CRUNCH-MLOPS/) for shipping the loop onto real hardware.

---

## Pathway summary

- **Full-time:** 12 weeks · ~24 hrs/week · ~288 hours
- **Working-engineer pace:** 6 months · ~12 hrs/week
- **Evening pace:** 12 months · ~6 hrs/week

See [`SYLLABUS.md`](SYLLABUS.md).

---

## What you will be able to do at the end of 12 weeks

- **Model a physical system:** turn a free-body diagram or an energy balance into a differential equation, then into a transfer function and a state-space model — and simulate it.
- **Reason about feedback:** explain what closing the loop buys you, why it can also destabilize, and how sensor noise and delay set the limits.
- **Design and tune a PID controller:** understand each term, tune it by method and by hand, and defend the trade-offs you chose.
- **Read a system's response:** connect poles, damping, rise time, overshoot, and settling time — and predict behavior before you simulate it.
- **Work in state space:** build, simulate, and analyze multi-state systems, and test controllability and observability.
- **Place poles and design LQR:** put a system's closed-loop poles where you want them, then let a cost function choose them optimally.
- **Estimate hidden state:** build a Luenberger observer and a Kalman filter, and fuse a noisy sensor with a model.
- **Handle nonlinearity and constraints:** linearize, reason about stability with Lyapunov ideas, and respect actuator limits with MPC.
- **Implement control digitally:** discretize a controller, choose a sample rate, and account for quantization, delay, and anti-windup on real hardware.
- **Do it honestly:** validate on a plant model you didn't tune against, report where the controller fails, and never ship a loop you can't prove is stable.

---

## The 12 weeks

| # | Week | Focus |
|---|------|-------|
| 1 | [Week 1 — Dynamical systems & modeling](curriculum/week-01-dynamical-systems-and-modeling/) | Turn physical systems into differential equations and simulate them numerically. |
| 2 | [Week 2 — Open vs closed loop & feedback](curriculum/week-02-open-vs-closed-loop-and-feedback/) | Understand what feedback buys you, and why closing the loop can also destabilize. |
| 3 | [Week 3 — PID control in depth](curriculum/week-03-pid-control-in-depth/) | Build a full PID controller, understand each term, and handle real-world pitfalls. |
| 4 | [Week 4 — System response & controller tuning](curriculum/week-04-system-response-and-controller-tuning/) | Connect poles and damping to rise time, overshoot, and settling; tune with intent. |
| 5 | [Week 5 — State-space representation](curriculum/week-05-state-space-representation/) | Represent systems as ẋ = Ax + Bu, y = Cx + Du; simulate and analyze with linear algebra. |
| 6 | [Week 6 — Controllability & observability](curriculum/week-06-controllability-and-observability/) | Ask whether a system can be steered and whether its state can be inferred. |
| 7 | [Week 7 — Pole placement & LQR](curriculum/week-07-pole-placement-and-lqr/) | Design full-state feedback: place poles by hand, then let a cost function choose optimally. |
| 8 | [Week 8 — Observers & the Kalman filter](curriculum/week-08-observers-and-the-kalman-filter/) | Estimate the hidden state you can't measure; fuse a noisy sensor with a model. |
| 9 | [Week 9 — Nonlinear control basics](curriculum/week-09-nonlinear-control-basics/) | Handle systems where superposition fails: linearize, use Lyapunov stability, and feedback linearization. |
| 10 | [Week 10 — Model predictive control (MPC)](curriculum/week-10-model-predictive-control/) | Optimize control over a receding horizon, respecting actuator and state constraints. |
| 11 | [Week 11 — Digital/discrete control & implementation](curriculum/week-11-digital-discrete-control-and-implementation/) | Move controllers onto a real digital clock: sampling, discretization, delay, and quantization. |
| 12 | [Week 12 — Capstone: control a simulated dynamic system](curriculum/week-12-capstone-control-a-simulated-dynamic-system/) | Model, design, tune, and validate a complete control solution for a system of your choice. |

---

## Stack

**Python 3.11+**, **NumPy**, **SciPy** (`scipy.integrate`, `scipy.signal`, `scipy.linalg`), **matplotlib**, and a notebook environment (Jupyter or VS Code). The optional **python-control** library appears in a few cross-checks, but every core idea is built with NumPy/SciPy first so nothing is hidden. Plants are small and simulated (a cart, a pendulum, a motor, a tank), so everything runs on a CPU in seconds. No paid tools, no hardware required — though everything here transfers directly to a real robot or motor when you have one.

## How each week is structured

Every week ships the same parts: **lecture notes** (the ideas), **exercises**
(guided, one concept each), **challenges** (open-ended, you make the calls), a
**mini-project** (the week's real build), a **quiz** (check yourself), and
**homework + resources**. Do them in that order.

## Ethics & honest practice

Control code moves real things — motors, valves, vehicles, drug pumps — so a bug is not a wrong pixel, it is a hazard. Three rules run through this course: **(1) Prove stability before you ship** — a loop that "looks fine" in one simulation is not validated; show the poles, the margins, and behavior under disturbance and noise. **(2) Respect the actuator and the human** — every real actuator saturates and every loop can fail; design for the limit and for a safe failure, never assume ideal hardware. **(3) Report where it breaks** — every controller in this course names its operating envelope and what happens outside it. Capability without a stability proof is not engineering; it is a gamble with someone else's safety.

---

_Part of [Code Crunch Worldwide](https://github.com/CODECRUNCHWORLDWIDE) — free, open-source, built in the open._
