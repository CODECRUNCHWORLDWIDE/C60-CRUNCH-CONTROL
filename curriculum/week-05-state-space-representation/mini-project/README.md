# Mini-Project — A State-Space Toolkit

## Brief

Build the state-space representation you'll use for the rest of the course, and prove it reproduces everything transfer functions gave you — while scaling to multi-state systems they handle awkwardly. This toolkit is the substrate for pole placement, LQR, observers, and the Kalman filter.

## Requirements

1. **Two models in state space:** (a) the mass-spring-damper (2 states), and (b) a coupled two-mass system (4 states, 2 inputs, 2 outputs). Write A, B, C, D for each and confirm the matrix dimensions.
2. **Matrix simulation:** integrate `ẋ = Ax + Bu` for both, plotting the responses. For the coupled system, show energy transferring between masses.
3. **Poles as eigenvalues:** compute `eigvals(A)` for each and, for the SISO spring, confirm they equal the transfer-function denominator roots (`np.roots`) exactly.
4. **Stability classification:** for each system, state whether it's stable and which eigenvalues tell you so.
5. **Coordinate invariance:** apply a transform `A' = T⁻¹AT` to the spring and show the eigenvalues (and transfer function) are unchanged.
6. **The double integrator:** include `ẍ = u` in state-space form and note its two poles at the origin (marginally stable) — you'll control it soon.

## Stretch

- Cross-check your matrices against `python-control` (`control.ss`) and `scipy.signal.ss2tf`.
- Use `scipy.linalg.expm` to get an exact unforced trajectory and confirm your integrator matches it.

## What you're proving

You can move any linear system into the matrix language of modern control, simulate it, and read its stability from eigenvalues — and you understand that the eigenvalues are the invariant physical truth while the matrices are a coordinate choice. Every method from here on is designed in this language.
