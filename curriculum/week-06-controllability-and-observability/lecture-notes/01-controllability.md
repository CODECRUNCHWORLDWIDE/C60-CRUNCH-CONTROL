# Lecture 1 — Controllability: can you steer it?

A system is **controllable** if, using the inputs, you can drive the state from any starting point to any desired point in finite time. If it's not, some part of the state is beyond your actuators' reach — no controller, however clever, can move it. This is the first go/no-go test of control design.

## The intuition first

Imagine two identical flywheels on the same shaft, driven by one motor. You can spin them up together, but you can never make one spin faster than the other — the single input can't address them independently. The "difference in their speeds" is an **uncontrollable mode**. The system is uncontrollable not because the motor is weak, but because of the *structure*: the input can't reach that combination of states.

## The controllability matrix

The formal test uses the **controllability matrix**. For an n-state system with matrices A and B:

```
𝒞 = [ B   AB   A²B   ...   Aⁿ⁻¹B ]
```

Stack B and its repeated products with A side by side (n blocks). The system is **controllable if and only if 𝒞 has full row rank n** — its rows span the whole state space.

```python
import numpy as np
def controllability(A, B):
    n = A.shape[0]
    C = B
    AkB = B
    for _ in range(1, n):
        AkB = A @ AkB
        C = np.hstack([C, AkB])
    return C, np.linalg.matrix_rank(C)
```

If `rank(𝒞) = n`, controllable — every state direction is reachable. If `rank(𝒞) < n`, the deficiency `n − rank` tells you how many independent directions you *cannot* control.

## Why this matrix?

`B` is the directions the input pushes *directly*. `AB` is where those pushes go one instant later (propagated by the dynamics). `A²B` the instant after that, and so on. Together they span every direction the input can *eventually* influence through the dynamics. If that span is the whole space, you can steer anywhere. It's a beautifully concrete idea: reachable directions accumulate through the dynamics.

## What to do with an uncontrollable system

Uncontrollability is usually a design smell pointing at a fix:
- **Add an actuator** — a second input (another column in B) often restores controllability by giving the uncontrollable mode a handle.
- **Accept it if the mode is stable** — an uncontrollable mode that decays on its own (a stable eigenvalue) may be harmless; you just can't *actively* shape it. This weaker condition is called **stabilizability**: the uncontrollable part is at least stable.
- **Redesign the plant** — sometimes the physical layout itself must change.

```mermaid
flowchart TD
  A["System is uncontrollable"] --> B{"Is the uncontrollable mode stable"}
  B -->|"Yes"| C["Accept it - stabilizability holds"]
  B -->|"No"| D{"Can you add an actuator"}
  D -->|"Yes"| E["Add input - often restores controllability"]
  D -->|"No"| F["Redesign the plant"]
```
*Diagnosing and fixing an uncontrollable mode.*

## The stakes for Week 7

Pole placement — putting the closed-loop poles exactly where you want — is possible **if and only if the system is controllable**. So this test is literally the precondition for next week. Run it first; if it fails, no gain matrix exists that places all the poles.

**Takeaway:** controllable = the inputs can steer the state anywhere. Test it by `rank([B AB A²B … Aⁿ⁻¹B]) = n`. Uncontrollable modes are unreachable by any controller; the usual fix is another actuator. Controllability is the precondition for pole placement.
