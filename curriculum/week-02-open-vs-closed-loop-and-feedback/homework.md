# Week 2 — Homework

Lock in the feedback concept before PID formalizes it next week.

## Tasks

- Derive the steady-state error formula x = Kp·r/(k+Kp) for the mass-spring-damper under proportional control, on paper.
- Write a plain-English paragraph explaining to a non-engineer why a thermostat (closed loop) beats a plain timer (open loop) for holding room temperature.
- Extend your mini-project so the disturbance is a step that turns on midway through the simulation; show the closed loop rejecting it and the open loop failing.
- Read the recommended intro on feedback (resources) and write three sentences on one real-world system where feedback instability caused a famous failure.

## Definition of done

A committed notebook that controls the mass-spring-damper both open-loop and with proportional feedback, demonstrates the closed loop rejecting a disturbance and tolerating a 30% model error that the open loop cannot, quantifies steady-state error vs. Kp, and shows one gain high enough (with delay) to destabilize — with a written explanation of the feedback trade-off.

Submit by committing your work to your course repo under `week-02/`.
