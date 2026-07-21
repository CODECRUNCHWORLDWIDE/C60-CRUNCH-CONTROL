# Lecture 2 — Damping, natural frequency, and the shape of the response

Most systems you'll design for behave, near their dominant dynamics, like a **second-order system**. Its response is governed by just two numbers, and memorizing their meaning lets you predict a step response's shape from the poles alone.

## The canonical second-order form

Any second-order transfer function can be written:

```
G(s) = ωn² / (s² + 2·ζ·ωn·s + ωn²)
```

- **ωn** (omega-n) — the **natural frequency**: how fast the system's dynamics are, in rad/s. Bigger ωn = faster response.
- **ζ** (zeta) — the **damping ratio**: dimensionless, how oscillatory the response is.

For the mass-spring-damper, matching terms: `ωn = √(k/m)` and `ζ = b / (2·√(k·m))`. So the physical parameters map directly onto these two.

## The four damping regimes

- **ζ = 0 (undamped):** poles are pure imaginary `±jωn`. Oscillates forever, never settles. (An ideal spring with no friction.)
- **0 < ζ < 1 (underdamped):** complex poles `−ζωn ± jωn√(1−ζ²)`. Overshoots then rings down. The common, useful case.
- **ζ = 1 (critically damped):** repeated real pole `−ωn`. Fastest approach *without* overshoot.
- **ζ > 1 (overdamped):** two distinct real poles. No overshoot, but sluggish.

```mermaid
flowchart TD
  A["Damping ratio zeta"] --> B{"Value of zeta"}
  B -->|"equals 0"| C["Undamped - pure imaginary poles - oscillates forever"]
  B -->|"between 0 and 1"| D["Underdamped - complex poles - overshoot then rings down"]
  B -->|"equals 1"| E["Critically damped - repeated real pole - fastest no overshoot"]
  B -->|"greater than 1"| F["Overdamped - two real poles - no overshoot but sluggish"]
```
*The four damping regimes, keyed off the value of zeta.*

## The formulas you'll actually use

For an underdamped second-order system, the step-response metrics come straight from ζ and ωn:

- **Percent overshoot:** `PO = 100·exp(−ζπ / √(1−ζ²))`. Depends *only* on ζ. ζ = 0.7 → ~5% overshoot; ζ = 0.5 → ~16%; ζ = 0.3 → ~37%.
- **Settling time (2%):** `ts ≈ 4 / (ζ·ωn)` — set by the real part of the poles (the decay rate `σ = ζ·ωn`).
- **Peak time:** `tp = π / (ωn·√(1−ζ²))`.
- **Rise time:** roughly `1.8 / ωn` for ζ ≈ 0.7.

## The design sweet spot

ζ ≈ 0.7 is the classic target: about 5% overshoot, fast rise, quick settling — a good balance for most systems. Higher ζ is safer but slower; lower ζ is faster but rings. When someone says "I want a well-damped response," they usually mean ζ around 0.6–0.8.

## Reading poles as metrics

Now the poles you plotted last lecture *are* the metrics. The real part `σ = ζωn` sets settling time (`ts ≈ 4/σ`). The angle of the pole from the negative real axis sets ζ (straight left = ζ=1, no overshoot; toward the imaginary axis = low ζ, lots of overshoot). You can look at a pole plot and estimate overshoot and settling time by eye.

```python
wn = np.sqrt(k/m)
zeta = b / (2*np.sqrt(k*m))
overshoot = 100*np.exp(-zeta*np.pi/np.sqrt(1-zeta**2))
ts = 4/(zeta*wn)
```

**Takeaway:** near their dominant behavior, systems are second-order, described by ωn (speed) and ζ (oscillation). Overshoot depends only on ζ; settling time on ζωn (the pole's real part). ζ ≈ 0.7 is the usual sweet spot. Poles and metrics are two views of the same thing.
