# Lecture 3 — Diagnosing structure, and the weaker cousins

The rank test gives a yes/no, but the engineering value is in *why* a system fails and what the failure implies. This lecture makes controllability and observability into diagnostic tools, not just checkboxes.

## Reading the failure

When `rank(𝒞) < n`, decompose the state into a controllable part and an uncontrollable part (the **Kalman decomposition** does this formally). The uncontrollable subspace is the set of state directions your inputs can never reach. Often it corresponds to a physical symmetry — like the equal-flywheels example, where the uncontrollable direction is "the difference between the two." Recognizing that symmetry tells you *exactly* what actuator would fix it.

## The four combinations

A general system splits into four parts by whether each mode is controllable and observable:
- **Controllable & observable** — the "good" part; you can steer it and see it. Control design works here.
- **Controllable, not observable** — you can move it but can't confirm where it is.
- **Observable, not controllable** — you can see it but can't influence it.
- **Neither** — invisible and untouchable.

Only the controllable-and-observable part is fully manageable. The rest must be *stable* on its own, or the system is a lost cause.

```mermaid
flowchart TD
  A["Mode in the system"] --> B{"Controllable"}
  B -->|"Yes"| C{"Observable"}
  B -->|"No"| D{"Observable"}
  C -->|"Yes"| E["Controllable and observable - fully manageable"]
  C -->|"No"| F["Controllable not observable - can move it but not see it"]
  D -->|"Yes"| G["Observable not controllable - can see it but not move it"]
  D -->|"No"| H["Neither - invisible and untouchable"]
```
*The four-way split of state directions by controllability and observability.*

## Stabilizability and detectability: the weaker sufficient conditions

Full controllability is often more than you need. What you truly require for a *safe* controller is **stabilizability**: every unstable mode is controllable (you can at least keep it from blowing up, even if you can't shape every stable mode). Likewise, **detectability** is the estimation-side minimum: every unstable mode is observable. These weaker conditions are what practical designs check when full controllability/observability is unavailable — you don't need to command a harmless decaying mode, you just must not let an unstable one escape.

## A numerical caution

The rank test is exact in theory but delicate in floating point. A system can be *nearly* uncontrollable — technically full rank, but with the controllability matrix badly conditioned, meaning the uncontrollable mode is *almost* unreachable. Then a controller exists on paper but demands enormous, unrealistic gains to move that weak mode. Check not just the rank but the **conditioning** (e.g. singular values of 𝒞): a tiny smallest singular value warns that control authority over some direction is effectively negligible. This is honesty about the *degree* of controllability, not just its presence.

```python
sv = np.linalg.svd(C_matrix, compute_uv=False)
print("controllability singular values:", sv)   # a tiny one => weakly controllable
```

## The workflow this sets up

For any control project, the disciplined first steps are now: (1) model in state space, (2) test controllability — can I even steer this? (3) test observability — can I even see the state? Only then design the controller and estimator. Skipping these tests means possibly spending days designing something that provably cannot work.

**Takeaway:** the rank tests are go/no-go, but the *why* points to fixes (an actuator, a sensor, or a redesign). Stabilizability and detectability are the weaker, practical minimums (unstable modes must be controllable and observable). Watch conditioning, not just rank — near-uncontrollable is a real, dangerous gray zone.
