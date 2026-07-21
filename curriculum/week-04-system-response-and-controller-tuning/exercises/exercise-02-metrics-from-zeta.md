# Exercise 2 — Predict metrics, then measure them

**Goal:** trust the ζ/ωn formulas.

## Tasks

1. For `m=1, b=0.4, k=2`, compute `ωn = √(k/m)` and `ζ = b/(2√(km))`.
2. Use the formulas to *predict* percent overshoot, settling time (2%), and peak time for a step response.
3. Simulate the closed-loop (or the transfer function's step response via `scipy.signal.step`) and measure the actual overshoot, settling time, and peak time.
4. Tabulate predicted vs. measured. They should be close; explain any gap (e.g. the spring alone has a nonstandard DC gain, or higher-order effects).

## Deliverable

A notebook with a predicted-vs-measured metrics table. Agreement means you can now design in the ζ/ωn language without simulating first.
