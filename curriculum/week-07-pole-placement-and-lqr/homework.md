# Week 7 — Homework

Full-state feedback assumes you can measure every state. Next week removes that assumption — but first, master the ideal case.

## Tasks

- Derive, on paper, the closed-loop matrix A − BK for the double integrator and find K placing both poles at −3.
- Explain in writing what Q and R each control in LQR, and what happens at the extremes (Q≫R and R≫Q).
- Extend your pendulum mini-project to sweep the angle-vs-cart weighting in Q and describe how the balancing behavior changes.
- Read the LQR section of Brunton's Control Bootcamp or Åström & Murray (resources) and write three sentences on why LQR guarantees stability.

## Definition of done

A committed notebook that: verifies the inverted-pendulum-on-a-cart is unstable and controllable; stabilizes it with both pole placement and LQR; adds reference tracking (cart to a commanded position) with integral action for zero steady-state error; validates on the full nonlinear model with a stated recovery envelope; and respects real constraints (track length, motor force) documented from simulation.

Submit by committing your work to your course repo under `week-07/`.
