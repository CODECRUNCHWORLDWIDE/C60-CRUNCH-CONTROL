# Lecture 3 — Horizon, feasibility, and stability

MPC is powerful but has failure modes you must design against: the horizon is a genuine trade-off, the optimization can become *infeasible*, and finite-horizon optimization doesn't automatically give stability. This lecture is the engineering judgment that separates a demo MPC from a deployable one.

## The horizon trade-off

The prediction horizon `N` is MPC's central knob:
- **Too short:** the controller is myopic — it can't see a constraint or a disturbance coming until too late, and may make greedy moves it later regrets. A too-short horizon can even destabilize.
- **Too long:** each QP has more variables, so it's slower to solve — and beyond the plant's relevant time scale, extra horizon adds cost without benefit.
- **Rule of thumb:** the horizon should cover at least the plant's dominant settling time, so the controller sees the consequences of its actions play out. Then extend as compute allows.

## Feasibility: when there's no valid answer

Because MPC enforces hard constraints, the optimization can be **infeasible** — no control sequence satisfies every constraint from the current state. Imagine a cart already moving too fast toward the end of a too-short track: no braking sequence keeps it on the track, so the QP has no solution. An infeasible MPC has *no control to apply* — a serious failure.

Fixes:
- **Soft constraints:** allow state constraints to be violated at a heavy penalty (a "slack" variable in the cost) rather than as hard limits. The controller then does its best instead of failing outright — usually the right choice for state constraints (input constraints stay hard, since the actuator physically cannot exceed them).
- **Recursive feasibility:** design the terminal cost and a terminal constraint set so that if a solution exists now, one is guaranteed to exist next step. This is the formal way MPC guarantees it never paints itself into a corner.

## Stability doesn't come free

Minimizing a finite-horizon cost does *not* automatically make the closed loop stable — a myopic horizon can optimize the near future while walking toward long-term ruin. MPC stability theory provides ingredients that *do* guarantee it:
- A **terminal cost** equal to the infinite-horizon (LQR) cost-to-go, so the finite horizon accounts for everything beyond it.
- A **terminal constraint** forcing the horizon to end in a region where a known stabilizing controller takes over.

With these, you can prove the MPC closed loop is stable. In practice, a terminal cost set to the LQR `P` plus a sufficiently long horizon is usually enough — but know that stability is something you *arrange*, not something you get for free.

## When to use MPC (and when not)

**Use MPC when:** you have hard constraints that matter (actuator or state limits), a decent model, a multi-variable or coupled plant, and enough compute to solve a QP each step. It shines exactly where LQR's ignore-the-limits assumption breaks.

**Prefer simpler control when:** the plant is unconstrained or the limits rarely bind (LQR/PID is far cheaper), compute is tiny (an 8-bit microcontroller can't solve a QP at 1 kHz), or you lack a trustworthy model (MPC is model-hungry; a well-tuned PID may beat a badly-modeled MPC).

```mermaid
flowchart TD
  A["Do hard constraints matter"] -->|Yes| B["Is a trustworthy model available"]
  A -->|No| F["Prefer LQR or PID"]
  B -->|Yes| C["Enough compute for a QP each step"]
  B -->|No| F
  C -->|Yes| D["Use MPC"]
  C -->|No| F
```
*Deciding whether MPC earns its keep, or a simpler controller suffices.*

## The honest summary

MPC is the most capable controller in this course and the most demanding: it needs a model, real-time optimization, and careful design for feasibility and stability. Used where its strengths fit — constrained, multi-variable, adequately modeled, adequately resourced — it's unmatched. Reaching for it reflexively on a simple loop is over-engineering.

**Takeaway:** the horizon trades foresight against solve time (cover at least the settling time). Hard constraints can make the QP infeasible — use soft state constraints and recursive-feasibility design. Finite-horizon optimization isn't automatically stable — arrange it with a terminal cost (LQR cost-to-go) and terminal set. Use MPC when constraints matter and you can afford it; don't over-engineer simple loops.
