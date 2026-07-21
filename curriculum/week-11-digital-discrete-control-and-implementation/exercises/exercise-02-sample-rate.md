# Exercise 2 — Find the sample rate that breaks it

**Goal:** see under-sampling destabilize a good controller.

## Tasks

1. Take your stable discrete closed loop. Progressively *slow* the sample rate (increase `T`) and, for each, recompute the discrete closed-loop poles and simulate the step response.
2. Find the sample period at which a pole crosses the unit circle (`|z| = 1`) — the loop goes from stable to unstable purely from slow sampling.
3. Show the step response degrading (more overshoot, ringing) as `T` grows, then diverging past the critical rate.
4. Confirm the 10–30× rule of thumb: at what multiple of the closed-loop bandwidth does the response stay clean?

## Deliverable

A notebook showing the discrete poles marching toward and across the unit circle as sampling slows, with matching step responses. You've seen sampling alone destabilize a continuous-stable design.
