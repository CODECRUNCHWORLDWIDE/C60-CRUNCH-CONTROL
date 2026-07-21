# Exercise 1 — Design a pole-placement controller

**Goal:** place closed-loop poles and verify.

## Tasks

1. For the double integrator (`ẍ = u`), design `u = −Kx` to place the closed-loop poles at `−2 ± 2j` (ζ ≈ 0.7, ωn ≈ 2.8). Do it by hand (coefficient matching) *and* with `scipy.signal.place_poles`; confirm the same `K`.
2. Verify: `eigvals(A − BK)` equals your desired poles.
3. Simulate the closed loop from an initial state `x = [1, 0]` (displaced, at rest) and confirm it returns to zero with the designed overshoot and settling.
4. Move the poles further left (`−5 ± 5j`) and show the response gets faster but `max|u|` grows. Tabulate speed vs. effort.

## Deliverable

A notebook with hand and scipy K agreeing, eigenvalue verification, and the speed-vs-effort trade for two pole choices. You've placed poles on purpose.
