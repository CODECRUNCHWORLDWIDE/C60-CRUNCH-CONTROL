# Lecture 2 — Observability: can you see it?

A system is **observable** if you can reconstruct the entire internal state from the measured outputs (over some time interval). If it's not, some part of the state is invisible to your sensors — no estimator can recover it. This is the go/no-go test for state estimation, the mirror image of controllability.

## The intuition

Suppose you measure only a cart's position, not its velocity. Can you still know the velocity? Yes — velocity is the rate of change of position, so watching position *over time* reveals it. The state is observable from position alone. But now imagine two decoupled subsystems where the sensor only ever sees the first: the second's state leaves no trace in the measurement — **unobservable**.

## The observability matrix

The formal test uses the **observability matrix**. For matrices A and C:

```
𝒪 = [ C          ]
    [ CA         ]
    [ CA²        ]
    [ ...        ]
    [ CAⁿ⁻¹      ]
```

Stack C and its repeated products *on the left* with A, vertically (n blocks). The system is **observable if and only if 𝒪 has full column rank n**.

```python
def observability(A, C):
    n = A.shape[0]
    O = C
    CAk = C
    for _ in range(1, n):
        CAk = CAk @ A
        O = np.vstack([O, CAk])
    return O, np.linalg.matrix_rank(O)
```

## The beautiful duality

Notice the symmetry: controllability uses `[B AB A²B …]`; observability uses `[C; CA; CA²; …]`. In fact, **a system (A, C) is observable if and only if the system (Aᵀ, Cᵀ) is controllable.** Observability is controllability of the transposed system. This **duality** runs through all of control: every result about steering has a mirror about estimating. It's why the observer design of Week 8 reuses the pole-placement math of Week 7, transposed.

```mermaid
flowchart LR
  A["Observability of A and C"] -->|"transpose"| B["Controllability of A transpose and C transpose"]
  B -->|"same rank test reused"| C["Observer design reuses pole placement math"]
```
*Observability of a system equals controllability of its transpose - the duality behind Week 8's observer design.*

## Why the matrix works

`C` is what you see now. `CA` relates to how the measurement changes (its derivative involves `CA·x`). `CA²` the next derivative, and so on. Stacking the measurement and its derivatives, if together they pin down all n state components, you can solve for the state. If some state direction never appears in `C, CA, CA², …`, it's invisible — unobservable.

## What to do with an unobservable system

- **Add a sensor** — a new row in C often makes the hidden mode visible.
- **Accept it if the mode is stable** — an unobservable but stable mode decays away and may not need watching. This weaker condition is **detectability** (the unobservable part is stable), the estimation-side analog of stabilizability.

## The stakes for Week 8

Observer and Kalman-filter design require observability (or at least detectability). You can only estimate what leaves a fingerprint in the measurements. So, as with controllability last lecture, run this test *before* trying to build an estimator.

**Takeaway:** observable = the outputs let you reconstruct the full state. Test it by `rank([C; CA; …; CAⁿ⁻¹]) = n`. Unobservable modes are invisible to any estimator; the fix is usually another sensor. Observability is the dual of controllability and the precondition for state estimation.
