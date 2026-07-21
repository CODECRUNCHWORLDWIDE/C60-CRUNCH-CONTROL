# Lecture 1 — Transfer functions and poles

To predict a linear system's behavior without simulating, we move from the time domain to the **Laplace domain**. Don't panic at the word — the payoff is that a differential equation becomes ordinary algebra, and the system's entire character shrinks to a few numbers called poles.

## The Laplace idea, minimally

The Laplace transform replaces `d/dt` with multiplication by a variable `s`. A derivative `ẋ` becomes `s·X`; a second derivative `ẍ` becomes `s²·X`. So a differential equation turns into a polynomial equation in `s`. That's the only fact you need to get started.

## From equation to transfer function

Take the mass-spring-damper `m·ẍ + b·ẋ + k·x = u`. Transform it (assuming zero initial conditions):

```
(m·s² + b·s + k)·X(s) = U(s)
```

The **transfer function** `G(s)` is output over input:

```
G(s) = X(s)/U(s) = 1 / (m·s² + b·s + k)
```

`G(s)` is a complete fingerprint of the linear system: give it any input and it tells you the output. The **numerator's** roots are called **zeros**; the **denominator's** roots are the **poles**. The poles run the show.

## Poles: the roots of the denominator

Set the denominator to zero: `m·s² + b·s + k = 0`. Its roots (by the quadratic formula) are the poles — generally complex numbers `s = σ ± jω`. For our spring:

```python
import numpy as np
m, b, k = 1.0, 0.4, 2.0
poles = np.roots([m, b, k])     # e.g. -0.2 ± 1.4j
```

## What a pole tells you

A pole `s = σ + jω` corresponds to a response component `e^(σt)·(oscillation at frequency ω)`. So:

- **Real part σ** — the *decay rate*. Negative σ: the component decays (stable). Positive σ: it grows (unstable). Zero: it neither grows nor decays (marginal).
- **Imaginary part ω** — the *oscillation frequency*. Nonzero ω: the response rings. Zero: no oscillation.

```mermaid
flowchart TD
  A["Pole s equals sigma plus j omega"] --> B{"Sign of sigma"}
  B -->|"negative"| C["Component decays - stable"]
  B -->|"positive"| D["Component grows - unstable"]
  B -->|"zero"| E["Marginal - no growth or decay"]
  C --> F{"Is omega zero"}
  F -->|"yes"| G["No oscillation"]
  F -->|"no"| H["Oscillates at frequency omega"]
```
*Reading a pole's real and imaginary parts to diagnose stability and oscillation.*

That's the whole reading. **A linear system is stable if and only if every pole has a negative real part** — all poles in the left half of the complex plane. This single sentence is the most important stability fact in the course.

## Why this beats simulating

You can look at `-0.2 ± 1.4j` and *know*, without running anything, that this spring is stable (σ = −0.2 < 0), oscillatory (ω = 1.4 ≠ 0), and lightly damped (σ small compared to ω, so it rings for a while before settling). Poles are a diagnosis you read at a glance.

**Takeaway:** a transfer function `G(s)` is the algebraic fingerprint of a linear system; its poles (denominator roots) determine everything. Negative real part = stable; imaginary part = oscillation. All poles in the left half-plane ⇔ stable.
