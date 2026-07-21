# Week 11 — Homework

Digital reality is where control ships. Master it before the capstone, where you'll validate a controller for real.

## Tasks

- Explain in writing why discrete stability is about the unit circle, using the mapping z = e^(sT).
- Discretize your Week-7 controller and confirm, on paper or in code, that its discrete poles sit inside the unit circle at your chosen rate.
- Extend your digital mini-project to plot the discrete closed-loop poles for three sample rates, showing them move toward the unit circle as T grows.
- Read a digital-control primer (resources) and write three sentences on the difference between ZOH and Tustin discretization.

## Definition of done

A committed notebook that: discretizes a plant and controller with zero-order hold; runs the closed loop entirely in discrete time and verifies stability via poles inside the unit circle; determines a good sample rate and demonstrates that too-slow sampling destabilizes the loop; and models the real-world effects — computational delay and quantization (and optionally fixed-point) — showing the realistic degraded behavior and the mitigations, with an implementation checklist confirming the loop is deployment-ready.

Submit by committing your work to your course repo under `week-11/`.
