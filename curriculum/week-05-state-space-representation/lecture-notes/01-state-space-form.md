# Lecture 1 — The four matrices: A, B, C, D

State space writes a linear system as two matrix equations. Once you see the pattern, every linear system — one state or a hundred — fits the same template.

## The two equations

```
ẋ = A·x + B·u      (state equation: how the state evolves)
y = C·x + D·u      (output equation: what you measure)
```

- **x** — the **state vector** (length `n`): the system's full memory, exactly the states you defined in Week 1.
- **u** — the **input vector** (length `m`): the commands (one entry per actuator).
- **y** — the **output vector** (length `p`): what the sensors measure.
- **A** (`n×n`) — the **system matrix**: how states influence each other's rates. This matrix *is* the internal dynamics.
- **B** (`n×m`) — the **input matrix**: how inputs drive the states.
- **C** (`p×n`) — the **output matrix**: which states (or combinations) the sensors see.
- **D** (`p×m`) — the **feedthrough**: direct input-to-output path (often zero).

```mermaid
flowchart LR
  U["Input u"] --> Bm["B matrix"]
  Bm --> Sum["Sum"]
  Sum --> Int["Integrator"]
  Int --> X["State x"]
  X --> Am["A matrix"]
  Am --> Sum
  X --> Cm["C matrix"]
  U --> Dm["D matrix"]
  Cm --> Y["Output y"]
  Dm --> Y
```
*Signal flow of the state-space equations: inputs drive the state through B and A, outputs read out through C and D.*

## Deriving A and B for the spring

Recall the Week-1 state form for the mass-spring-damper with `x₁ = position`, `x₂ = velocity`:

```
ẋ₁ = x₂
ẋ₂ = (u − b·x₂ − k·x₁)/m = −(k/m)·x₁ − (b/m)·x₂ + (1/m)·u
```

Stack these into matrix form `ẋ = Ax + Bu`:

```
A = [[ 0,      1    ],        B = [[ 0   ],
     [ -k/m,  -b/m  ]]              [ 1/m ]]
```

Read `A`: row 1 says `ẋ₁ = x₂` (a 1 in the velocity column). Row 2 is Newton's law: position and velocity feeding into acceleration. `B` says the force enters only through the acceleration equation.

## Choosing C and D

If your sensor measures **position** only, `y = x₁`, so:

```
C = [[1, 0]]        D = [[0]]
```

If it measured velocity, `C = [[0, 1]]`. If it measured both, `C` is the 2×2 identity and `y` is the whole state. `C` is just "which states does the sensor see" written as a matrix.

## In code

```python
import numpy as np
m, b, k = 1.0, 0.4, 2.0
A = np.array([[0, 1], [-k/m, -b/m]])
B = np.array([[0], [1/m]])
C = np.array([[1, 0]])
D = np.array([[0]])
```

## Why the matrix form is powerful

Everything about a linear system is now a matrix property. Stability, response speed, whether you can control it (Week 6), whether you can estimate it (Week 6), and how to design an optimal controller (Week 7) all become questions about `A`, `B`, and `C`. Linear algebra becomes control engineering. And crucially, adding a second input or a tenth state changes only the matrix *sizes*, not the method — that's the scalability transfer functions lack.

**Takeaway:** state space is ẋ = Ax + Bu, y = Cx + Du. A holds the internal dynamics, B injects inputs, C selects outputs, D feeds through. Every linear system fits this template regardless of size — which is why modern control lives here.
