# Lecture 3 — Multi-input/multi-output, and converting representations

State space earns its keep on systems with several inputs and outputs (**MIMO**), where transfer functions become a messy matrix of ratios. This lecture shows the MIMO advantage and how to move between representations.

## Where transfer functions strain

A drone has multiple inputs (rotor speeds) and multiple outputs (roll, pitch, yaw, altitude). To describe it with transfer functions you'd need a *matrix* of them — one `Gᵢⱼ(s)` for every input-output pair — and coupling between channels makes this awkward and error-prone. State space handles it natively: `B` simply gets more columns (one per input), `C` more rows (one per output), and the *method never changes*. That uniformity is the whole point.

```mermaid
flowchart LR
  U1["Rotor input 1"] --> Bm["Wider B matrix"]
  U2["Rotor input 2"] --> Bm
  Un["Rotor input n"] --> Bm
  Bm --> X["State vector x"]
  X --> Am["A matrix"]
  Am --> X
  X --> Cm["Taller C matrix"]
  Cm --> Y1["Roll output"]
  Cm --> Y2["Pitch output"]
  Cm --> Yn["Altitude output"]
```
*Adding rotors or sensors just widens B and adds rows to C — the state-space method itself never changes.*

## A MIMO example: two coupled masses

Two masses connected by springs is a 4-state system (two positions, two velocities). Its `A` is 4×4 and encodes the coupling — how mass 1's position pulls on mass 2. You can push each mass independently (two inputs, so `B` is 4×2) and measure both positions (two outputs, `C` is 2×4). Writing this as transfer functions is painful; as state space it's four rows of Newton's law stacked. Simulate it and you'll see the two masses exchange energy — coupled modes that eigenvalue analysis reveals cleanly.

## Converting: differential equation → state space

The recipe you've used: pick states (values and their derivatives), write each state's derivative in terms of the states and inputs, and read off `A` and `B`. `C` and `D` come from what you measure.

## Converting: state space → transfer function

For a SISO system, `G(s) = C(sI − A)⁻¹B + D`. You rarely compute this by hand — SciPy does it:

```python
from scipy.signal import ss2tf, tf2ss
num, den = ss2tf(A, B, C, D)      # state space -> transfer function
A2, B2, C2, D2 = tf2ss(num, den)  # and back
```

## State-space realizations are not unique

A subtle but important point: many different `(A, B, C, D)` sets produce the *same* input-output behavior. You can change the state variables (a coordinate transform `x → Tx`) and get a different-looking `A` with the *same eigenvalues* and the same transfer function. The poles (eigenvalues) are invariant; the specific matrices are a choice. This is why the eigenvalues, not the matrix entries, are the physical truth.

## The python-control cross-check

The optional `python-control` library wraps these operations (`control.ss`, `control.tf`, `control.ss2tf`) and is worth using to check your hand-built matrices. But build the matrices yourself first — the library is a verifier, not a substitute for understanding.

**Takeaway:** state space handles MIMO systems by just widening B and C — the method is size-independent, unlike transfer-function matrices. Convert with `ss2tf`/`tf2ss`. Realizations aren't unique (state coordinates are a choice), but eigenvalues are invariant, which is why poles are the real physical signature.
