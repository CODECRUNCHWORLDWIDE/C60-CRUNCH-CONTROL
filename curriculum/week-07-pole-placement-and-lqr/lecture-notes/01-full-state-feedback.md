# Lecture 1 — Full-state feedback and pole placement

If you can measure the entire state `x`, you can build the most powerful linear controller: **full-state feedback**, `u = −Kx`. This single idea lets you place every closed-loop pole — provided the system is controllable (Week 6's gate).

## The control law

Instead of feeding back one output, feed back *all* states, each with its own gain:

```
u = −K·x          K is a 1×n row (for one input) of gains, one per state
```

The minus sign makes it a *restoring* action: push against the state to drive it toward zero. (To track a nonzero reference, you add a feedforward term; for now, regulate to zero.)

## The closed-loop dynamics

Substitute `u = −Kx` into `ẋ = Ax + Bu`:

```
ẋ = Ax + B(−Kx) = (A − BK)·x
```

The closed-loop system matrix is **A − BK**. Its eigenvalues are the closed-loop poles — and by choosing `K`, you choose them. That's the whole game: pick where you want the poles, then find the `K` that puts the eigenvalues of `A − BK` there.

## Placing the poles

Given desired pole locations (say `p₁, p₂, …, pₙ`), the desired characteristic polynomial is `(s − p₁)(s − p₂)…(s − pₙ)`. You need `K` such that `det(sI − (A − BK))` equals that polynomial. For a 2-state system you can match coefficients by hand (exactly the trick from Week 4). For larger systems, use the algorithm:

```python
from scipy.signal import place_poles
desired = [-2+2j, -2-2j]              # where you want the closed-loop poles
K = place_poles(A, B, desired).gain_matrix
```

`place_poles` returns the `K` that places the eigenvalues of `A − BK` at your chosen locations. **This works if and only if (A, B) is controllable** — which is why Week 6 came first.

## Choosing pole locations

Use everything from Week 4: put the dominant poles at a `ζ ≈ 0.7` angle for ~5% overshoot, at a real part `σ` giving your desired settling time (`ts ≈ 4/σ`). Put any extra poles further left so they're non-dominant. Faster poles (further left) mean faster response but larger control effort `u` — the perennial trade.

## The catch that motivates LQR

For 2 or 3 states, choosing poles is manageable. For 6, 10, 20 states — a real robot — you have that many poles to place, they interact, and 'good' locations aren't obvious. Placing them by intuition becomes guesswork, and aggressive placements demand huge, actuator-saturating gains. There *should* be a principled way to choose. There is: LQR, next lecture.

## Verify with eigenvalues

After computing `K`, always confirm: `np.linalg.eigvals(A - B@K)` should return your desired poles. Then simulate the closed loop `ẋ = (A − BK)x` from a disturbed initial state and watch it return to zero. If the eigenvalues are right but the response is bad, your *pole choice* was bad — not your math.

```mermaid
flowchart TD
  A["Choose desired pole locations"] --> B["Compute K with place_poles"]
  B --> C["Check eigenvalues of A minus BK"]
  C -->|"Poles match"| D["Simulate closed-loop response"]
  C -->|"Mismatch"| B
  D -->|"Response good"| E["Done"]
  D -->|"Response poor"| A
```
*The pole-placement design loop: pick poles, compute the gain, verify the eigenvalues, then judge the actual response before calling it done.*

**Takeaway:** full-state feedback u = −Kx gives closed-loop dynamics ẋ = (A − BK)x, and K places the poles anywhere for a controllable system. Choose locations with the Week-4 ζ/ωn logic. But placing many interacting poles by hand is hard — which is exactly what LQR solves.
