# Challenge 2 — Find and analyze a limit cycle

Limit cycles — self-sustained oscillations — are a purely nonlinear phenomenon with no linear analog. Explore one.

1. Implement the **Van der Pol oscillator** `ẍ − μ(1 − x²)ẋ + x = 0`, a classic that settles into a stable limit cycle.
2. Simulate it from several different initial conditions and show they *all* converge to the *same* closed orbit in the phase plane (plot `ẋ` vs `x`) — that's the limit cycle.
3. Vary `μ` and describe how the cycle's shape changes (near-sinusoidal for small `μ`, relaxation oscillations for large `μ`).
4. Explain why no linear system can have an isolated stable limit cycle (linear oscillations either decay, grow, or persist only at one specific amplitude set by initial conditions).

**Deliverable:** phase-plane plots showing convergence to the limit cycle from multiple starts, and your explanation of why it's fundamentally nonlinear. Recognizing limit cycles is knowing when linear tools have run out.
