# Exercise 3 — Add quantization and computational delay

**Goal:** model the effects that float64 simulation hides.

## Tasks

1. **Quantization:** round the measured `y` (and the command `u`) to a finite resolution simulating an N-bit ADC/DAC. Show the controller hunting — a small persistent limit cycle around the setpoint. Try 8-bit vs. 12-bit and compare the hunting amplitude.
2. **Computational delay:** add a one-sample input delay (compute `u[k]`, apply it at `k+1`). Re-check the discrete poles and show the reduced stability margin. Find whether a gain that was fine now rings or destabilizes.
3. **Combine both** and show the realistic degraded behavior versus the idealized simulation.
4. Write two sentences on which effect mattered more for your plant and why.

## Deliverable

A notebook demonstrating quantization hunting and delay-induced margin loss, with the idealized-vs-realistic comparison. This is the gap between 'simulated' and 'validated'.
