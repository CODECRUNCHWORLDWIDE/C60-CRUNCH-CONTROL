# Challenge 1 — Same system, different coordinates

State-space realizations aren't unique. Prove it and understand what's invariant.

1. Take your mass-spring-damper (A, B, C, D). Apply a coordinate transformation `x = T·z` for some invertible `T` you choose (e.g. scale and mix the states). Derive the new matrices: `A' = T⁻¹AT`, `B' = T⁻¹B`, `C' = CT`, `D' = D`.
2. Show the new `A'` looks completely different but has the **same eigenvalues** as `A`. Verify numerically.
3. Convert both realizations to transfer functions with `ss2tf` and show they're identical — the input-output behavior is unchanged.
4. Write a paragraph: what does this tell you about which properties of a state-space model are 'physical' versus 'a choice of coordinates'?

**Deliverable:** the two realizations, matching eigenvalues and transfer functions, and your reflection. This is a deep idea — the eigenvalues are the truth, the matrices are a viewpoint.
