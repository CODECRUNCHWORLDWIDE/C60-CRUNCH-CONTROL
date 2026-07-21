# Lecture 2 — Choosing the sample rate and discrete stability

How fast must a digital controller run? And how do you check stability when the system lives on a clock? The answers — the sample-rate rules and the **unit circle** — are the core theory of digital control.

## The Nyquist floor

The absolute minimum: you must sample at least **twice the highest frequency** in the signal (the Nyquist–Shannon theorem), or you get **aliasing** — high frequencies masquerading as low ones, corrupting your measurement irrecoverably. But twice is a floor for *reconstruction*, not a good rate for *control*.

## The control rule of thumb

For control, sample **much faster** than the plant's dynamics — a common guideline is **10 to 30 times the closed-loop bandwidth** (roughly, 10–30× faster than your desired response speed). At that rate, the sample-and-hold delay is small relative to the dynamics and your continuous design transfers cleanly. Sampling only at the Nyquist floor gives a sluggish, delay-ridden loop even though the signal is technically reconstructable.

- **Too slow:** large effective delay → reduced stability margin → oscillation or instability, plus aliasing risk. A continuous-stable controller can go *unstable* purely from under-sampling.
- **Too fast:** wastes compute, can amplify sensor noise and quantization effects, and eventually hits hardware limits. There's a practical ceiling.

## Anti-aliasing

Because aliasing is irreversible, real systems put an **analog low-pass (anti-aliasing) filter** before the sampler to remove frequencies above half the sample rate. This is a hardware requirement, not an afterthought — you can't fix aliasing in software after it's happened.

## Discrete stability: the unit circle

Here's the central shift. In continuous time, stability meant all poles in the **left half-plane** (negative real part). In discrete time, the poles live in the **z-plane**, and stability means all poles **inside the unit circle** (magnitude < 1).

The connection: a continuous pole `s` maps to a discrete pole `z = e^(sT)`. A stable continuous pole (`s` with negative real part) maps to `|z| < 1` — inside the unit circle. So:

```python
disc_poles = np.linalg.eigvals(A_d - B_d @ K)   # discrete closed-loop poles
stable = np.all(np.abs(disc_poles) < 1)          # inside the unit circle?
```

- **Inside the unit circle (|z| < 1):** stable, the mode decays each step.
- **On the unit circle (|z| = 1):** marginally stable.
- **Outside (|z| > 1):** unstable, the mode grows each step.

```mermaid
flowchart TD
  A["Discrete pole z"] --> B{"Magnitude of z compared to 1"}
  B -->|"less than 1"| C["Stable - mode decays each step"]
  B -->|"equal to 1"| D["Marginally stable"]
  B -->|"greater than 1"| E["Unstable - mode grows each step"]
```
*Classifying a discrete closed-loop pole by its distance from the unit circle.*

A pole near `z = 1` is a slow mode; a pole near `z = −1` oscillates every sample (a warning sign of near-instability from fast dynamics or slow sampling).

## Designing directly in discrete time

You can discretize the plant first (`cont2discrete`) and then do *all* your Week-7 design — pole placement, LQR — directly on `(A_d, B_d)`, placing discrete poles inside the unit circle or using `solve_discrete_are` for discrete LQR. This is often cleaner than designing continuous and discretizing, because it accounts for the sampling exactly.

```python
from scipy.linalg import solve_discrete_are
P = solve_discrete_are(A_d, B_d, Q, R)
K = np.linalg.inv(R + B_d.T @ P @ B_d) @ (B_d.T @ P @ A_d)   # discrete LQR gain
```

**Takeaway:** sample at least 2× the highest frequency (Nyquist, to avoid aliasing) but really 10–30× the closed-loop bandwidth for good control; use a hardware anti-aliasing filter. Discrete stability means poles inside the unit circle (|z| < 1), the z-plane analog of the left half-plane. Design directly in discrete time on (A_d, B_d) for exactness.
