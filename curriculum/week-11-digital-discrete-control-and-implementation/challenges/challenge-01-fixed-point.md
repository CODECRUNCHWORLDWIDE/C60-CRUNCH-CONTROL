# Challenge 1 — Implement a controller in fixed-point

Cheap embedded control often has no floating-point unit. Implement a controller in fixed-point and confront the consequences.

1. Take your discrete PID or state-feedback controller. Re-implement its arithmetic in **fixed-point** (integers with a chosen fractional scale — e.g. Q16.16), simulating what a microcontroller without an FPU would do.
2. Show the effect of **coefficient quantization**: round your gains to the fixed-point resolution and show the poles shift. Is the loop still stable?
3. Watch for **integral accumulation** drift and **overflow**: run a long simulation and check whether the fixed-point integral term drifts or overflows versus the float version. Add scaling/saturation to fix it.
4. Compare the fixed-point closed-loop response to the float64 reference and quantify the degradation.

**Deliverable:** the fixed-point controller, the coefficient-shift and overflow analyses, and the float-vs-fixed comparison. This is the meticulous reality of deploying control to real embedded hardware.
