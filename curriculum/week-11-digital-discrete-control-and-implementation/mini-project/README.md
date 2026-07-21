# Mini-Project — A Digital Controller Ready for Real Hardware

## Brief

Take one of your continuous controllers all the way to something you could flash onto a microcontroller: discretized correctly, sampled appropriately, and validated against the delay, quantization, and precision effects that a continuous simulation hides. This is the bridge from theory to deployable code.

## Requirements

1. **Discretization:** discretize the plant (`cont2discrete`, ZOH) and your chosen controller (PID or state feedback). Run the closed loop entirely in discrete time with zero-order hold, and confirm it matches the continuous design at sample instants.
2. **Discrete stability:** verify the closed-loop poles are inside the unit circle. Optionally, redesign directly in discrete time (discrete LQR via `solve_discrete_are`) for exactness.
3. **Sample rate:** choose a rate from the 10–30× bandwidth rule, and demonstrate that slowing the rate marches a pole across the unit circle — sampling alone destabilizing a good controller.
4. **Real-world effects:** model computational delay (one-sample input delay, re-check margin) and quantization (N-bit ADC/DAC rounding, show hunting). Optionally implement fixed-point arithmetic.
5. **Mitigations:** apply the fixes (adequate rate + anti-aliasing note, delay in the model or compensation, anti-windup with overflow-safe scaling) and show the loop robust.
6. **Checklist:** include the implementation checklist from Lecture 3, ticked off for your controller, arguing it's deployment-ready.

## Stretch

- Implement full fixed-point arithmetic and quantify the degradation vs. float (Challenge 1).
- Add a Smith predictor or delay-augmented model to compensate a known delay (Challenge 2).

## What you're proving

You can take a control design from the idealized continuous world to code that survives contact with real hardware — correct sampling, unit-circle stability, and honest handling of delay, quantization, and finite precision. A controller you've validated this way is genuinely ready to ship, not just to simulate — exactly the standard the course's ethics demand.
