# Challenge 2 — Linearize a nonlinear system into state space

Most real systems are nonlinear; we control them by linearizing around an operating point (a preview of Week 9).

1. Take the pendulum `θ̈ = −(g/ℓ)·sin(θ) − (b/mℓ²)·θ̇`. It's nonlinear (the sin). Write its true nonlinear state equations.
2. Linearize around the **downward** equilibrium (θ = 0) using `sin(θ) ≈ θ` for small angles. Write the resulting linear (A, B). Compute its eigenvalues — is it stable?
3. Linearize around the **upward** equilibrium (θ = π, inverted) using `sin(π + φ) ≈ −φ`. Write that (A, B). Compute its eigenvalues — is it stable? (You should find a positive real eigenvalue: the inverted pendulum is unstable.)
4. Simulate the full nonlinear system near each equilibrium and confirm the linearization predicts the local behavior.

**Deliverable:** both linearizations, their eigenvalues (stable down, unstable up), and simulations confirming each. The unstable inverted pendulum is the classic hard-control problem you'll conquer in Week 7.
