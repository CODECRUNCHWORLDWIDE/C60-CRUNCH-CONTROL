# Week 3 — Homework

Cement PID before we analyze system response and tuning formally next week.

## Tasks

- Write, in your own words, a one-sentence description of what each PID term does and the specific failure it addresses.
- Derive why proportional-only control leaves steady-state error but PI does not, using the steady-state condition e_ss with a nonzero integral.
- Extend your PID mini-project with a plot of the three term contributions (Kp·e, Ki·∫e, Kd·de/dt) over time on shared axes for a step response — see who does what, when.
- Read a primer on Ziegler–Nichols tuning (resources) and summarize the ultimate-gain procedure in three sentences.

## Definition of done

A committed notebook with a from-scratch PID class (anti-windup, derivative-on-measurement, filtered derivative) controlling the mass-spring-damper, tuned to meet a written specification (rise time, overshoot, steady-state error, settling), with plots proving each spec is met and demonstrations that the windup and derivative-kick fixes work under actuator saturation and reference steps.

Submit by committing your work to your course repo under `week-03/`.
