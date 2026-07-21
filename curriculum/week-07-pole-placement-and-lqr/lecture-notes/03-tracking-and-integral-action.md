# Lecture 3 — Tracking references and rejecting steady disturbances

Pure LQR and pole placement *regulate* the state to zero. Real tasks want to *track* a nonzero reference and reject steady disturbances with no offset. This lecture completes the design so it's usable.

## The reference-tracking problem

`u = −Kx` drives `x → 0`. To hold `x` at a nonzero setpoint `x_ref` (e.g. cart at position 1), you need a command that doesn't vanish there. The clean fix is a **feedforward** plus feedback:

```
u = −K·(x − x_ref) + u_ref
```

where `u_ref` is the steady input that holds `x_ref` (found from `0 = A·x_ref + B·u_ref`). For output tracking, a **reference gain** `N` scales the reference so the output settles exactly at the target:

```
u = −K·x + N·r
```

with `N` chosen so the DC gain from `r` to `y` is 1. You compute `N` from `A, B, C, K` (a small linear solve).

## The steady-state error problem returns

Feedforward assumes a perfect model. If the model is slightly wrong, or a constant disturbance acts, `u_ref` is off and a steady-state error creeps back — exactly the Week-2 problem. The robust fix is the same as PID's: **integral action**.

## Integral action in state space

Augment the state with the **integral of the tracking error**. Add a new state `x_i` with `ẋ_i = r − y = r − Cx`. The augmented system is:

```
[ẋ ]   [A   0] [x ]   [B]       [0]
[ẋ_i] = [−C  0] [x_i] + [0]·u + [1]·r
```

Design LQR (or place poles) on this *augmented* system. The resulting controller `u = −Kx − K_i·x_i` includes an integral term that drives the steady-state tracking error to exactly zero, rejecting constant disturbances and model error — LQR's optimality plus PID's zero-offset guarantee, combined. This is the **LQI** (Linear Quadratic Integral) controller, a workhorse of real systems.

```mermaid
flowchart LR
  R["Reference r"] --> E["Tracking error r minus y"]
  Y["Output y"] --> E
  E --> XI["Integral state x_i"]
  X["State x"] --> U["u equals negative Kx minus Ki xi"]
  XI --> U
  U --> PLANT["Plant dynamics"]
  PLANT --> X
  PLANT --> Y
```
*Signal flow of the LQI controller: the integral of the tracking error joins state feedback to drive u.*

```python
# augmented matrices, then standard LQR on (A_aug, B_aug)
A_aug = np.block([[A, np.zeros((n,1))], [-C, np.zeros((1,1))]])
B_aug = np.vstack([B, np.zeros((1,1))])
P = solve_continuous_are(A_aug, B_aug, Q_aug, R)
K_aug = np.linalg.inv(R) @ B_aug.T @ P     # last entry is the integral gain
```

## The honest caveat

Integral action improves steady-state accuracy but adds a state and a pole, which can reduce damping and stability margin if weighted too aggressively. As always: design it, then *check the eigenvalues and the response*, and confirm the actuator effort is feasible. There is no free lunch — the integral state must be paid for in a slightly more delicate loop.

**Takeaway:** to track a reference, add feedforward (u_ref or a reference gain N); to reject constant disturbances and model error with zero offset, augment the state with the integral of the tracking error and design LQR on the augmented system (LQI). Then verify eigenvalues, response, and effort — integral action is powerful but not free.
